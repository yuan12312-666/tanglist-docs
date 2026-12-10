# 自托管标准接口文档（同步协议 v1）

## 工作区 v2：长期计划（2026-10-23）

同步协议版本保持 1；客户端交换请求新增 `workspaceVersion: 2`。含计划实体的账号应拒绝未声明 v2 的旧客户端写入，返回 409／`client_upgrade_required`，读取快照仍保持兼容。工作区新增 `plans`、`planPeriods`、`planEntries`、`planAssets` 四个集合，实体类型分别为 `plan`、`planPeriod`、`planEntry`、`planAsset`。精确字段与约束见 `shared/plan-validation.mjs`；普通同步字段不包含图片字节。

计划保存周期、精度、时区、默认目标与默认外观；`targetDefaults` 保存默认目标的生效日期。周期使用 `memberId('planPeriod', planId, key)` 生成稳定 ID，保存当期目标、单位、精度、外观及目标变更历史。数量以 `10 ** precision` 倍的正整数存储；日期不得超过计划时区中的今天，记录必须引用同一计划下对应日期的周期。图片引用须属于当前账号已存在的图片元数据。

认证媒体接口同样位于既有 API 前缀下，沿用会话、Origin 和账号／实例断言：

- `POST /plan-assets`：`{asset: {id,mime,width,height,hash,createdAt,size}, data: "data:image/...;base64,..."}`，返回 `{asset}`。校验真实图片格式、尺寸、SHA-256 和容量；仅 JPEG／PNG／WebP，最长边 1600px，图片至多 1 MiB，该路由 JSON 上限 1450 KiB。
- `GET /plan-assets?id=...`：返回 `{asset,data}`，只允许访问当前账号的资源；未知 ID 返回 404。
- `POST /plan-assets`：`{action:"cleanup"}`，清理超过七天且没有保留引用的图片。引用和宽限期由服务端判断，规则见 [图片存储](plan-media-storage.md)。

资源字节计入现有账号容量；注销账号须级联清理。媒体不能通过普通实体字段写入，不应扩大其他同步请求的体积上限。

## 可选扩展：账号注销（2026-10-22）

客户端先调用认证的 `GET /account/deletion`，只有响应 `supported: true` 才展示入口。未支持的服务器返回 404 即可，客户端不回退到其他服务器执行注销。以下路径均位于本文既有 API 前缀下，沿用实例与账号断言、Origin 检查及会话传输规则。

- `GET /account/deletion` → `{ supported: true, methods: { password: boolean, wechat: boolean, sms: boolean } }`。
- `POST /account/deletion/verify`：`{ method: "password", password }`，或提供当前账号的微信 `challengeId/pollToken`、短信 `challengeId/claimToken/deviceId` 验证凭据。成功返回 `{ deletionToken, expiresAt }`；原微信／短信领取凭据同步消费，不创建或替换当前会话。`deletionToken` 与会话令牌不同，仅授权当前账号与当前会话的注销，在服务端仅保存其哈希，5 分钟有效。
- `POST /account/deletion`：`{ token: deletionToken, confirm: true, confirmation: "DELETE" }`，拒绝额外账号目标参数。成功返回 `{ deleted: true }` 并清除 Cookie，全部旧会话失效。客户端中文确认文字在提交前映射为协议常量 `DELETE`。
- `POST /account/deletion/result`：`{ token: deletionToken }`，可在会话失效后查询 `{ deleted: boolean }`，用于响应丢失和重启恢复。除该不可猜测凭据外不返回账号信息；完成回执保留 24 小时查询能力，未知或过期凭据返回 401。

验证错误账号返回 `deletion_account_mismatch`／401；注销凭据无效或会话不符返回 `invalid_deletion_proof`／401，超时返回 `deletion_proof_expired`／410；未明确确认返回 `deletion_confirmation_required`／400，付款未解决返回 `deletion_payment_pending`／409，过多验证返回 429。注销失败必须回滚全部数据，不得只撤销会话后返回成功。客户端仅凭明确成功响应或完成回执清理本机缓存。

实现者须清理账号全部同步数据、外部身份与领取凭据、设备会话和会员；对账所需交易记录须解除账号身份关联，迟到通知不得重建会员。历史备份与离线设备的限制须如实告知。该扩展不改变同步协议 v1 的必选能力字段。

日期：2026-10-21。适用范围：当前糖果清单 TangList 的桌面客户端及同源网页版。

项目为自托管提供客户端连接能力和本文接口规范，**不制作、分发或维护自托管服务器、容器、安装器、离线包及部署脚本**。需要自托管的用户根据本文自行实现、部署和运维服务端。现有 `server/` 与官方运维脚本服务于官方云，不作为面向用户的自托管发行物。

