# MOmniBan - 全能封禁系统

MOmniBan 是一个面向 Minecraft Bedrock 服务器的三层封禁系统，支持本地封禁、P2P 群组封禁和云端封禁。您可以在官网注册账号、管理服务器、使用封禁系统。群组封禁在官网创建，链数据由官网托管，子端插件直接从官网拉取。云端封禁统一由官网审核和分发。支持配置备用验证服务器。

当前支持 BDS (Bedrock Dedicated Server)，未来将支持 Nukkit、PocketMine-MP 等服务端。

---

## 功能特性

### 三层封禁架构

| 层级 | 命令 | 说明 | 范围 |
|------|------|------|------|
| 本地封禁 | `/ipban` | 服务器管理员直接封禁，支持 IP/ClientId 自动关联 | 单服务器 |
| 群组封禁 | `/gpban` | 官网创建，链数据由官网托管，子端直接拉取 | 群组内所有服务器 |
| 云端封禁 | `/moban` | Web Dashboard 统一审核，审核通过后全局生效 | 所有接入服务器 |

### 核心能力

- **IP/ClientId 关联封禁** - 封禁一个账号时自动关联所有使用过相同 IP 或 ClientId 的账号
- **临时封禁** - 支持按天数设置临时封禁，到期自动解除
- **P2P 群组** - 群组在官网创建，链数据由官网托管，子端插件直接拉取不可篡改的哈希链数据
- **备用容灾** - 可配置备用验证服务器，子端自动获取并在故障时切换
- **不可篡改链式存储** - 群组封禁记录使用 SHA-256 哈希链，防止数据篡改
- **数据压缩** - 链式数据使用 zlib + Base64 压缩，节省存储和带宽
- **随机创世哈希** - 每条链独立生成随机创世哈希，增强安全性
- **审核流程** - 群组和云端封禁支持提交后审核机制
- **Web 管理面板** - 可视化管理封禁、群组、服务器和用户
- **Web 端封禁提交** - 从 Web Dashboard 直接添加封禁到群组或云端，支持本地封禁一键上传
- **多服务器管理** - 一个 Web Dashboard 可管理多台服务器
- **拦截记录** - 自动记录所有封禁拦截事件，可在 Dashboard 中查看统计
- **多平台设计** - 协议与服务端实现解耦，可扩展到 Nukkit、PocketMine-MP 等

---

## 快速开始

### 1. 注册账号

访问 MOmniBan 官网（Web Dashboard），注册账号并登录。官网由项目运营方维护，用户无需自行部署。

### 2. 安装 BDS 插件

将 `MOmniBan.js` 放入 `plugins/Meow/plugins/` 目录，启动 BDS 服务器。

首次启动后会自动生成配置文件 `Meowdata/MOmniBan/config.json`。

### 3. 在官网添加服务器

1. 登录官网，进入「我的服务器」
2. 点击「添加服务器」，填写服务器名称等信息
3. 系统生成唯一的 Server Token

### 4. 连接官网

在游戏中执行 `/ipban settings`，选择「管理 Web 服务器」->「添加新服务器」:

- **服务器名称**: 自定义名称
- **服务器地址**: 官网地址
- **Token**: 在官网中创建服务器后获得的 Token

或直接编辑 `Meowdata/MOmniBan/config.json`:

```json
{
  "webServers": [
    {
      "name": "官网",
      "url": "https://官网地址",
      "token": "你的服务器Token",
      "enabled": true
    }
  ]
}
```

连接成功后，插件会自动推送心跳、本地封禁数据，并定时同步云端封禁和群组链数据。

### 5. 创建和加入群组

**创建群组:**

1. 登录官网
2. 进入「我的群组」
3. 点击「创建 P2P 群组」
4. 填写群组名称、描述等信息
5. 获得群组代码，群组链数据由官网托管

**加入群组:**

在游戏中执行 `/gpban menu`，选择「加入群组」，输入群组代码和官网地址。

或编辑配置:

```json
{
  "joinedGroups": [
    {
      "code": "ABC12345",
      "hostUrl": "https://官网地址",
      "name": "群组名称"
    }
  ]
}
```

