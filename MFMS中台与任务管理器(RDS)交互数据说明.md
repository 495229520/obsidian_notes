# MFMS 中台与任务管理器（RDS）通讯数据交互说明

| 项 | 内容 |
|---|---|
| 文档版本 | v2.0（最新调整版） |
| 日期 | 2026-11-24 |
| 通信方式 | MySQL 8.0+ 共享交接表 + Redis 7 Streams |
| 公共基座 | `mfms-rds-bridge 0.1.0` |
| 适用项目 | 钢研（`gangyan`，RDS `6880ef7`）、上海轨交（`rail-transit`，RDS `f869c814`）、博赛德（`bosaide` / `feature_vis`） |

> 本文档描述最新调整后的 **MFMS 任务桥接中台** 与 **任务管理器（RDS 调度执行端）** 之间的数据流与数据格式。三项目共用同一套基座通信模式与固定 8 字段回执契约，仅在任务 `context` 形态、状态事件扩展字段及门控/回执白名单上按项目隔离。

---

## 1. 交互通道定义

| 方向 | 载体类型 | 通道 / 表名 | 读写边界与说明 |
|---|---|---|---|
| 下行（中台 → RDS） | MySQL 表 | `logisticsTaskRecord` | 任务主记录表（12 列）。中台单写，RDS 只读；保存不可变原始 `context` 与统一 `task_status` |
| 下行（中台 → RDS） | MySQL 表 | `logisticsTaskOutBox` | 任务交接队列表（7 列）。中台与 Record 同事务插入 `status=0`；RDS 轮询领取并维护 `0→1→2/3` |
| 上行（RDS → 中台） | Redis Stream | `{project}:scheduler:events` | 执行事件流。每条消息固定单个 `data` 字段承载 JSON；中台消费组 `middleware` / `rail-middleware` / `gangyan-middleware` |
| 下行（中台 → RDS） | Redis Stream | `{project}:middleware:results` | 业务回执与门控放行流。每条消息固定单个 `data` 字段承载 8 字段 JSON；RDS 消费组 `scheduler` |

`{project}` 为项目前缀，对应 `RDS_PROJECT` 环境变量：

- 钢研：`gangyan`（`gangyan:scheduler:events` / `gangyan:middleware:results`）
- 上海轨交：`rail-transit`（`rail-transit:scheduler:events` / `rail-transit:middleware:results`）
- 博赛德：`bosaide`（`bosaide:scheduler:events` / `bosaide:middleware:results`）

> 约束：入站事件流与出站回执流严禁同名；数据库禁止使用触发器生成 OutBox；中台私有表（`logisticsBridgeEvent`、`logisticsBridgeNotification`、`logisticsBridgeDiagnostic`、`logisticsBridgeDoor`、`logisticsBridgeLegacyAck`、`logisticsTaskStepState`、`railInspectionProgress`）不对 RDS 开放读写。

---

## 2. 数据格式定义

### 2.1 任务下发（MySQL 双表事务交接）

中台受理上游任务后，在同一 MySQL 连接的单个 InnoDB 事务内分别生成两个独立 64-bit 有符号 Snowflake 主键，同步写入 `logisticsTaskRecord` 与 `logisticsTaskOutBox`，`COMMIT` 后才向上游确认受理。两表中的 `context` 与 `payload` 严格保持**完全相同的不可变 JSON**。

#### 共享两表核心字段

**`logisticsTaskRecord`（12 列，中台单写）：**

| 字段 | 类型 | 初始值 / 说明 |
|---|---|---|
| `id` | `BIGINT` | 主键，中台独立 Snowflake ID（无 `AUTO_INCREMENT`） |
| `task_code` | `VARCHAR(768)` | 唯一键（`utf8mb4_0900_bin` NO PAD），原样保留上游任务号 |
| `context` | `JSON` | 任务不可变上下文，结构见 2.1.1 – 2.1.3 |
| `task_status` | `INT` | 初始为 `1`（已生成），随 RDS 事件与门控结果更新 |
| `door_request_id` | `VARCHAR(128)` | 可空；当前活动开门请求 UUID |
| `arrived_storage_code` | `VARCHAR(768)` | 可空；当前确认到达的业务库位码 |
| `created_at` | `DATETIME(3)` | UTC 创建时间 |
| `started_at` | `DATETIME(3)` | 可空；首张运单正式下发时间（UTC） |
| `ended_at` | `DATETIME(3)` | 可空；任务终态结束时间（UTC） |
| `ended_reason` | `VARCHAR(1024)` | 可空；结束/失败文字原因 |
| `error_code` | `JSON` | 可空；RDS 上报的原始错误码（仅允许 JSON 标量，保留字符串前导零） |
| `updated_at` | `DATETIME(3)` | UTC 最近更新时间 |

