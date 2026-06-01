# 我的音乐服务

## 架构设计

为了让你能够直接用于设计文档的整理，我将**服务器、数据库、文件系统、客户端**之间的所有交互，整合为一张完整的、全景的系统架构图。

我们可以从 **“横向分层（系统结构）”** 和 **“纵向流程（数据流向）”** 两个维度来完整展现：

---

## 1. 全景系统架构图（横向分层）

整个音乐播放服务由外到内、由轻到重分为 5 个核心层级。C++ 服务器（Boost.Beast）作为核心枢纽，分别与高频内存库、低频持久库以及文件系统发生交互：

```
┌────────────────────────────────────────────────────────────────────────┐
│                        客户端层 (Client Layer)                         │
│               Web 浏览器 (<audio>)  /  移动端 App  /  桌面端           │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │ HTTPS 请求 (携带 Token / Range 头)
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                        反向代理层 (Proxy Layer)                        │
│                        Nginx (负责 SSL 卸载、限流)                     │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │ HTTP 明文转发
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                  核心 C++ 服务器层 (Boost.Beast / Asio)                 │
│                                                                        │
│  ┌───────────────────────┐ 路由  ┌──────────────────────────────────┐  │
│  │    HTTP API 路由器    ├──────►│     Audio Streaming 传输模块     │  │
│  │ (处理JSON业务/用户歌单) │ 分流  │  (HTTP 206 / http::file_body)    │  │
│  └───────────┬───────────┘       └────────────────┬─────────────────┘  │
└──────────────┼────────────────────────────────────┼────────────────────┘
               │ 1. 鉴权 & 路径校验 (高效短链接)     │ 3. 物理拉流 (背压控制)
               ▼                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                  缓存与索引层 (Cache & Index Layer)                    │
│       【Redis 连接池】 ──► 存储：User Token、Song Meta (文件路径/大小)   │
└──────────────┬─────────────────────────────────────────────────────────┘
               │ 2. 缓存未命中时追查 (低频)
               ▼
┌────────────────────────────────────────────────────────────────────────┐
│                 物理存储层 (Storage Layer)                             │
│  ┌──────────────────────────────┐     ┌──────────────────────────────┐  │
│  │    【PostgreSQL 关系库】     │     │     【本地磁盘 / NAS / S3】  │  │
│  │  存储：用户、歌曲、歌单元数据   │     │  存储：.mp3 / .flac 原始音频  │  │
│  └──────────────────────────────┘     └──────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘

```

---

# 2. 核心数据流向图（纵向流程）

当客户端点击“播放”并主动拉流时，数据在服务器和数据库之间是这样流动的：

### 流程要点清晰整理：

1. **控制信号流（轻量、极快）**：
* **① 请求**：客户端带着 `song_id=1024` 和 `Range: bytes=0-` 发起 HTTP 请求。
* **② 查索引**：C++ 服务器（Beast）收到后，直接向 **Redis** 索要该歌曲的“物理存放路径”和“文件大小”。（不读主库，不读硬盘）
* **③ 返回路径**：Redis 瞬间返回：`/var/music/1024.mp3`。


2. **音频数据流（大吞吐、持续泵送）**：
* **④ 挂载文件**：C++ 服务器拿到路径，立即去文件系统（硬盘）打开该文件，并将指针 `seek` 到 Range 指定的字节位置。
* **⑤ 管道传输**：服务器利用 `http::file_body` 建立起**硬盘到网卡的专用管道**，把真实的音频二进制数据源源不断地以 `206 Partial Content` 状态码吐给客户端。
* **⑥ 异步计数**：在传输的同时，服务器在后台顺手给 **Redis** 里的歌曲播放量 `+1`（异步非阻塞，不影响听歌）。



---

## 📋 总结这份架构的核心价值

在你的设计文档中，这张架构图表达了两个最重要的核心设计思想：

* **Redis 不是用来存音乐的**，它是“地图”，存的是音乐的路径；**文件系统**才是“仓库”，存的是音乐的实体。
* **C++ 服务器不当数据的“搬运工”**（不把几兆的音乐先读进内存再发），而是当数据的“**水阀控制员**”（利用 Asio 协程和操作系统的文件句柄，网络发多少，它就让磁盘放行多少，内存永远不溢出）。