---

## 用户手册

### 本地封禁 (`/ipban`)

| 操作 | 方法 |
|------|------|
| 打开菜单 | `/ipban` 或 `/ipban menu` |
| 快速封禁 | `/ipban add <玩家名> <原因>` |
| 快速解封 | `/ipunban <玩家名/XUID/IP>` |
| 设置面板 | `/ipban settings` |

**菜单功能:**

- **封禁在线玩家** - 从在线列表选择目标，填写原因和临时天数
- **手动输入玩家名封禁** - 支持离线玩家（需要有历史记录）
- **查看封禁列表** - 按玩家或 IP 分组查看，支持查看详情和解封
- **手动封禁 IP** - 直接输入 IP 地址进行封禁
- **查看玩家 IP 记录** - 查看玩家历史 IP 和封禁状态
- **搜索玩家** - 按名称、IP 或 XUID 搜索

**关联封禁:**

封禁一个玩家时，系统会自动查找与该玩家共用 IP 或 ClientId 的其他账号，并对它们执行关联封禁。这有效防止玩家通过换号绕过封禁。

**临时封禁:**

在封禁时设置天数（0 = 永久）。临时封禁到期后会在玩家下次加入时自动解除。

### 群组封禁 (`/gpban`)

| 操作 | 方法 |
|------|------|
| 打开菜单 | `/gpban` 或 `/gpban menu` |
| 快速提交 | `/gpban add <玩家名> <原因>` |

**菜单功能:**

- **上传封禁到群组** - 选择目标群组，填写玩家名、原因和证据
- **查看群组封禁列表** - 按群组分组显示所有封禁记录
- **加入群组** - 输入群组代码和 Host 地址加入新群组
- **管理已加入群组** - 查看群组详情，退出群组
- **立即同步** - 手动触发一次群组数据同步

**同步机制:**

- 默认每 60 秒自动从各群组 Host 同步数据（可通过 `syncInterval` 配置）
- 同步时验证哈希链完整性，验证失败则拒绝更新
- 首次同步时自动获取并保存群组的创世哈希

### 云端封禁 (`/moban`)

| 操作 | 方法 |
|------|------|
| 打开菜单 | `/moban` 或 `/moban menu` |
| 快速提交 | `/moban add <玩家名> <原因>` |

**菜单功能:**

- **提交封禁到云端审核** - 填写玩家名、原因和证据（原因为必填项）
- **查看云端封禁列表** - 查看所有已审核通过的云端封禁
- **立即同步** - 手动触发一次云端数据同步

**审核流程:**

1. 服务器管理员提交封禁到云端
2. Web Dashboard 管理员/审核员审核（通过或拒绝）
3. 审核通过后，所有接入服务器在下次同步时获取该封禁
4. 被封禁玩家在任何接入服务器上都会被拦截

### 设置面板 (`/ipban settings`)

- **管理 Web 服务器** - 添加/编辑/删除/启用/禁用 Web 服务器连接
- **基础设置** - 服务器名称、同步间隔、启用/禁用群组封禁和云端封禁、控制台日志
- **查看统计** - 本地封禁数、玩家记录数、群组封禁缓存数、云端封禁缓存数等

### 封禁检查流程

当玩家加入服务器时，系统按以下顺序检查:

1. 本地 XUID 直接匹配（含临时封禁到期检查）
2. 本地 IP 关联检查
3. 本地 ClientId 关联检查
4. 群组封禁缓存检查（所有已加入群组）
5. 云端封禁缓存检查

命中任一层即踢出并记录拦截事件。

---

## 配置参考

### 完整配置项

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `kickMessage` | string | `"你已被服务器封禁"` | 本地封禁踢出消息 |
| `relatedKickMessage` | string | `"你的IP已被关联封禁"` | 关联封禁踢出消息 |
| `groupKickMessage` | string | `"你已被群组封禁"` | 群组封禁踢出消息 |
| `cloudKickMessage` | string | `"你已被云端封禁"` | 云端封禁踢出消息 |
| `logToConsole` | boolean | `true` | 控制台日志输出 |
| `webServers` | Array | `[]` | Web 服务器列表 |
| `joinedGroups` | Array | `[]` | 已加入的 P2P 群组列表 |
| `syncInterval` | number | `60` | 同步间隔（秒） |
| `enableGroupBan` | boolean | `true` | 启用群组封禁检查 |
| `enableCloudBan` | boolean | `true` | 启用云端封禁检查 |
| `serverName` | string | `"我的服务器"` | 服务器名称标识 |