**`logisticsTaskOutBox`（7 列，中台初写、RDS 消费维护）：**

| 字段 | 类型 | 初始值 / 说明 |
|---|---|---|
| `id` | `BIGINT` | 主键，独立 Snowflake ID（与 `Record.id` 不相同） |
| `logistics_task_id` | `BIGINT` | 唯一外键，引用 `logisticsTaskRecord.id` |
| `payload` | `JSON` | 与 `Record.context` 完全一致的不可变任务 JSON |
| `status` | `INT` | 初始为 `0`；RDS 维护 `0→1→2/3`，见 3.2 |
| `created_at` | `DATETIME(3)` | UTC 创建时间 |
| `ended_at` | `DATETIME(3)` | 可空；OutBox 投递完成时间 |
| `updated_at` | `DATETIME(3)` | UTC 更新时间 |

---

#### 2.1.1 钢研 V2 任务 `context / payload`（RDS `6880ef7`）

装车（`area_to_agv`，1–2 件；卸车为 `agv_to_area`，`source`/`target` 的 `kind` 互换）：

```json
{
  "schemaVersion": 2,
  "project": "gangyan",
  "taskCode": "3f2a9c8e1b4d4a7fa1234567890abcde",
  "operation": "area_to_agv",
  "groupId": "batch001-AGV-1",
  "priority": 5,
  "timestamp": "2026-11-20T10:00:00+08:00",
  "steps": [
    {
      "order": 1,
      "source": {
        "kind": "rack",
        "stationCode": "DED_1",
        "storageCode": "2",
        "name": null,
        "openDoor": false
      },
      "target": {
        "kind": "agv",
        "stationCode": "DED_1",
        "storageCode": "1",
        "name": null,
        "openDoor": false
      },
      "details": {
        "inspectionItems": null,
        "containerCode": "CARRIER-A",
        "containerSize": "A"
      }
    }
  ]
}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `schemaVersion` | int | 固定 `2`（`6880ef7` 拒收新的 V1 任务） |
| `project` | string | 固定 `"gangyan"` |
| `taskCode` | string | 32 位 hex 业务任务号（平台原 `taskId`） |
| `operation` | string | `"area_to_agv"`（装车，RDS 映射 `load`）或 `"agv_to_area"`（卸车，RDS 映射 `unload`） |
| `groupId` | string | 非空且 ≤128 字符；关联同组装车与卸车，RDS 据此关联原车 |
| `priority` | int | 1–10 整数，数值越大越优先（上游缺省/`null` 时中台补 `1`） |
| `timestamp` | string/null | ISO 8601 北京时间 `+08:00`；上游缺单任务时间时为 `null` |
| `steps` | array | 1–2 项，按 `order` 从 `1` 连续递增，每项对应一件基板 |
| `steps[].source / target` | object | `area_to_agv` 为 `rack → agv`；`agv_to_area` 为 `agv → rack` |
| `*.kind` | string | `"rack"`（设备货架侧）或 `"agv"`（车仓侧） |
| `*.stationCode` | string | 导航地码；设备侧取 `areaNo`，车仓侧沿用同一步设备侧地码 |
| `*.storageCode` | string | 库位/仓号；设备侧取 `kitNo`，车仓侧为 `"1"`–`"4"` 且同任务内不重复 |
| `*.openDoor` | bool | 该端是否需要开门（来自路线配置）；可选 `levelNo`、`columnNo`（`6880ef7` 当前忽略层列） |
| `steps[].details` | object | `inspectionItems` 固定 `null`；`containerCode` 为载具编码；`containerSize` 为 `"A"` / `"B"` |

---

#### 2.1.2 上海轨交 V2 任务 `context / payload`（RDS `f869c814`）

```json
{
  "schemaVersion": 2,
  "project": "rail-transit",
  "type": "inspection",
  "taskCode": "RAIL-20261124-001",
  "priority": 5,
  "timestamp": "2026-11-24 10:00:00",
  "groupId": null,
  "steps": [
    {
      "order": 1,
      "source": null,
      "target": {
        "kind": "ground",
        "stationCode": "ST-01",
        "name": "1号巡检点",
        "storageCode": null,
        "openDoor": false
      },
      "details": {
        "inspectionItems": [
          {"item": "thermal", "threshold": 60}
        ]
      }
    }
  ],
  "requestHash": "e3b0c44298fc1c149afbf4c8996fb924..."
}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `schemaVersion` | int | 固定 `2` |
| `project` | string | 固定 `"rail-transit"` |
| `type` | string | 固定 `"inspection"` |
| `taskCode` | string | 非空唯一任务编号 |
| `priority` | int | 1–10 整数 |
| `timestamp` | string | 北京时间，严格匹配 `yyyy-MM-dd HH:mm:ss` |
| `groupId` | null | 固定 `null` |
| `steps` | array | 按上游 `stations[].order`（不重复正整数）升序排列；允许同一 `stationCode` 多次出现 |
| `steps[].source` | null | 固定 `null` |
| `steps[].target` | object | `kind="ground"`、`stationCode` 非空、`name` 为字符串或 `null`、`storageCode=null`、`openDoor=false` |
| `steps[].details.inspectionItems` | array | 原样透传上游该站点的 `inspection_items` |
| `requestHash` | string | 上游归一化完整请求（含扩展字段）的 SHA-256 摘要，用于同号重发幂等与冲突判定 |