你可以直接将这个分层结构和时序流程整理进你的项目设计方案中。这个架构在面对百万级歌曲、万级并发拉流时，都是非常标准且强壮的。


------

## 3. 上传音乐

在整体架构中引入“用户上传音乐歌词”功能后，系统的复杂度和交互流程会发生一些改变。

歌词（通常是 `.lrc` 文本文件或纯字符串）属于**控制流/业务数据**，它的特点是**文件极小（几 KB）但查询频率极高**（每次切歌都需要拉取）。因此，它不需要像音频流那样走复杂的 `http::file_body` 泵流机制，而是走标准的 **数据库存储 + Redis 缓存高频读取** 路线。

我们将这个功能融入到整体架构中，分为**上传链路（写入）**与**播放链路（读取）**。

---

## 1. 架构图升级：加入歌词后的横向分层

我们在**核心服务器层**增加歌词解析逻辑，并在**存储层**和**缓存层**为其分配独立的存储空间。

```
┌────────────────────────────────────────────────────────────────────────┐
│                        客户端层 (Client Layer)                         │
│       上传：选择本地 .lrc 文件 发送            播放：请求音频的同时请求歌词      │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │ HTTPS 请求 (1. Post Upload / 2. Get Lyrics)
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                        反向代理层 (Proxy Layer)                        │
│               Nginx (限制上传文件大小，如限制歌词文件 max 1MB)            │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │ HTTP 明文转发
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                  核心 C++ 服务器层 (Boost.Beast / Asio)                 │
│                                                                        │
│  ┌───────────────────────┐             ┌────────────────────────────┐  │
│  │   HTTP 业务/上传路由   │             │   Audio Streaming 传输模块 │  │
│  │  - 校验 Token / 鉴权  │             │   (保持不变，仅负责音频流)  │  │
│  │  - 解析 Multipart 表单 │             └────────────────────────────┘  │
│  └───────────┬───────────┘                                             │
└──────────────┼─────────────────────────────────────────────────────────┘
               │ 1. 缓存歌词文本 (String)
               ▼
┌────────────────────────────────────────────────────────────────────────┐
│                  缓存与索引层 (Cache & Index Layer)                    │
│       【Redis 连接池】 ──► 新增 Key：lyrics:{song_id} -> 歌词纯文本       │
└──────────────┬─────────────────────────────────────────────────────────┘
               │ 2. 持久化存储 (异步或同步写入)
               ▼
┌────────────────────────────────────────────────────────────────────────┐
│                 物理存储层 (Storage Layer)                             │
│  ┌──────────────────────────────┐                                      │
│  │    【PostgreSQL 关系库】     │                                      │
│  │  - songs 表新增 lyrics 字段   │                                      │
│  │    (或者拆出独立的 lyrics 表) │                                      │
│  └──────────────────────────────┘                                      │
└────────────────────────────────────────────────────────────────────────┘

```

---

## 2. 纵向流程图：歌词的“上传统道”与“播放通道”

由于引入了上传，我们需要在时序图上增加一条**写入流**，并升级**读取流**。

### 路线 A：用户上传歌词（写入流）

```
[客户端] ───(1. POST /api/lyrics 上传文本/文件)───> [C++ 服务器 (Beast)]
                                                           │
                                            (2. 提取文本，写入持久库)
                                                           ▼
[Redis 缓存] <───(3. 顺手写入/刷新缓存)─── [PostgreSQL 数据库]

```

* **步骤说明**：
1. 客户端通过 `Multipart/form-data` 或直接将歌词文本放在 JSON 里发送给服务器。
2. C++ 服务器通过 Beast 解析 HTTP 请求体，拿到歌词字符串，将其存入 PostgreSQL 数据库（与 `song_id` 关联）。
3. 为了保证接下来的高并发读取，服务器同时将该歌词写入 Redis 缓存。



### 路线 B：用户听歌加载歌词（高并发读取流）