### Web 服务器配置项

```json
{
  "name": "服务器名称",
  "url": "http://地址:端口",
  "token": "服务器Token",
  "enabled": true
}
```

### P2P 群组配置项

```json
{
  "code": "群组代码",
  "hostUrl": "http://Host地址:端口",
  "name": "群组备注名"
}
```

---

## 可接入 API

以下是 MOmniBan Web Dashboard 提供的所有 HTTP API，第三方服务端插件可通过实现这些接口接入系统。

### 认证方式

- **JWT**: Web Dashboard 用户登录后获取，用于管理操作。请求头: `Authorization: Bearer <jwt-token>`
- **Server Token**: 每个 BDS 服务器绑定唯一 Token。请求头: `Authorization: Bearer <server-token>`

### 数据推送接口

BDS 插件主动向 Web Dashboard 推送数据，需要 Server Token 认证。

#### POST /api/push/heartbeat

推送服务器心跳状态。

**请求体:**
```json
{
  "playerCount": 10,
  "banCount": 5,
  "timestamp": "2026-02-23T12:00:00.000Z"
}
```

#### POST /api/push/local-bans

推送完整本地封禁数据（全量替换）。

**请求体:**
```json
{
  "serverName": "我的服务器",
  "bans": {
    "xuid1": { "xuid": "xuid1", "name": "玩家1", "reason": "原因", "bannedAt": "...", "bannedBy": "admin" }
  },
  "players": {
    "xuid1": { "name": "玩家1", "uuid": "...", "xuid": "xuid1", "lastSeen": "..." }
  },
  "links": {
    "xuid1": { "xuid": "xuid1", "ips": ["1.2.3.4"], "clientIds": ["cid1"] }
  },
  "timestamp": "2026-02-23T12:00:00.000Z"
}
```

#### POST /api/push/intercept

推送拦截记录。

**请求体:**
```json
{
  "serverName": "我的服务器",
  "xuid": "玩家XUID",
  "playerName": "玩家名",
  "banType": "local",
  "banSource": "local",
  "timestamp": "2026-02-23T12:00:00.000Z"
}
```

`banType` 取值: `local`, `group`, `cloud`

### 数据同步接口

BDS 插件从 Web Dashboard 拉取数据，需要 Server Token 认证。

#### GET /api/sync/cloud-bans

获取所有已审核通过的云端封禁列表。

**响应:**
```json
{
  "bans": [
    {
      "xuid": "XUID",
      "playerName": "玩家名",
      "reason": "封禁原因",
      "evidence": "证据",
      "submittedBy": "提交者",
      "serverName": "来源服务器",
      "createdAt": "提交时间",
      "reviewedAt": "审核时间"
    }
  ]
}
```

#### GET /api/sync/group-bans?groups=CODE1,CODE2

获取指定群组的已审核封禁列表。

**响应:**
```json
{
  "groups": {
    "CODE1": {
      "xuid1": { "xuid": "...", "playerName": "...", "reason": "..." }
    }
  }
}
```

#### GET /api/sync/config

获取同步配置，包含备用验证服务器列表和托管群组信息。子端每次同步时自动调用。

**响应:**
```json
{
  "backupServers": [
    {
      "name": "备用服务器1",
      "url": "http://backup1:3002",
      "token": "backup-server-token",
      "description": "描述",
      "priority": 10
    }
  ],
  "hostedGroups": [
    { "code": "ABC12345", "name": "群组名", "description": "", "is_public": 1, "require_review": 1 }
  ],
  "serverTime": "2026-02-23T12:00:00.000Z"
}
```

### 备用验证服务器管理接口

以下接口需要管理员 JWT 认证。