---

#### 2.1.3 博赛德 6 字段任务 `context / payload`

```json
{
  "taskCode": "20260731001",
  "startStorageCode": "RAfCK01-1-1-1",
  "endStorageCode": "AGV01-1-1",
  "containerCode": "LH001",
  "startStorageOpenDoor": true,
  "endStorageOpenDoor": true
}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `taskCode` | string | 上游唯一任务编号 |
| `startStorageCode` | string | 气罐起始业务点位 |
| `endStorageCode` | string | 气罐目标业务点位（严禁与起点相同） |
| `containerCode` | string | 气罐编号 |
| `startStorageOpenDoor` | bool | 到起点抓取前是否需要开门 |
| `endStorageOpenDoor` | bool | 到终点放下前是否需要开门 |

---

### 2.2 执行事件上报（RDS → 中台）

Stream：`{project}:scheduler:events`

每条 Redis Stream 消息仅允许包含单个键 `"data"`，其值为严格 UTF-8 JSON 字符串（禁止重复键、NaN/Infinity、未配对代理项）。RDS 内部元数据（如 `_scheduler`）必须在发送前剥离，不得在线上传输。

#### 2.2.1 生命周期、控制与故障事件（三项目通用基础形态）

适用于状态 `2`（入队）、`3`（分配）、`100`（挂起，钢研/轨交）、`301`（超时）、`501`（异常失败）、`503`（下发失败）、`504`（分配失败）、`601`（人工取消）。

```json
{
  "eventId": "scheduler-3f2a9c8e-2",
  "taskCode": "3f2a9c8e1b4d4a7fa1234567890abcde",
  "sequence": 2,
  "taskStatus": 3,
  "storageCode": null,
  "startedAt": "2026-11-24T02:00:05.120Z"
}
```

终态失败示例（`501` / `503` / `504` / `301` / `601`）：

```json
{
  "eventId": "scheduler-3f2a9c8e-8",
  "taskCode": "3f2a9c8e1b4d4a7fa1234567890abcde",
  "sequence": 8,
  "taskStatus": 501,
  "storageCode": null,
  "endedAt": "2026-11-24T02:03:12.450Z",
  "endedReason": "arm grasp failed after retries",
  "errorCode": "E_ARM_0012"
}
```

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `eventId` | string | 是 | 全局唯一事件 ID（≤128 字符），用于去重与回执关联 |
| `taskCode` | string | 是 | 对应任务编号（≤768 字符） |
| `sequence` | int | 是 | 每任务从 `1` 开始连续递增正整数；重试不变、重启不重置；中台生成的 `1/5/8` 不占号 |
| `taskStatus` | int | 是 | 状态码，见 3.1 |
| `storageCode` | string/null | 是 | 钢研/轨交生命周期事件必须为 `null`；博赛德非 `4/7` 状态允许 `null` 或非空字符串 |
| `startedAt` | string | 否 | 首运单正式下发时间，UTC RFC3339 毫秒 `YYYY-MM-DDTHH:MM:SS.sssZ`（不可变） |
| `endedAt` | string | 否 | 任务结束时间（UTC 毫秒），仅终态/结束事件允许携带 |
| `endedReason` | string | 否 | 结束/失败说明（≤1024 字符） |
| `errorCode` | scalar/null | 否 | 原始错误码（仅允许字符串/数字/布尔/`null`，禁止对象或数组） |

---

#### 2.2.2 V2 扩展步骤事件（钢研 `6880ef7` / 上海轨交 `f869c814`）

钢研与轨交的到点与动作完成均上报 `taskStatus: 6`，通过 `phase`、`stationCode`、`waybillId`、`waybillSequence` 区分；全部件/全部站完成后上报 `taskStatus: 201`。

**到点事件（`6 / ARRIVED`）：**

```json
{
  "eventId": "scheduler-3f2a9c8e-3",
  "taskCode": "3f2a9c8e1b4d4a7fa1234567890abcde",
  "sequence": 3,
  "taskStatus": 6,
  "storageCode": "2",
  "waybillId": "wb-20261124-0001",
  "waybillSequence": 1,
  "stationCode": "DED_1",
  "phase": "ARRIVED",
  "openDoor": false
}
```

**动作完成事件（`6 / ACTION_COMPLETED`）：**

```json
{
  "eventId": "scheduler-3f2a9c8e-4",
  "taskCode": "3f2a9c8e1b4d4a7fa1234567890abcde",
  "sequence": 4,
  "taskStatus": 6,
  "storageCode": "2",
  "waybillId": "wb-20261124-0002",
  "waybillSequence": 2,
  "stationCode": "DED_1",
  "phase": "ACTION_COMPLETED",
  "openDoor": false
}
```

**整单完成事件（`201 / COMPLETED`）：**

```json
{
  "eventId": "scheduler-3f2a9c8e-7",
  "taskCode": "3f2a9c8e1b4d4a7fa1234567890abcde",
  "sequence": 7,
  "taskStatus": 201,
  "storageCode": null,
  "waybillId": "wb-20261124-0004",
  "waybillSequence": 4,
  "stationCode": "DED_1",
  "phase": "COMPLETED",
  "openDoor": false,
  "endedAt": "2026-11-24T02:05:30.000Z"
}
```

| 扩展字段 | 类型 | 说明 |
|---|---|---|
| `waybillId` | string | 实际执行运单唯一 ID（≤128 字符）；`201` 须与最后一次动作运单一致 |
| `waybillSequence` | int | 实际计划运单序号（正整数）。不同业务访问间允许因途经点跳号，但 `ACTION_COMPLETED` 必须等于对应 `ARRIVED + 1`；`201` 等于末次动作序号 |
| `stationCode` | string | 当前站点地码（≤768 字符），须与当前预期步骤匹配 |
| `phase` | string | `taskStatus=6` 时为 `"ARRIVED"` 或 `"ACTION_COMPLETED"`；`taskStatus=201` 时为 `"COMPLETED"` |
| `openDoor` | bool | 仅钢研 `6/ARRIVED` 允许为 `true`（须与步骤设备端 `openDoor` 一致）；动作完成、`201` 及轨交全流程必为 `false` |
| `storageCode` | string/null | 钢研 `6` 必为非空货架库位码、`201` 必为 `null`；上海轨交全部事件必为 `null` |

---

#### 2.2.3 博赛德到点与进度事件（`bosaide`）

博赛德入站事件仅包含 5 个核心字段及可选时间/错误字段，不携带 V2 扩展字段；状态 `4`（到起点）与 `7`（到终点）必须携带非空 `storageCode` 并与原任务起终点精确匹配。

```json
{
  "eventId": "scheduler-20260731001-3",
  "taskCode": "20260731001",
  "sequence": 3,
  "taskStatus": 4,
  "storageCode": "RAfCK01-1-1-1"
}
```

---

### 2.3 业务回执与门控放行（中台 → RDS）

Stream：`{project}:middleware:results`

三项目统一采用**严格固定 8 字段** JSON（单 `data` 字段承载），严禁增减字段、严禁带 `type` 字段、严禁把 `taskStatus` 改写为 `5/8` 或 `4/7`。

**普通收件确认 / 无需门放行 / 动作确认（`SUCCEEDED`）：**

```json
{
  "messageId": "a7f3c8e91b2d4f0a8c7e6d5b4a3f2e1d0c9b8a7f6e5d4c3b2a1f0e9d8c7b6a54",
  "sourceEventId": "scheduler-3f2a9c8e-3",
  "taskCode": "3f2a9c8e1b4d4a7fa1234567890abcde",
  "taskStatus": 6,
  "status": "SUCCEEDED",
  "requestOpenDoorId": null,
  "storageCode": "2",
  "reason": null
}
```

**需门到点确认放行（收到上游真实 `OPENED` 回调后下发）：**

```json
{
  "messageId": "b8e4d9f02c3e5a1b9d8f7e6c5b4a3f2e1d0c9b8a7f6e5d4c3b2a1f0e9d8c7b65",
  "sourceEventId": "scheduler-20260731001-3",
  "taskCode": "20260731001",
  "taskStatus": 4,
  "status": "SUCCEEDED",
  "requestOpenDoorId": "550e8400-e29b-41d4-a716-446655440000",
  "storageCode": "RAfCK01-1-1-1",
  "reason": null
}
```

**门控明确拒绝 / 业务步进校验失败（`FAILED`）：**

```json
{
  "messageId": "c9f5e0a13d4f6b2c0e9a8f7d6c5b4a3f2e1d0c9b8a7f6e5d4c3b2a1f0e9d8c76",
  "sourceEventId": "scheduler-3f2a9c8e-3",
  "taskCode": "3f2a9c8e1b4d4a7fa1234567890abcde",
  "taskStatus": 6,
  "status": "FAILED",
  "requestOpenDoorId": "550e8400-e29b-41d4-a716-446655440000",
  "storageCode": "2",
  "reason": "door controller rejected open request"
}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `messageId` | string | 64 位 SHA-256 稳定幂等 ID；同一事件重复投递时保持不变 |
| `sourceEventId` | string | 精确关联入站事件的 `eventId`（用于区分钢研/轨交多个重复 `6`） |
| `taskCode` | string | 原样任务编号 |
| `taskStatus` | int | 严格保留入站事件的原 `taskStatus`（如 `4/6/7/201`），绝不改写 |
| `status` | string | 仅 `"SUCCEEDED"` 或 `"FAILED"` |
| `requestOpenDoorId` | string/null | 关联开门动作的 UUID；无门控动作时必为 `null` |
| `storageCode` | string/null | 到点/门控相关库位码；轨交及生命周期事件为 `null` |
| `reason` | string/null | `status="SUCCEEDED"` 时必为 `null`；`status="FAILED"` 时必为非空原因字符串（仅允许在 `4/6/7/201` 业务闸门触发 `FAILED`） |