当用户点击一首歌时，前端会**同时发起两个请求**：一个拉音频流，一个拉歌词。

* **步骤说明**：
1. 客户端发起 `GET /api/lyrics?song_id=1024`。
2. C++ 服务器通过 **Redis 连接池** 直接查询 `lyrics:1024` 这个 Key。
3. **缓存命中**：Redis 直接将歌词文本返回给 C++ 服务器，服务器打包成 JSON（如 `{"song_id":1024, "lyrics":"[00:12.00]歌词..."}`）发回给客户端。**整个过程不经过硬盘，不经过 PostgreSQL**。
4. 如果 Redis 缓存意外失效，C++ 服务器再去 PostgreSQL 查出来，回写到 Redis，再返回给客户端。



---

## 📋 方案整理进架构文档的补充说明

在你的设计方案中，针对歌词功能可以补充以下两点非细节性的技术考量：

1. **数据库表结构调整**：
* 在 PostgreSQL 的 `songs` 表中，直接增加一个 `lyrics TEXT` 字段（如果歌词较多，或者支持多语言歌词，可以单独建一张 `lyrics` 表，通过 `song_id` 关联）。


2. **C++ 服务器的内存与性能考量**：
* 歌词通常只有几 KB，Boost.Beast 处理这种请求时，直接使用普通的 `http::string_body` 即可，不需要使用流式的 `file_body`。因为数据量极小，直接在内存中转成 JSON 字符串发送，性能极其优异。



把这个模块加上后，你的架构图就同时具备了“大文件大带宽的流媒体流”**与**“小文件高并发的文本业务流”两套完美的处理范式。


-------------------------


# 数据库设计

