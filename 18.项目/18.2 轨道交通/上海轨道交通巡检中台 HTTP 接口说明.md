## 部署与联调约定

中台部署在工控机，前端服务部署在同一局域网的一体机，由一体机上的后端进程直接调用中台 HTTP 接口：

- **中台服务地址**：`http://<工控机IP>:9987`（中台监听 `0.0.0.0:9987` 或工控机业务网段固定 IP）
- **中台接单接口**：`POST http://<工控机IP>:9987/tasks`（路径由双方约定后写入中台配置 `RAIL_TASK_PATH`）

> **联调注意**：
> 1. 接口仅用于服务端对服务端 HTTP 调用，由一体机后端调用。中台未开启 CORS，不支持 OPTIONS 预检；浏览器应通过前端后端服务转发。
> 2. 工控机防火墙需放通 TCP `9987`；接口无鉴权，建议仅允许一体机 IP 访问该端口。
> 3. 若一体机后端环境配置了系统 HTTP 代理，访问工控机局域网 IP 时需通过 `NO_PROXY` 等方式绕过代理。

---

## 一、下发巡检任务（前端 → 中台）

- **地址**：`POST http://<工控机IP>:9987/tasks`（路径以约定为准）
- **请求头**：`Content-Type: application/json`（UTF-8，JSON 不允许重复键）

### 请求示例

```json
{
  "taskCode": "T20240601-001",
  "type": "inspection",
  "priority": 1,
  "timestamp": "2024-06-01 09:55:00",
  "stations": [
    {
      "stationCode": "LM1",
      "name": "巡检1",
      "order": 1,
      "inspection_items": []
    },
    {
      "stationCode": "LM2",
      "name": "巡检2",
      "order": 2,
      "inspection_items": []
    }
  ]
}
```

### 字段说明

| 字段 | 类型 | 必填 | 校验规则 |
|---|---|---|---|
| `taskCode` | string | 是 | 非空字符串（不可全空格），全局唯一 |
| `type` | string | 是 | 固定填 `"inspection"` |
| `priority` | int | 是 | `1–10` 整数（不能为字符串或布尔值） |
| `timestamp` | string | 是 | 北京时间，格式固定 `yyyy-MM-dd HH:mm:ss`，不含时区 |
| `stations` | array | 是 | 非空数组；同一 `stationCode` 可出现多次 |
| `stations[].stationCode` | string | 是 | 非空字符串（不可全空格） |
| `stations[].name` | string \| null | 否 | 站点别名，不传等价于 `null` |
| `stations[].order` | int | 是 | `>= 1` 的整数，单任务内不可重复，按升序执行 |
| `stations[].inspection_items` | array | 是 | 检测项目列表，允许空数组 `[]`，原样透传执行 |

### 响应格式与状态码

HTTP 状态码与响应 JSON 中的 `code` 一致：

```json
{
  "code": 200,
  "message": "接收成功"
}
```

| 状态码 | 含义与处理建议 |
|---|---|
| `200` | 接收成功；**同 `taskCode` + 同内容**重复提交幂等返回 `200`，不会重复执行 |
| `400` | 参数或 JSON 格式错误 |
| `404` | 请求路径错误 |
| `405` | 请求方法非 `POST` |
| `408` | 请求体接收超时（10s）或连接中断，可用原报文重试 |
| `409` | `taskCode` 已存在但本次内容不同（注意：附加扩展字段也会参与一致性比对） |
| `415` | `Content-Type` 不是 `application/json` |
| `500` | 服务内部异常 |
| `503` | 服务暂不可用或处理超时，可用相同 `taskCode` 和原内容重试 |
| `505` | HTTP 协议版本不支持（支持 HTTP/1.0、1.1、2） |

---

任务执行状态与结果由前端直接向调度系统查询，中台当前不回调任务结果。