---

## 3. 枚举定义

### 3.1 任务状态 `taskStatus`

| 值 | 含义 | 事实来源 | 钢研 `6880ef7` | 上海轨交 `f869c814` | 博赛德 `feature_vis` |
|---:|---|---|---|---|---|
| `1` | 已生成（任务已落库） | 中台 | 初始态（RDS 不上报） | 初始态（RDS 不上报） | 初始态（RDS 不上报） |
| `2` | 已入队 / 已下发 | RDS | 上报 + **需回执** | 上报 + **需回执** | 上报 + **需回执** |
| `3` | 已分配车辆 | RDS | 上报 + **需回执** | 上报 + **需回执** | 上报 + **需回执** |
| `4` | 已到起点 | RDS | 不使用（历史 V1 保留） | 不使用 | 上报 + **需回执**（需门则等 `OPENED`） |
| `5` | 起点门已打开 | 中台 | 不使用 | 不使用 | 中台核验 `OPENED` 后写 Record（不占 RDS 序号） |
| `6` | 执行步骤 / 取货上车 | RDS | 到点 `ARRIVED` & 动作 `ACTION_COMPLETED` 均报 `6` + **需回执**；不回平台 | 到站 `ARRIVED` & 巡检 `ACTION_COMPLETED` 均报 `6` + **需回执**；不回前端 | 气罐已上车，上报后立即继续 + **需回执**；异步回调物流 `6` 自动关起点门 |
| `7` | 已到终点，准备放下 | RDS | 不使用 | 不使用 | 上报 + **需回执**（需门则等 `OPENED`） |
| `8` | 终点门已打开 | 中台 | 不使用 | 不使用 | 中台核验 `OPENED` 后写 Record（不占 RDS 序号） |
| `9` | 已放下 | RDS | 不使用 | 不使用 | 上报 + **需回执** |
| `10` | 车离开 | RDS | 不使用 | 不使用 | 上报 + **需回执** |
| `100` | 人工挂起 | RDS | 仅通知（不待回执，非终态） | 仅通知（不待回执，非终态） | 不适用 |
| `201` | 整单正常完成 | RDS | 全部件完成后报 `201/COMPLETED` + **需回执** → 回调平台 `COMPLETED` | 全部站完成后报 `201/COMPLETED` + **需回执** → 回调前端 `201` | 正常结束 + **需回执** → 回调物流 `201` |
| `301` | 超时结束（ACK/门超时） | RDS | 上报 + **需回执** → 进入对账阻断，不盲回空仓失败 | 不适用 | 上报 + **需回执** → 落库保留，不回传物流 |
| `501` | 异常失败 | RDS | 上报 + **需回执** → 回调平台 `FAILED`（部分执行进对账） | 上报 + **需回执** → 仅落库不回前端 | 上报 + **需回执** → 落库保留 |
| `503` | 运单下发失败 | RDS | 上报 + **需回执** → 回调平台 `FAILED`（部分执行进对账） | 上报 + **需回执** → 仅落库不回前端 | 上报 + **需回执** → 落库保留 |
| `504` | 任务分配失败（未动作） | RDS | 上报 + **需回执** → 无动作时回调平台 `FAILED` | 不适用 | 上报 + **需回执** → 落库保留 |
| `601` | 手动取消 | RDS | 仅通知（不待回执） → 回调平台 `FAILED` | 仅通知（不待回执） → 回调前端 `601` | 上报 + **需回执** → 回调物流 `601` |