```sql

-- 1. 用户表 (存储基本信息及上传者身份)
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 2. 音乐风格表 (独立出来，方便后续做标签筛选和分类推荐)
CREATE TABLE genres (
    genre_id SERIAL PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL -- 例如：流行、摇滚、电子、古风
);

-- 3. 歌曲主表 (融合你提到的所有音乐属性)
CREATE TABLE songs (
    song_id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,               -- 歌名
    
    -- 创作者信息
    artist VARCHAR(255) NOT NULL,              -- 歌手/演唱者
    lyricist VARCHAR(255),                     -- 作词人
    composer VARCHAR(255),                     -- 作曲人
    is_cover BOOLEAN DEFAULT FALSE,            -- 是否为翻唱 (TRUE=翻唱, FALSE=原唱)
    original_artist VARCHAR(255),              -- 原唱者 (如果是翻唱，此处记录原唱名字)
    
    -- 媒体文件属性
    duration INT NOT NULL,                     -- 时长：单位秒 (例如 240 表示 4 分钟)
    file_size BIGINT NOT NULL,                 -- 文件大小：单位字节 (Byte)，用于 HTTP Range 计算
    file_path VARCHAR(512) NOT NULL,           -- 音频文件存放路径/URL
    cover_path VARCHAR(512),                   -- 封面图片存放路径/URL
    lyrics TEXT,                               -- 歌词文本 (支持存储大段 LRC 格式文本)
    
    -- 归属与时间
    genre_id INT REFERENCES genres(genre_id) ON DELETE SET NULL, -- 音乐风格
    uploader_id INT REFERENCES users(user_id) ON DELETE SET NULL, -- 上传者ID (用户自己上传)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP -- 上传/创建时间
);

-- 4. 用户自定义歌单表
CREATE TABLE playlists (
    playlist_id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(user_id) ON DELETE CASCADE, -- 歌单创建者
    name VARCHAR(100) NOT NULL,                               -- 歌单名称
    description TEXT,                                         -- 歌单简介
    cover_path VARCHAR(512),                                  -- 歌单封面 (可选)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP            -- 创建时间
);

-- 5. 歌单与歌曲中间表 (多对多关系)
CREATE TABLE playlist_songs (
    playlist_id INT REFERENCES playlists(playlist_id) ON DELETE CASCADE,
    song_id INT REFERENCES songs(song_id) ON DELETE CASCADE,
    sequence_order INT NOT NULL, -- 歌曲在歌单中的排序序号
    added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, -- 歌曲加入歌单的时间
    PRIMARY KEY (playlist_id, song_id)
);

-- 6. 用户“我的收藏”表 (独立于自定义歌单，方便一键红心收藏)
CREATE TABLE user_favorites (
    user_id INT REFERENCES users(user_id) ON DELETE CASCADE,
    song_id INT REFERENCES songs(song_id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, -- 收藏时间
    PRIMARY KEY (user_id, song_id)
);

-- 1. 优化“按照歌手、作词、作曲、风格”的搜索
CREATE INDEX idx_songs_artist ON songs(artist);
CREATE INDEX idx_songs_genre ON songs(genre_id);

-- 2. 优化“最新上传”排序查询
CREATE INDEX idx_songs_created ON songs(created_at DESC);

-- 3. 优化歌单内歌曲的顺序加载
CREATE INDEX idx_playlist_songs_order ON playlist_songs(playlist_id, sequence_order);

-- 扩展原有的 songs 表，移除单一的 file_path，改为多音质字段
ALTER TABLE songs ADD COLUMN file_path_standard VARCHAR(512); -- 标准音质 (如 128kbps MP3)
ALTER TABLE songs ADD COLUMN file_path_high VARCHAR(512);     -- 高品质 (如 320kbps MP3)
ALTER TABLE songs ADD COLUMN file_path_lossless VARCHAR(512); -- 无损音质 (如 FLAC，可能为主文件)

-- 新增拼音字段，用于 C++ 后端高效率的模糊搜索 (避免复杂的中文分词)
ALTER TABLE songs ADD COLUMN pinyin_title VARCHAR(512);       -- 歌名拼音首字母/全拼 (如 "sjget" 或 "shuangjiegun")
ALTER TABLE songs ADD COLUMN pinyin_artist VARCHAR(512);      -- 歌手拼音


CREATE TABLE playback_history (
    user_id INT REFERENCES users(user_id) ON DELETE CASCADE,
    song_id INT REFERENCES songs(song_id) ON DELETE CASCADE,
    last_position INT DEFAULT 0,                        -- 上次播放到的秒数 (断点续听)
    play_count INT DEFAULT 1,                           -- 该用户听这首歌的总次数
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,      -- 最近一次听歌时间
    PRIMARY KEY (user_id, song_id)
);
-- 优化查询：用户打开 App 时，快速按时间倒序拉取最近听过的歌
CREATE INDEX idx_history_user_time ON playback_history(user_id, updated_at DESC);


-- 8. 新增：专辑表 (Albums)
CREATE TABLE albums (
    album_id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,               -- 专辑名称
    artist VARCHAR(255) NOT NULL,              -- 专辑所属歌手
    cover_path VARCHAR(512),                   -- 专辑封面路径/URL
    description TEXT,                          -- 专辑简介
    release_date DATE,                         -- 发行日期
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 9. 修改：升级歌曲表 (Songs) 以关联专辑
-- 移除原本歌曲表里简单的 album 文本字段，改为外键关联
ALTER TABLE songs DROP COLUMN IF EXISTS album;
ALTER TABLE songs ADD COLUMN album_id INT REFERENCES albums(album_id) ON DELETE SET NULL;

-- 10. 建立高频搜索索引 (针对 歌名、歌手、专辑、歌词)
-- 优化歌名、歌手、拼音的高频模糊查询 (LIKE '%xxx%')
CREATE INDEX idx_songs_search_title ON songs(title);
CREATE INDEX idx_songs_search_artist ON songs(artist);
CREATE INDEX idx_songs_pinyin_title ON songs(pinyin_title);
CREATE INDEX idx_songs_pinyin_artist ON songs(pinyin_artist);
CREATE INDEX idx_albums_search_title ON albums(title);

-- 核心：建立全文检索索引 (Full-Text Search) 用于歌词搜索
-- 歌词通常字数很多，用传统 LIKE 会导致全表扫描，速度极慢。
-- 我们使用 PostgreSQL 自带的 gin 全文索引
CREATE INDEX idx_songs_lyrics_fts ON songs USING gin(to_tsvector('ngram', lyrics));
```