本文记录当前客户端实际使用的项目接口标准，不引入新协议或新云权益。自建实例独立管理账号、容量、注册方式和头像策略，无需官方账号、会员、激活或许可心跳。下面的兼容性清单用于验收用户自己的实现；发布文档不代表某个第三方实现已经通过验收。

## 1. 接入约定

- 服务器地址填写 HTTPS origin，例如 `https://sync.example.net`，不带 API 路径、用户名密码、查询或片段；全部接口使用固定前缀 `/todo/api/v1`。API 不返回重定向，客户端拒绝跟随重定向。
- 桌面端可选择自建 origin。网页版仅访问页面自身同源 API；若提供网页版，用户需自行准备同源页面和静态资源。无需开放跨域 Cookie 或通配 CORS。
- HTTP 仅在客户端明确允许的 loopback 开发环境可用（`localhost`、`127.0.0.1`、`[::1]`），不能用来替代远程 TLS 校验。
- POST 使用 `Content-Type: application/json`，正文必须为 JSON 对象；成功响应为 JSON，SSE 除外。JSON 响应使用 `Cache-Control: no-store`、`X-Content-Type-Options: nosniff`。
- 业务 ID、设备 ID 为匹配 `^[A-Za-z0-9_.:-]{1,200}$` 的字符串。版本、游标、序号为非负安全整数；操作序号从 1 开始。版本顺序由服务器决定，不使用设备时钟排序。
- 所有业务数据、设备序号、日志、回执、快照和头像均按认证账号隔离。实例 ID 和账号断言用于防止误投请求，不能代替会话认证。

### JSON 传输压缩（P3 兼容补充）

HTTP 压缩不改变本文 JSON 字段和同步语义，也不等同于字段增量协议。客户端可继续发送普通 JSON；浏览器和桌面 fetch 可透明读取标准 gzip 响应。

- 客户端通过 `Accept-Encoding: gzip` 协商。官方实现仅对成功的 `/exchange`、`/snapshot`、`/conflicts` 普通 JSON 响应尝试 gzip，正文至少 1024 字节且压缩后更小时才使用；这些接口返回 `Vary: Accept-Encoding`，`Content-Length` 为实际传输字节数。`gzip;q=0` 禁止 gzip，不能被通配符覆盖。
- 不支持压缩或未协商时仍返回普通 JSON。登录、会话、资料、错误响应与 SSE 不压缩；SSE 不等待压缩缓冲。
- 官方实现接受 `Content-Encoding: identity`（含未指定）或 `gzip` 的 JSON 请求，线上压缩正文与解压后正文均不得超过请求上限（默认 256 KiB）。不支持的编码返回 `415 unsupported_content_encoding`；损坏 gzip 返回 `400 invalid_gzip`；解压超限返回 `413 payload_too_large`，不执行账号写入。
- 用户自制服务端可保持无压缩实现；当前客户端正常上传仍使用普通 JSON，不以服务端支持 gzip 上传为连接前置。

### 1.1 实例身份与能力

公开 `GET /capabilities` 返回：

```json
{
  "serverInstanceId": "my-instance-01",
  "protocol": { "min": 1, "max": 1 },
  "deploymentMode": "self-hosted",
  "capabilities": { "sync": true, "profile": true, "events": true }
}
```

`serverInstanceId` 匹配 `^[A-Za-z0-9_-]{1,128}$`，必须持久保存；普通重启、代码升级保持不变，新独立实例使用新 ID。协议范围必须覆盖 1；自建服务器必须声明 `self-hosted`，不能冒充官方源。能力值必须为布尔值；完整兼容当前客户端应实现本文全部接口，不能仅返回能力声明。当前客户端不会根据 `profile: false` 自动移除资料请求，不应把能力开关当作省略接口的兼容保证。

`epoch` 是独立的同步数据世代标识，不等于实例 ID。整实例从旧备份恢复、丢失历史一致性时更换 epoch，防止旧客户端覆盖恢复结果；普通重启、单个账号的业务恢复不更换整个实例 epoch。

月末重复规则通过可选布尔能力 `monthlyRecurrence: true` 声明。支持时须保存任务的可选字段 `recurrenceDay`（1–31 的整数），并在二月等短月份之后恢复该日序。客户端在上传包含此字段的操作前重新验证能力；旧服务器缺少该能力时，本地队列保留并提示升级，不发送会被拒绝的字段。个人同步和协作清单使用同一规则。

新客户端在请求中发送 `X-CBoxTodo-Instance: my-instance-01`。除公开健康/能力探测外，不匹配时在执行认证/写入前返回 `409 server_instance_changed`。客户端会要求重新确认服务器，不能自动使用旧凭据绑定替换实例。