### 3.2 OutBox 交接状态 `logisticsTaskOutBox.status`

| 值 | 含义 | 说明 |
|---:|---|---|
| `0` | `OUTBOX_PENDING` | 中台同事务刚写入，等待 RDS 领取 |
| `1` | `OUTBOX_PROCESSED` | RDS 数据库处理完成，待投递内部调度队列 |
| `2` | `OUTBOX_PUBLISHED` | RDS 投递成功（不代表车辆开始、完成或上游确认） |
| `3` | `OUTBOX_FAILED` | RDS 交接失败，由 RDS 负责恢复 |

### 3.3 V2 执行阶段 `phase` 与回执结果 `status`

| 字段 | 枚举值 | 说明 |
|---|---|---|
| `phase` | `ARRIVED` | 车辆到达当前步骤的设备/巡检站点 |
| `phase` | `ACTION_COMPLETED` | 当前步骤的装卸或巡检动作完成 |
| `phase` | `COMPLETED` | 整条任务所有步骤均已完成（仅配合 `taskStatus=201`） |
| `status`（回执） | `SUCCEEDED` | 中台已持久落库并放行（需门场景表示真实门已 `OPENED`） |
| `status`（回执） | `FAILED` | 门控明确拒绝或步骤/站点校验失败，附带 `reason` |