#### GET /api/admin/backup-servers

获取所有备用验证服务器列表。

#### POST /api/admin/backup-servers

添加备用验证服务器。

**请求体:**
```json
{
  "name": "备用服务器名称",
  "url": "http://backup:3002",
  "token": "server-token",
  "description": "说明",
  "priority": 10
}
```

#### PUT /api/admin/backup-servers/:id

更新备用验证服务器。支持部分更新。

**请求体:** 同 POST，额外支持 `is_enabled` (boolean)。

#### DELETE /api/admin/backup-servers/:id

删除备用验证服务器。

### 群组链数据接口

以下接口由主服务器 (Web Dashboard) 提供，子端插件调用拉取群组数据。

#### GET /group-host/:code/status

获取群组链状态摘要。无需认证。

**响应:**
```json
{
  "code": "ABC12345",
  "name": "群组名称",
  "genesisHash": "64字符随机十六进制字符串",
  "seq": 42,
  "lastHash": "最新记录哈希",
  "totalRecords": 42,
  "activeBans": 30
}
```

#### GET /group-host/:code/chain

获取完整链数据。无需认证。

**响应:**
- Content-Type: `application/x-ndjson`
- 响应头 `X-Genesis-Hash`: 该链的创世哈希
- 响应头 `X-Chain-Seq`: 当前最大序号
- 响应头 `X-Chain-Hash`: 最新记录哈希
- Body: NDJSON 格式，每行一条 JSON 记录

**NDJSON 记录格式:**
```json
{"seq":1,"prevHash":"创世哈希","hash":"SHA256哈希","type":"ban","data":"Base64+zlib压缩数据","timestamp":"ISO8601","author":"提交者"}
```

#### GET /group-host/:code/since/:seq

获取指定序号之后的增量数据。无需认证。

**响应:**
```json
{
  "currentSeq": 42,
  "lastHash": "最新哈希",
  "records": [
    { "seq": 41, "prevHash": "...", "hash": "...", "type": "ban", "data": "...", "timestamp": "...", "author": "..." }
  ]
}
```

#### GET /group-host/:code/bans

获取当前有效封禁列表（已解压的可读格式）。无需认证。

**响应:**
```json
{
  "bans": [
    {
      "xuid": "XUID",
      "playerName": "玩家名",
      "reason": "封禁原因",
      "evidence": "证据",
      "serverName": "来源服务器",
      "author": "提交者",
      "timestamp": "时间",
      "seq": 5
    }
  ],
  "total": 30
}
```

#### POST /group-host/:code/submit

提交封禁到群组。需要 Server Token 认证。

**请求体:**
```json
{
  "xuid": "玩家XUID",
  "playerName": "玩家名",
  "reason": "封禁原因",
  "evidence": "证据描述",
  "serverName": "来源服务器"
}
```

**响应:**
- 需要审核时: `{ "ok": true, "status": "pending" }`
- 直接通过时: `{ "ok": true, "status": "approved", "seq": 43 }`

#### POST /group-host/:code/submit-user

Web 用户通过 Dashboard 提交封禁到 P2P 群组。需要 JWT 认证。群组成员、审核员、群主、管理员可提交。

**请求体:**
```json
{
  "xuid": "玩家XUID",
  "playerName": "玩家名",
  "reason": "封禁原因",
  "evidence": "证据描述"
}
```

**响应:** 同 POST /group-host/:code/submit

### 群组管理接口

以下接口用于管理集中式群组和查看群组统一信息。

#### GET /api/groups/:code

统一群组详情接口。自动识别集中式群组 (`ban_groups`) 和 P2P 托管群组 (`hosted_groups`)。支持可选 JWT 认证（登录用户可查看成员身份）。

**响应:**
```json
{
  "group": {
    "id": 1,
    "name": "群组名称",
    "code": "8A660330",
    "description": "描述",
    "is_public": 1,
    "require_review": 1,
    "member_count": 5,
    "ban_count": 12,
    "created_at": "2026-02-23 13:48:02",
    "type": "hosted",
    "membership": null
  }
}
```