### 1.2 会话与请求头

保留线协议中的 `CBoxTodo` 名称和 `cboxtodo_session` Cookie 名，不能随产品显示名称变更。

| 字段 | 用途 |
| --- | --- |
| `X-CBoxTodo-Client: desktop` | 桌面请求分类；登录成功时返回 `token`，自身不构成认证 |
| `Authorization: Bearer <token>` | 桌面会话令牌，认证后的请求使用；令牌是 40–100 个 `[A-Za-z0-9_-]` 字符 |
| `Cookie: cboxtodo_session=<token>` | 网页同源会话，由 HttpOnly Cookie 管理，不向网页返回明文令牌 |
| `X-CBoxTodo-Account: <account.id>` | 已知账号后的身份断言；与认证账号不匹配返回 `401 account_changed`，不得先执行任何账号操作 |
| `X-CBoxTodo-Instance: <serverInstanceId>` | 已验证的实例断言；注册和登录也绑定当前实例 |
| `Origin: <服务器 origin>` | 网页 POST 必须精确匹配公开 origin；桌面主进程请求可不带 Origin |

HTTPS Cookie 设置 `Path=/todo/api/v1; HttpOnly; Secure; SameSite=Strict` 和过期时间。带错误 Origin 一律拒绝；缺少 Origin 的 Cookie 写入也不能仅凭 `desktop` 标记放行。桌面无 Origin 的写入使用桌面标记，已登录时使用 Bearer；认证接口本身不要求已有令牌。令牌需有足够随机性，服务端仅保存安全哈希，客户端按源和实例隔离保存。

当前官方实现会话有效期为 30 天，同一设备再次登录替换该设备旧会话。自建实现可自行设定有效期，必须正确返回 `expiresAt` 并在过期/撤销后拒绝访问，关闭对应 SSE。

## 2. 路由总表

以下路径均相对 `/todo/api/v1`。除标注“公开”外，均需会话认证和适用的账号/实例断言。

| 方法 | 路径 | 请求正文或参数 | 成功响应 |
| --- | --- | --- | --- |
| GET | `/health` | 公开 | `200 {status:"ok", protocolVersion:1}` |
| GET | `/capabilities` | 公开 | 200，见 1.1 |
| POST | `/register` | 公开，账号、密码、设备 | 201，会话及一次性恢复码 |
| POST | `/login` | 公开，账号、密码、设备 | 200，会话 |
| POST | `/recover` | 公开，账号、新密码、恢复码、设备 | 200，新会话及新恢复码 |
| GET | `/session` | 无 | 200，会话，不含 token/恢复码 |
| POST | `/logout` | `{}` | `200 {ok:true}` |
| GET | `/profile` | 无 | `200 {account:…}` |
| POST | `/profile` | `{avatar:…}` | `200 {account:…}` |
| GET | `/devices` | 无 | `200 {devices:[…]}` |
| POST | `/devices/revoke` | `{deviceId:…}` | `200 {ok:true}` |
| POST | `/snapshot` | 设备、可选快照 ID/偏移 | 200，冻结快照页 |
| POST | `/exchange` | v1 同步请求 | 200，变更页和持久化回执 |
| GET | `/conflicts` | `offset=0&includeResolved=true` | `200 {conflicts:[…],nextOffset:…,done:…}` |
| POST | `/conflicts/resolve` | ID、选择、远端字段版本 | 200，合并记录 |
| GET | `/events` | SSE，见第 7 节 | 200，`text/event-stream` |
| GET | `/storage` | 无，存储管理扩展 | `200 {revision,entityCount,currentBytes,totalBytes,currentLimit,totalLimit,entityLimit,trashCount,largestTasks}` |
| POST | `/storage/cleanup` | `{confirm:true,expectedRevision,taskIds?:string[]}`，存储管理扩展 | 200，清理后的存储用量 |

不支持的方法返回 405，未知路径返回 404。健康检查只代表服务存活，不证明认证、持久化或同步正确。

存储管理扩展沿用会话、账号与实例断言。`largestTasks` 最多返回 20 项未删除任务的 `{id,title,bytes}`；`taskIds` 最多 20 个不同 ID。清理必须明确确认且 `expectedRevision` 等于当前账号版本，否则返回 `400 invalid_request` 或 `409 storage_changed`。操作在同一事务中移除回收站和所选任务及其子任务/标签、已解决的合并历史与字段历史；旧回执去除正文但保留 payload_hash、实体/字段身份以及 applied/status/entityRevision/entityObserved 等因果元数据，确保丢失响应后的序号重放和依赖仍有效。保留紧凑墓碑和设备确认水位，失效冻结快照并提升 retention floor。旧游标返回 `resync_required`，客户端保留队列并读取新快照。此扩展不改变 v1 的核心交换和快照格式。