---

## 4. 交互时序（数据流）

### 4.1 钢研双件装卸正常流程（`6880ef7`）

```text
1. 任务交接（每段独立 taskId，同组以 groupId 关联）
   中台 → MySQL: 同事务 INSERT Record(task_status=1, V2 steps[1..2])
                       + OutBox(status=0) + logisticsTaskStepState(1..2, PENDING)
   RDS  ← MySQL: 轮询领取 OutBox (0→1→2)，按 groupId 关联原车（卸车复用装车车辆）

2. 入队与分配
   RDS  → events : {seq:1, taskStatus:2}                    → 中台落库 + XACK
   中台 → results: {sourceEventId:e1, taskStatus:2, status:"SUCCEEDED"}
   RDS  → events : {seq:2, taskStatus:3, startedAt:...}     → 中台落库 + XACK
   中台 → results: {sourceEventId:e2, taskStatus:3, status:"SUCCEEDED"}

3. 逐件执行（第 1 件、第 2 件依次推进；允许不同业务访问间 waybillSequence 跳号）
   RDS  → events : {seq:3, taskStatus:6, phase:"ARRIVED", stationCode:"DED_1", storageCode:"2", openDoor:false, waybillSeq:1}
   中台 : 校验当前件站点/库位/运单，更新 StepState[1]=ARRIVED → COMMIT → XACK
     [若 openDoor=false] 中台 → results: {sourceEventId:e3, taskStatus:6, status:"SUCCEEDED", storageCode:"2"}
     [若 openDoor=true ] 中台写 Door(PENDING)→发门控 OPEN→等匹配 OPENED→更新 StepState.door_state=OPENED
                         再发 results: {sourceEventId:e3, taskStatus:6, status:"SUCCEEDED", requestOpenDoorId:uuid, storageCode:"2"}
   RDS  : 收到回执后执行装/卸动作（车仓号通过 extra.agv_storage_code 传给设备）
   RDS  → events : {seq:4, taskStatus:6, phase:"ACTION_COMPLETED", waybillSeq:2 (=ARRIVED+1), openDoor:false}
   中台 : 更新 StepState[1]=COMPLETED → COMMIT → XACK
   中台 → results: {sourceEventId:e4, taskStatus:6, status:"SUCCEEDED", storageCode:"2"}
   ... （第 2 件重复 seq:5 ARRIVED 与 seq:6 ACTION_COMPLETED） ...

4. 整段完成与平台回调（与 RDS 回执解耦并行）
   RDS  → events : {seq:7, taskStatus:201, phase:"COMPLETED", waybillSeq:末次动作序号, storageCode:null}
   中台 : 核验全部 StepState==COMPLETED → 更新 Record=201 + 标记待回调 → COMMIT → XACK
   中台 → results: {sourceEventId:e7, taskStatus:201, status:"SUCCEEDED", storageCode:null}
   中台 → 平台   : HTTP 回调 {taskId, status:"COMPLETED", message:...} → 收到 code=0,data=true 置 CONFIRMED 后释放串行领取门槛
```