`type` 字段为 `centralized`（集中式）或 `hosted`（P2P 托管）。P2P 托管群组额外返回 `chain_length` 字段。

#### GET /api/groups/:code/bans

统一封禁列表接口。集中式群组从数据库查询，P2P 托管群组从链数据实时构建。公开群组无需认证，非公开群组需要 JWT 且为群组成员。

**响应:**
```json
{
  "bans": [
    {
      "xuid": "XUID",
      "player_name": "玩家名",
      "reason": "封禁原因",
      "evidence": "证据",
      "submitter_name": "提交者",
      "status": "approved",
      "created_at": "时间"
    }
  ]
}
```

#### POST /api/groups/:code/bans

提交封禁到集中式群组。需要 JWT 认证，须为群组成员。

**请求体:**
```json
{
  "xuid": "玩家XUID",
  "playerName": "玩家名",
  "reason": "封禁原因",
  "evidence": "证据描述"
}
```

### 云端封禁接口

#### GET /api/cloud/bans

获取已审核通过的云端封禁列表。无需认证。支持分页。

**查询参数:** `page` (默认1), `limit` (默认50, 最大200)

#### POST /api/cloud/submit

提交封禁到云端审核。需要 JWT 认证。

**请求体:**
```json
{
  "xuid": "玩家XUID",
  "playerName": "玩家名",
  "reason": "封禁原因（必填）",
  "evidence": "证据描述",
  "serverName": "来源服务器"
}
```

#### GET /api/cloud/search?q=关键词

搜索云端封禁。无需认证。按玩家名、XUID、原因进行模糊搜索。

### 哈希链验证算法

第三方插件接入 P2P 群组时，需要实现以下验证逻辑:

**1. 获取创世哈希:**
```
GET /group-host/:code/status -> response.genesisHash
```

**2. 获取链数据:**
```
GET /group-host/:code/chain -> NDJSON 文本
```

**3. 逐行验证:**
```
prevHash = genesisHash
for each record in NDJSON:
    expectedHash = SHA256(prevHash + record.type + record.data + record.timestamp)
    if record.hash != expectedHash: 验证失败
    if record.prevHash != prevHash: 验证失败
    prevHash = record.hash
```

**4. 解压数据:**
```
decompressed = JSON.parse(zlib.inflate(Base64.decode(record.data)))
```

**5. 构建封禁索引:**
```
for each record:
    if record.type == "ban":  banIndex[decompressed.xuid] = decompressed
    if record.type == "unban": delete banIndex[decompressed.xuid]
```

---

## 数据存储

### BDS 插件数据

```
Meowdata/MOmniBan/
  config.json            -- 插件配置
  bans.json              -- 本地封禁记录
  players.json           -- 玩家身份记录
  links.json             -- IP/ClientId 关联
  cloud_cache.json       -- 云端封禁缓存
  backup_servers.json    -- 从主服务器获取的备用验证服务器列表
  group_chains/
    <code>/
      genesis.txt        -- 群组随机创世哈希
      chain.ndjson       -- 群组链式缓存
```

### Web Dashboard 数据

```
momniban-web/
  data/
    momniban.db        -- SQLite 数据库
    groups/
      <code>/
        genesis.txt    -- 链的随机创世哈希
        chain.ndjson   -- 链数据文件（权威源）
```

---

## 多平台支持

| 平台 | 状态 | 插件语言 |
|------|------|----------|
| BDS (Bedrock Dedicated Server) | 已实现 | JavaScript (LiteLoader) |
| Nukkit | 计划中 | Java |
| PocketMine-MP | 计划中 | PHP |

Web Dashboard 的所有 API 使用标准 HTTP JSON 协议，P2P 链数据使用 NDJSON 格式，压缩和哈希基于标准库 (zlib, SHA-256)。任何语言均可实现对应的客户端插件。

详细的插件适配要求和协议规范请参考 [MOmniBan.md](MOmniBan.md) 中的「多平台支持」章节。

---

## 许可证

All Rights Reserved. 开发者保留本项目源代码的所有权利。您可以自由分发和使用本插件，但未经开发者明确书面授权，不得对源代码进行修改、反编译或二次开发。