## 3. 账号、设备与资料

### 3.1 注册、登录、恢复

注册与登录正文格式相同：

```json
{
  "username": "alice",
  "password": "replace-this-example-password",
  "deviceId": "desktop-01",
  "deviceName": "我的电脑"
}
```

用户名按 NFKC → trim → 小写规范化，匹配 `^[\p{L}\p{N}_.-]{2,64}$`（Unicode）。密码 10–128 个字符，`deviceName` 可省略、最长 100 个字符。密码采用安全的加盐密码派生算法存储，不能保存明文或直接快速哈希。

会话响应示例（`token` 和恢复码均为待替换的示意值）：

```json
{
  "account": {
    "id": "account-01",
    "username": "alice",
    "membership": "free",
    "avatar": { "type": "initials" }
  },
  "deviceId": "desktop-01",
  "expiresAt": "2026-11-20T00:00:00.000Z",
  "token": "REPLACE_WITH_A_RANDOM_SESSION_TOKEN",
  "recoveryCode": "REPLACE_WITH_A_ONE_TIME_RECOVERY_CODE"
}
```

`token` 仅桌面注册/登录/恢复响应返回。`recoveryCode` 仅注册/恢复时展示一次，登录和会话读取不返回；服务端只保存恢复码安全哈希。`account.id` 在该实例内唯一且稳定，不能用不同账号共享 ID。

`POST /recover` 在相同正文中添加 `recoveryCode`，`password` 表示新密码。成功后必须原子地消费旧恢复码、更新密码、轮换恢复码、撤销全部旧会话/设备并创建新设备会话；并发重复使用旧恢复码只能一次成功。旧 SSE 关闭。常见失败：用户名占用 409，登录错误 401，恢复码错误/已用 401。

公开注册是否允许、管理员如何预建账号由用户自行设计。即使关闭公开注册，也需按本规范返回结构化错误，保留已有账号登录、恢复和本地使用；本文不提供管理后台或管理员初始化接口。

### 3.2 设备

`GET /devices` 仅返回当前账号的有效设备：

```json
{
  "devices": [
    { "id": "desktop-01", "name": "我的电脑", "expiresAt": 1795132800000, "createdAt": 1792540800000 }
  ]
}
```

注意设备列表中的两个时间是 Unix 毫秒数；会话的 `expiresAt` 为 ISO 字符串。撤销设备后删除/失效其全部会话并关闭通知连接，不能只在界面隐藏。快照和 exchange 的 `deviceId` 必须等于会话授权的设备，否则返回 `403 invalid_device`。

### 3.3 头像与 membership 兼容字段

公开账号对象包含 `id`、`username`、`membership`、`avatar`，在会话、资料和 exchange 响应中保持一致。`membership` 为 `free` 或 `premium`，是当前客户端的兼容字段：客户端仅在 `premium` 时提交上传图片；自建实例可自行映射自己的头像托管策略，无需购买或查询官方会员。该字段不能赋予任何官方云权益。

`POST /profile` 仅接受 `{ "avatar": <下列之一> }`：

- `{ "type": "initials" }`：首字头像。
- `{ "type": "preset", "id": "kitten" }`：预制编号，允许 `kitten`、`corgi`、`bunny`、`panda`、`bear`、`fox`、`penguin`、`frog`、`otter`、`chick`。
- `{ "type": "upload", "dataUrl": "data:image/webp;base64,..." }`：仅静态 WebP/JPEG；解码图片为 128–512px 正方形，二进制最多 150 KiB。客户端原图可为 PNG，但裁切后上传的线格式为上述两种。验证真实格式、尺寸和字节数，拒绝 SVG、外链和动画。

头像独立于任务实体和业务导出，服务端修改头像要更新账号 revision 并发送版本提示；读取时返回同一账号当前头像。官方现有上传门槛与未来 39 元资源计划不是自建实例的付费要求。

## 4. 实体与字段

同步传输扁平实体，不能用覆盖整个工作区的 CRUD 代替字段版本和操作回执。

```json
{
  "kind": "list",
  "id": "list-01",
  "data": { "name": "个人", "archived": false },
  "fieldRevisions": { "name": 2, "archived": 2 },
  "revision": 2,
  "tombstone": false
}
```

`revision` 为账号内单调递增的服务器版本；每个改变字段的 `fieldRevisions` 标明它最后变化的版本，未出现字段的基线为 0。永久删除仍保留相同 kind/ID 的墓碑和版本信息。