### 4.2 上海轨交多站巡检正常流程（`f869c814`）

```text
1. 任务交接
   中台 → MySQL: 同事务 INSERT Record(1, V2 inspection steps[]) + OutBox(0) + railInspectionProgress
   RDS  ← MySQL: 领取 OutBox (0→1→2)，按 steps[].order 依次导航至各 ground 站点

2. 入队与分配
   RDS  → events : seq:1 (taskStatus:2)  ↔  中台 → results: (taskStatus:2, SUCCEEDED)
   RDS  → events : seq:2 (taskStatus:3)  ↔  中台 → results: (taskStatus:3, SUCCEEDED)

3. 逐站巡检循环（无门控，storageCode 恒为 null，openDoor 恒为 false）
   RDS  → events : {taskStatus:6, phase:"ARRIVED", stationCode:"ST-01", waybillSeq:W (>last)}
   中台 : 校验站点与顺序，置 railInspectionProgress.arrived=true → COMMIT → XACK
   中台 → results: {sourceEventId:..., taskStatus:6, status:"SUCCEEDED", requestOpenDoorId:null, storageCode:null}
   RDS  : 执行 details.inspectionItems 检测动作
   RDS  → events : {taskStatus:6, phase:"ACTION_COMPLETED", stationCode:"ST-01", waybillSeq:W+1}
   中台 : completed_visits += 1, arrived=false → COMMIT → XACK
   中台 → results: {sourceEventId:..., taskStatus:6, status:"SUCCEEDED", requestOpenDoorId:null, storageCode:null}

4. 整单完结
   RDS  → events : {taskStatus:201, phase:"COMPLETED", waybillSeq:末次动作序号}
   中台 : 核验 completed_visits == len(steps) 且 arrived==false → 回 201 SUCCEEDED
   中台 → 前端   : POST {taskCode, taskDetailStatus:201} → HTTP 2xx 且 code=200 置 CONFIRMED
```

### 4.3 博赛德气罐搬运与双端门控流程（`feature_vis`）

```text
1. 任务交接
   中台 → MySQL: 同事务 INSERT Record(task_status=1, 6字段) + OutBox(status=0)
   RDS  ← MySQL: 领取 OutBox (0→1→2) → 上报 seq:1 (2)、seq:2 (3) ↔ 中台分别回 SUCCEEDED

2. 起点到点与门控放行（终点 7→8 对称）
   RDS  → events : {seq:3, taskStatus:4, storageCode:"RAfCK01-1-1-1"}
   中台 : 核对起点点位与 startStorageOpenDoor → COMMIT → XACK
     [若 startStorageOpenDoor=false] 直接发 results: {taskStatus:4, status:"SUCCEEDED", storageCode:...}，跳过状态 5
     [若 startStorageOpenDoor=true ] 不提前发 SUCCEEDED；写入 logisticsBridgeDoor(request_id)
       中台 → 物流 : 4字段 OPEN  {requestOpenDoorId, taskCode, storageCode, doorStatus:"OPEN"}
       物流 → 中台 : 4字段 OPENED {requestOpenDoorId, taskCode, storageCode, doorStatus:"OPENED"}
       中台 : 同事务更新 Record=5、Door=OPENED，入队回执
       中台 → results: {sourceEventId:e3, taskStatus:4, status:"SUCCEEDED", requestOpenDoorId:uuid, storageCode:...}

3. 取货上车（非阻塞继续）
   RDS  : 执行取货 → 上报 {seq:4, taskStatus:6, storageCode:null} 后立即继续，不等回执或关门
   中台 : 更新 Record=6 + 待反馈6 → COMMIT → XACK → 回 results (6, SUCCEEDED)
   中台 → 物流   : HTTP/2 异步反馈 {taskCode, taskDetailStatus:6} → 物流自动关起点门

4. 终点放下与完结
   RDS  → events : 7(到终点, 需门等8) → 9(已放下) → 10(车离开) → 201(正常结束)
   中台 : 逐一确认回执，并按 event_seq 有序向物流 HTTP/2 反馈 201
```