| kind | 允许的 data 字段 | 创建必需字段 |
| --- | --- | --- |
| `list` | `name, color, emoji, archived, mergedInto` | `name` |
| `task` | `title, notes, listId, due, deadline, deadlineTime, time, endDue, endTime, priority, done, deleted, deferred, pinned, abandoned, parentId, repeat, createdAt, completedAt, recurrenceParentId, recurrenceRootId, recurrenceIndex, recurrenceDay` | `title` |
| `subtask` | `taskId, title, done, position` | `taskId, title` |
| `tag` | `taskId, name, present` | `taskId, name` |
| `habit` | `name, color, emoji, archived` | `name` |
| `checkin` | `habitId, date, checked` | `habitId, date, checked` |
| `session` | `date, minutes, task, startedAt, completedAt` | `date, minutes` |

字段校验与默认值：

- 布尔：`done/deleted/deferred/pinned/abandoned/archived/checked/present`。`position/recurrenceIndex` 为非负安全整数；`priority` 为 0–3；`minutes` 为有限数字，`0 < minutes <= 525600`。
- `name/title` 为非空白字符串，UTF-8 最多 4096 字节；`notes` 最多 64 KiB；`color/emoji` 最多 128 字节；专注记录 `task` 是标题字符串，最多 4096 字节，不是任务外键。
- `taskId/habitId/listId/recurrenceParentId/recurrenceRootId/mergedInto` 使用业务 ID；`parentId` 额外允许空串。未设置的可选引用省略，不能随意用 `null`。
- `date` 为真实 `YYYY-MM-DD`；`due/deadline/endDue` 额外允许空串；`time/endTime/deadlineTime` 为 `HH:mm` 或空串。`due` 是计划日，`deadline` 是独立硬截止，不能互相覆盖。
- `repeat` 为 `""/daily/weekly/monthly`；`createdAt` 为 ISO 日期时间字符串；`startedAt/completedAt` 额外允许 `null`。设备时间是业务值，不能作为冲突胜负依据。
- 新任务补默认 `notes:"", listId:"inbox", due:"", deadline:"", time:"", priority:0, done:false, deleted:false, repeat:""` 和服务器 ISO `createdAt`；子任务补 `done:false, position:0`；session 补 `task:""`；list/habit 补 `archived:false`；tag 补 `present:true`。默认字段也分配字段版本。其他可选字段可省略，客户端按本地模型补齐。
- 新账号创建 `list/inbox`，名称 `收集箱`、颜色 `#8d96a8`、图标 `Inbox`、`archived:false`，并写入初始版本。收集箱不能永久删除、归档或合并到其他清单。

子任务、标签、打卡是独立实体。task 的清单、subtask/tag 的任务、checkin 的习惯必须存在且未永久删除；软删任务也阻止子实体写入。拒绝父任务循环、清单合并循环和无效合并目标；`mergedInto` 保留别名，不能直接遗忘旧 ID。

标签和打卡使用确定性 ID：`kind + ":" + hex(SHA256(UTF8(JSON.stringify([parentId, value]))))`，kind 分别为 `tag/checkin`，value 为标签名/日期。重复任务沿用客户端传来的确定性 ID；相同 `(recurrenceRootId, recurrenceIndex)` 只能对应一个后继，防止双设备生成重复记录。算法见 [实体投影与 ID](../shared/sync-protocol.mjs)。

## 5. 冻结快照

首次绑定、游标过期或 epoch 变化时，用 `POST /snapshot` 重建基线。第一页：

```json
{ "deviceId": "desktop-01" }
```

响应：

```json
{
  "snapshotId": "snapshot-01",
  "epoch": "epoch-example-01",
  "highWater": 1,
  "entities": [
    {
      "kind": "list", "id": "inbox",
      "data": { "name": "收集箱", "color": "#8d96a8", "emoji": "Inbox", "archived": false },
      "fieldRevisions": { "name": 1, "color": 1, "emoji": 1, "archived": 1 },
      "revision": 1, "tombstone": false
    }
  ],
  "nextOffset": 1,
  "done": true
}
```

后续正文为 `{deviceId, snapshotId, offset:<上一页 nextOffset>}`。第一次 offset 只能为 0；页内容来自**同一冻结数据集**，包含墓碑，所有页的 epoch/highWater 一致，不得实时扫描正在变化的当前表来拼页。`nextOffset` 为记录偏移，不是 revision。

完成全部页面后，客户端用 highWater 作为增量 cursor，再拉取冻结期间的新变更。快照不存在返回 `404 snapshot_not_found`；过期/世代失效返回 `409 snapshot_expired`，客户端有限重试从第一页开始。不能把错误当作空账号。快照必须按账号隔离并限制并发与有效期；当前实现最多两个冻结副本、有效期 10 分钟，可复用同世代同版本快照，已完成副本可被淘汰。

## 6. 增量交换与写入

### 6.1 请求与响应

`POST /exchange` 请求示例：在上述快照后创建一个清单。

```json
{
  "protocolVersion": 1,
  "deviceId": "desktop-01",
  "epoch": "epoch-example-01",
  "cursor": 1,
  "operations": [
    {
      "seq": 1, "kind": "list", "id": "list-01", "action": "put",
      "fields": { "name": { "value": "个人", "base": 0 } }
    }
  ]
}
```

在没有其他并发修改的示例账号中响应：

```json
{
  "protocolVersion": 1,
  "epoch": "epoch-example-01",
  "cursor": 2,
  "highWater": 2,
  "hasMore": false,
  "changes": [
    {
      "kind": "list", "id": "list-01", "data": { "name": "个人", "archived": false },
      "fieldRevisions": { "name": 2, "archived": 2 }, "revision": 2, "tombstone": false
    }
  ],
  "receipts": [
    {
      "seq": 1, "status": "applied", "applied": { "name": 2, "archived": 2 },
      "conflicts": [], "revision": 2, "entityRevision": 2, "entityObserved": false
    }
  ],
  "conflicts": [],
  "ackSequence": 1,
  "retryAfter": 2,
  "pendingMerges": false,
  "hasLaterChanges": false,
  "account": { "id": "account-01", "username": "alice", "membership": "free", "avatar": { "type": "initials" } }
}
```

纯拉取使用 `operations:[]`。首次空基线允许 `epoch:null,cursor:0`，不能据此绕过旧游标/世代恢复要求。每轮先拉取后上传。

分页第一次由服务器确定 `highWater`，后续请求带相同 highWater；按 immutable revision 日志顺序返回 `cursor < revision <= highWater` 的变更。`cursor` 只推进到已扫描交付的位置；仅在确认窗口内无剩余业务日志时可跨过纯资料版本间隙。`hasMore` 表示该窗口未拉完，`hasLaterChanges` 表示窗口外又有新版本，完成后开新窗口继续。不能把最新账号版本直接当作“已交付全部变更”的 cursor。

### 6.2 操作、因果依赖与冲突

操作仅包含 `seq, kind, id, action, fields?, baseRevision?`：

| action | 格式与语义 |
| --- | --- |
| `put` | 非空 `fields`，每个字段为 `{value,base}`；支持新增和字段级修改 |
| `remove` | 必须有 `baseRevision`，fields 省略或 `{}`；永久删除，保留墓碑 |
| `restore` | 仅 task，fields 仅含 `deleted:{value:false,base:…}`；恢复软删任务，不能复活永久墓碑 |

`base` 为最后观察到的该字段版本；新字段为 0。`baseRevision` 表示最后观察到的整实体版本，删除必须精确匹配。两者也可用 `{ "seq": <本设备更早操作序号> }`：服务器从**同账号、同设备、同实体**的持久回执解析字段应用版本。引用操作必须更早且确实应用了该字段；整实体依赖还要求前次操作状态 applied 且观察到了整实体版本。依赖不存在、已清理或未应用，不能凭序号猜测基线。

不同字段并发可合并；同字段基线落后且新值不同，采用后提交到服务端的值，同时保存双方值的自动合并记录。任务已软删、实体已永久删除、无效父引用或因果依赖、未观察到的永久删除、恢复软删基线不匹配时保留远端并记录未采用的本地内容。某操作可以部分字段成功、部分产生冲突；不能把 status=conflict 理解成整操作回滚。相同值无需制造新字段版本。

### 6.3 持久回执和重试

- 每个 `(账号, deviceId)` 保存永久单调确认水位，从 seq=1 连续接受操作。断序返回 `409 sequence_gap` 和顶层 `expectedSequence`；同序号不同内容返回 `409 sequence_reuse`。
- 首次接收时，在同一持久事务内写实体、字段版本、日志、完整回执与设备确认水位，成功提交后才响应。按序处理；若后续操作失败，前面已提交的操作可能已经生效，客户端原样重试整批仍须安全。
- 回执含 `seq,status,applied,conflicts,revision`；普通回执另含 `entityRevision,entityObserved`，非法操作另含 `error:{code,message}`。`applied` 是字段到应用版本的映射，永久删除用 `$entity`；保留所有被接受字段的版本，即使同时有冲突。
- 状态为 `applied/conflict/invalid/duplicate`。合法序号上的无效业务操作也持久确认并返回 invalid，避免堵住后续序号。请求格式整体错误、配额失败则不能伪造成功回执。
- 丢响应后以完全相同的操作内容重试，返回原回执。回执过期后仍保留永久确认水位；旧序号返回 duplicate、`forcePull:true` 和确认水位，不重新执行。仍保存内容哈希时必须拒绝更改旧序号内容。
- 响应达到上限可只处理批次前缀；只为已提交操作返回回执，其余留待下次。客户端只移除明确回执确认的操作，不能用 `ackSequence` 或 HTTP 200 推断本批全部成功。
- 回执冲突内容过大时，可在响应中只返回 `{id}` 引用，完整值须已持久保存并可从后续变更日志/合并记录取得。