### 4.4 异常、取消与超时流程

```text
1. 门控明确拒绝（博赛德 4/7，钢研 6/ARRIVED）
   中台收到物流明确业务拒绝（非临时网络故障）→ 更新 Door=FAILED（不写 5/8）
   中台 → results: {sourceEventId:e_arr, taskStatus:4|6|7, status:"FAILED", requestOpenDoorId:uuid, reason:"..."}
   RDS  : 收到 FAILED 终止取放动作，上报终态故障事件

2. 回执或开门超时（全局 ACK 超时 120s）
   RDS  → events : {taskStatus:301, endedReason:"..."}
   中台 : 落库记录 301 → 回 results (301, SUCCEEDED)
         [钢研] 保留逐件事实并锁定串行门槛，进入人工对账（不覆盖已确认的 201）
         [博赛德] 保留 301，不回传物流，迟到 OPENED 不自动复活

3. 执行失败 / 分配失败（501 / 503 / 504）
   RDS  → events : {taskStatus:501|503|504, endedAt:..., endedReason:..., errorCode:...}
   中台 : 更新 Record 终态 → 回 results (原状态, SUCCEEDED)
         [钢研] 无动作 504 或整单 501/503 回调平台 FAILED；若已存在部分完成步骤则锁门槛对账
         [轨交/博赛德] 落库留证，不外推给上游

4. 人工取消（601）
   RDS  → events : {taskStatus:601, endedAt:..., endedReason:...}
   中台 : 更新 Record=601 → 钢研/轨交不发回执（仅通知），博赛德回 601 SUCCEEDED
         异步回调上游：钢研 FAILED / 轨交 601 / 博赛德 601
```

---

## 5. 可靠性与失败处理规则

1. **三阶段确认严格分离**：`Redis XACK`（消息落盘确认）、`results` 流业务回执（放行 RDS 下一步，120 秒超时边界）、上游 HTTP 终态回调（`CONFIRMED`）分属三个独立阶段；上游回调慢或重试**绝不**阻塞数据库事务或消耗 RDS 的 120 秒 ACK 窗口。
2. **先 MySQL 提交，后 Redis XACK**：入站事件必须先在 `SELECT ... FOR UPDATE` 事务内落盘至 `logisticsBridgeEvent`（或隔离至 `logisticsBridgeDiagnostic`）并 `COMMIT` 成功后才执行 `XACK`；崩溃遗留消息由 `StreamConsumer` 经 `XAUTOCLAIM` 接管恢复。
3. **全局幂等与乱序缓冲**：
   - 任务交接按 `task_code`（NO PAD 精确匹配）保证同号同内容幂等、异内容报冲突。
   - 入站事件按 `event_id` 与 `(logistics_task_id, event_seq)` 双重唯一去重；重复事件重发同一稳定 `messageId` 的原回执（通过 `generation` 条件更新防竞态）；乱序缺号先以 `RECEIVED` 持久等待，缺号补齐后由 `ordered_events` 按连续 `event_seq` 顺序应用。
   - 非 UTF-8、非单 `data` 字段、未知 `taskCode` 或同号异内容事件一律写入 `logisticsBridgeDiagnostic` 隔离，绝不污染业务主键，也不伪造放行回执。
4. **RDS 消费约定**：RDS 首次创建回执消费组须从 `0-0` 读取已有消息并自行持久化去重、恢复 `pending`，消费完成后仅做 Redis `XACK`，不得再向中台回业务 ACK（避免循环确认）。
5. **冷启动与对账边界**：RDS 冷启动会结束遗留任务并清理预留，不自动续跑；中台不得伪造剩余步骤已完成。钢研在出现 `301`、部分执行后故障或 `201` 后 ACK 超时时，必须保留逐件事实并阻断新任务领取等待人工对账。
6. **无自动 DDL 与协议防混发**：中台启动仅执行只读 `validate_schema()` 预检（验证 InnoDB、`DATETIME(3)`、`utf8mb4_0900_bin`、无触发器及 8 字段历史合规性）；建表与版本迁移必须停写备份后人工显式执行。