epoch 不符、cursor 低于保留水位或超过最新版本、highWater 超出有效范围返回 `409 resync_required` 和顶层 `epoch`。客户端保留本地工作区与待发队列并走快照恢复；服务端不能悄悄从零接受旧请求。

### 6.4 合并记录

变更数组中除了实体，还可出现 `{type:"conflict",revision,conflicts:[…]}`。每条记录包含 `id,kind,entityId,field,localValue,remoteValue,baseRevision,remoteRevision,createdAt,resolved`；自动处理的记录另含 `automatic:true,choice:"local"|"remote",resolvedAt`。字段为 `$entity` 时表示整实体操作；无值用 null。

`GET /conflicts?offset=0&includeResolved=true` 返回记录、nextOffset、done。默认仅未处理记录；当前策略自动归档，所以完整历史必须带 includeResolved。记录顺序为创建时间、ID；偏移分页不是冻结快照，持续变化时以 ID 去重。

`POST /conflicts/resolve` 正文 `{id,choice:"local"|"remote",remoteRevision}`，返回记录本身。已处理记录幂等返回；旧未处理记录选 local 时须重新验证字段版本、父引用和墓碑，远端变化返回 `409 conflict_changed`。新产生的分歧默认自动归档，客户端不需要逐条人工选版本。历史回执重放不能把已处理记录重新打开。

## 7. SSE 版本提示

`GET /events` 是单向提示，不承载任务正文或写入确认。桌面使用相同 Bearer/账号/实例请求头。浏览器 EventSource 使用同源 Cookie，并通过 `expectedAccountId`、`expectedServerInstanceId` 查询参数传断言；服务端需验证所有提供的断言，不能在冲突时任选一个通过。URL 不放令牌、密码或恢复码。

成功使用 `Content-Type: text/event-stream; charset=utf-8`、`Cache-Control: no-store`、`X-Accel-Buffering: no`；代理不可缓冲 SSE。连接时及账号变更后发送：

```text
event: revision
data: {"revision":2,"epoch":"epoch-example-01"}

```

可合并约 1 秒内的连续提示，每 45 秒发送 `: heartbeat` 注释保持连接。会话过期、退出、恢复密码、设备撤销时关闭受影响连接；慢连接背压也可断开，客户端回退轮询。SSE 丢失、重复、断线都不能影响正确性：重连/恢复前台后仍通过 exchange 校准，不以 SSE 的 revision 直接推进 cursor。连接满额返回 429 和 Retry-After。

## 8. 错误、限额与运行边界

错误采用统一结构，附加信息放顶层：

```json
{
  "error": { "code": "sequence_gap", "message": "Submit the missing device operation first." },
  "expectedSequence": 2
}
```

| HTTP | 常见 code | 客户端/实现处理 |
| --- | --- | --- |
| 400 / 415 | `invalid_request, invalid_json, invalid_gzip, invalid_credentials, invalid_avatar, unsupported_media_type, unsupported_content_encoding` | 修正请求，不返回 HTML 错误页 |
| 401 | `unauthorized, invalid_credentials, invalid_recovery, account_changed` | 停止当前认证操作；保留本地内容，重新登录/确认账号 |
| 403 | `invalid_origin, invalid_device, membership_required` | 拒绝未经授权的来源、设备或头像托管操作 |
| 404 | `not_found, device_not_found, snapshot_not_found, conflict_not_found` | 按具体资源处理；快照缺失需重建 |
| 409 | `username_taken, device_limit, server_instance_changed, sequence_gap, sequence_reuse, resync_required, snapshot_expired, conflict_changed` | 按身份/版本/资源原因处理，不盲目重放改写内容 |
| 413 | `payload_too_large, quota_exceeded, response_full` | 保留未确认操作；缩小批次或处理容量问题 |
| 429 | `rate_limited, auth_busy, snapshot_limit, event_limit` | 顶层 retryAfter（秒）并设置同值 Retry-After 头，退避重试 |
| 408 / 503 / 500 | `request_timeout, database_busy, internal_error` | 保留原操作，按退避原样重试；内部细节不外泄 |

当前客户端每批最多 100 操作，正文硬上限 256 KiB（客户端约 250 KiB 留余量）；每页最多 500 记录/512 KiB，单字段 JSON 编码额外限制 240 KiB。实现必须接受这些合法客户端批次或提供明确兼容错误，不可静默截断内容。响应限制也包含回执、冲突和 JSON 开销；至少让一个合法实体/合并记录可独立交付，避免分页永不前进。

官方当前默认策略为：每设备 60 请求/分钟、每账号 180 请求/分钟、突发 10/秒；10 个有效设备/账号、10 个 SSE/账号、500 个全局 SSE；注册 3/设备/小时（不按共享出口 IP 合并配额）；协议历史/回执默认 90 天，50,000 实体、50 MiB 当前数据、200 MiB 内部总量。这些是现有实现参考，**不是自建实例的收费档位或强制容量**。自建者自行决定资源策略，并对限流/配额返回明确错误、保留已确认数据；清理日志时仍保留设备确认水位、墓碑和旧 cursor 重建语义。

自建者负责注册管理、TLS、可信代理/IP、密码与令牌安全、备份、恢复、存储事务、日志脱敏及服务可用性。业务在客户端与用户实例直接传输，不调用官方认证、转发、会员、通知或备份服务。客户端自建模式默认严格网络策略；服务端自身是否出站由实现者验证，不能仅凭客户端严格模式推断服务器无外部请求。当前协议非端到端加密，服务端可处理明文业务字段。

## 9. 最小联调顺序与验收清单

联调顺序：能力探测 → 注册/登录并保存一次性恢复码 → 读取全部冻结快照 → 纯拉取到 highWater → 提交不可变操作 → 处理持久回执并继续分页 → 第二设备登录和拉取 → SSE/轮询校准。服务恢复返回新 epoch 时先保留本地副本，再重新认证/快照确认；不直接上传旧队列覆盖恢复结果。

以下是用户自行实现服务器时的验收要求，不是项目承诺制作的服务端测试或部署工具：

| 场景 | 预期 |
| --- | --- |
| HTTPS origin、公开 capabilities、实例重启 | 固定 API 前缀可用，模式匹配，实例 ID 持久且区别于 epoch |
| 无官方账号、阻断官方域名 | 注册/登录/恢复、两设备编辑、离线补传、设备撤销均可独立完成 |
| 同名账号/相同 ID 出现在不同实例 | 本地工作区与令牌不混用；更换同源实例时旧断言被拒绝 |
| Cookie POST 错误/缺失 Origin；伪造账号/设备断言 | 操作执行前拒绝，无跨账号读取/修改 |
| 响应丢失、批次部分提交、原操作重试 | 不重复执行，回执真实，只有明确确认的队列项被移除 |
| 断序、同序号异内容、引用未应用的旧操作 | 明确拒绝或归档，不能猜基线或跳过序号 |
| 双设备改不同字段/同字段 | 分字段合并；同字段按服务端提交顺序，双方内容可取回 |
| 删除与离线编辑、子实体父引用、重复任务、清单合并 | 墓碑不复活、父引用有效、后继不重复、别名可识别 |
| 超过一页的快照/变更，中途并发写入 | 冻结快照一致、highWater 固定、cursor 不跳过日志，无漏记录 |
| SSE 断线、限流、慢连接、会话/设备撤销 | 退避/轮询后收敛，撤销立即生效，不泄漏其他账号提示 |
| 配额、超长字段、过期日志、恢复旧备份 | 错误明确，待发内容保留；永久水位/墓碑保留，必要时 resync |
| 服务端重启与备份恢复 | 已确认写入持久；整实例旧备份恢复更换 epoch，保留正确实例身份 |

协议实现参考：[传输层](../src/sync/transport.mjs)、[客户端队列与回执](../src/sync/engine.mjs)、[字段与 ID](../shared/sync-protocol.mjs)、[服务器选择验证](../shared/sync-server.mjs)、[头像校验](../shared/avatar.mjs)。仓库现有 [store 测试](../tests/sync-store.test.mjs)、[server 测试](../tests/sync-server.test.mjs)、[实例选择测试](../tests/sync-server-selection.test.mjs) 可帮助理解边界，不能代替对用户实际服务端的联调。

后续兼容性变更需同步本文和客户端能力协商；P3 等未来压缩、字段增量和官方恢复/支付接口未发布前，不属于本 v1 合约。当前客户端用法与官方运维见 [SYNC.md](SYNC.md)，项目范围见 [路线图](CLOUD-MEMBERSHIP-SELF-HOSTING.md)，本文校验见 [文档验收记录](qa/2026-10-21/self-hosted-api/README.md)。
