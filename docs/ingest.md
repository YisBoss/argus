# 外部事件接入（`POST /api/ingest`）

本文档说明如何把**外部脚本/服务**的事件推到 Argus，由它转发成企业微信告警。
典型场景：NAS 上的 `am-watch.sh` 发现某进程挂了、某磁盘 SMART 异常、某容器退出 ——
脚本不必自己实现企微加解密和 API 调用，只需 `curl` 一下 `/api/ingest`，告警由本服务统一发。

字段名与行为以 `docs/CONTRACT.md` §5.1 为准，本文与其保持一致。

## 一、先在面板里配 API Key

`POST /api/ingest` 用一个共享密钥鉴权，不经过面板登录 Cookie。

1. 面板 → **设置** → 找到 `ingest.api_key`
2. 填一个强随机串，例如：
   ```bash
   openssl rand -hex 24
   # 输出形如：a1b2c3d4e5f6...（48 位十六进制）
   ```
3. 保存

> **留空 = 整体禁用**。`ingest.api_key` 为空时，`POST /api/ingest` 一律返回
> `403 {"error":"ingest disabled"}`，不接受任何外部事件。
> 这是为了防止误开通：你不需要外部接入时，攻击面为零。

## 二、接口契约

```
POST /api/ingest
Content-Type: application/json
X-Ingest-Key: <你的 ingest.api_key>

{
  "source": "am-watch",
  "kind": "fail",
  "message": "容器 my-service 已退出（exit 137）",
  "dedup_key": "am-watch:my-service"
}
```

### 请求头

| 头 | 必填 | 说明 |
|---|---|---|
| `X-Ingest-Key` | 是 | 等于面板里的 `ingest.api_key`；缺失或不匹配返回 `401 {"error":"unauthorized"}` |
| `Content-Type` | 是 | `application/json` |

> 兼容说明：为兼容早期文档，后端也接受 `X-Api-Key` 头，但**请统一用 `X-Ingest-Key`**。

### 请求体（JSON）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `source` | string | 是 | 事件来源标识，例如 `am-watch`、`smartd`、`docker-events`。会写入 `events.source`，也用于告警页显示 |
| `kind` | string | 是 | `fail` / `recovery` / `info`。`fail` 触发企微推送；`recovery` 推送恢复通知；`info` 只入库不推送 |
| `message` | string | 是 | 告警正文，会原样推到企业微信。建议包含：**发生了什么 + 哪台机器 + 什么对象 + 时间** |
| `dedup_key` | string | 否 | 去重键。同一 `dedup_key` 在 `notify.silence_minutes`（默认 30 分钟）内**不重复推送**。**不填则完全不去重**（见第五节） |

> 兼容说明：为兼容早期文档，后端也接受 `severity` 字段代替 `kind`，但**请统一用 `kind`**。

### 响应

所有成功响应都是 HTTP `200`，字段固定为四个：

| 状态码 | 响应体 | 说明 |
|---|---|---|
| `200` | `{"ok":true,"alert_id":123,"delivered":true,"deduped":false}` | 已入库 + 企微已推送 |
| `200` | `{"ok":true,"alert_id":123,"delivered":false,"deduped":true}` | 已入库，但命中去重窗口，未推送 |
| `200` | `{"ok":true,"alert_id":123,"delivered":false,"deduped":false}` | 已入库，但全局静音中或推送失败，未推送 |
| `200` | `{"ok":true,"alert_id":null,"delivered":false,"deduped":false}` | `kind=info`，只入库不写 alerts（`alert_id` 为 `null`） |

`alert_id` 是写入 `alerts` 表的自增 id（`info` 时为 `null`）；`deduped` 表示是否命中 `dedup_key` 去重。

错误响应：

| 状态码 | 响应体 | 说明 |
|---|---|---|
| `403` | `{"error":"ingest disabled"}` | `ingest.api_key` 为空，端点禁用 |
| `401` | `{"error":"unauthorized"}` | `X-Ingest-Key` 缺失或不匹配 |
| `400` | `{"detail":"kind 只能是 fail / recovery / info"}` | `kind`/`severity` 非法或缺失 |
| `422` | `{"detail":[...]}` | 请求体缺 `source`/`message`，或不是合法 JSON（FastAPI 校验默认格式） |

## 三、curl 示例

### 告警（fail）

```bash
curl -X POST https://hub.example.com/api/ingest \
  -H "Content-Type: application/json" \
  -H "X-Ingest-Key: a1b2c3d4e5f6..." \
  -d '{
    "source": "am-watch",
    "kind": "fail",
    "message": "容器 my-service 已退出（exit 137），宿主机 nas-01",
    "dedup_key": "am-watch:my-service"
  }'
```

成功响应：

```json
{"ok":true,"alert_id":42,"delivered":true,"deduped":false}
```

### 恢复（recovery）

```bash
curl -X POST https://hub.example.com/api/ingest \
  -H "Content-Type: application/json" \
  -H "X-Ingest-Key: a1b2c3d4e5f6..." \
  -d '{
    "source": "am-watch",
    "kind": "recovery",
    "message": "容器 my-service 已恢复运行，宿主机 nas-01"
  }'
```

### 仅入库不推送（info）

```bash
curl -X POST https://hub.example.com/api/ingest \
  -H "Content-Type: application/json" \
  -H "X-Ingest-Key: a1b2c3d4e5f6..." \
  -d '{
    "source": "cron",
    "kind": "info",
    "message": "每日备份完成，大小 12.3 GB"
  }'
```

## 四、在 shell 脚本里调用

把 API Key 存到环境变量，别硬编码进脚本：

```bash
# /etc/argus.env（权限 600，不进 git）
export WOH_INGEST_KEY="a1b2c3d4e5f6..."
export WOH_URL="https://hub.example.com"
```

```bash
#!/bin/sh
# am-watch.sh 片段：发现容器挂了就告警
. /etc/argus.env

NAME="my-service"
STATE=$(docker inspect -f '{{.State.Status}}' "$NAME" 2>/dev/null)

if [ "$STATE" != "running" ]; then
  curl -sX POST "$WOH_URL/api/ingest" \
    -H "Content-Type: application/json" \
    -H "X-Ingest-Key: $WOH_INGEST_KEY" \
    -d "{
      \"source\": \"am-watch\",
      \"kind\": \"fail\",
      \"message\": \"容器 $NAME 状态异常（${STATE:-不存在}），宿主机 $(hostname)\",
      \"dedup_key\": \"am-watch:${NAME}\"
    }"
fi
```

> 把上面的 `my-service`、`hub.example.com` 换成你自己的容器名和面板地址。
> 本仓库的代码和文档里不写死任何具体业务名。
> `dedup_key` 建议按「来源:对象」拼接，如 `am-watch:my-service`，这样同一对象反复失败只会推一条。

## 五、静音与去重

`POST /api/ingest` 与内部探针告警共享同一套全局静音状态，但去重口径只认 `dedup_key`：

- **全局静音中**：面板或企微菜单点了「静音 N 小时」→ 所有 `fail` / `recovery` 事件**只入库（`delivered=false`），不推送**，直到静音到期或被手动解除。
  > 注意：外部接入的 `recovery` **同样受全局静音约束**，与内部探针「恢复必发（跳过静音）」的行为不同。依据见 `CONTRACT.md` §5.1 行为第 3 条。
- **去重（只认 `dedup_key`）**：同一 `dedup_key` 在 `notify.silence_minutes`（默认 30 分钟）内已有记录，则本次**只入库不推送**，响应带 `"deduped":true`。
  - 去重**不看 `source`**，也不看 `message`，只看 `dedup_key`。
  - **请求体不带 `dedup_key` 就完全不去重** —— 每次都推。若脚本每 10 分钟跑一次又没带 `dedup_key`，企微就会每 10 分钟收到一条。
  - `info` 事件不参与去重（它本来就不推送）。

> 想让外部脚本「无脑上报」而不刷屏，务必按对象带上稳定的 `dedup_key`。

## 六、数据落库

| 表 | 写什么 |
|---|---|
| `events` | 一律写一条：`source` = 请求体 `source`，`payload` = 本次请求体（`source`/`kind`/`message`/`dedup_key`）。`GET /api/alerts` 不显示 events，但告警页会显示 `source` 字段标识外部来源 |
| `alerts` | `kind != info` 时写一条：`target_id=NULL`（外部事件不绑定探针目标）、`kind` 原样存 `fail`/`recovery`、`message` = 请求体 `message`、`dedup_key` 原样存、`delivered` 视推送结果 |

> 外部事件在告警历史里的标识：`target_id` 为空、`source` 字段为外部来源名。面板告警页据此区分「内部探针告警」和「外部事件告警」。

## 七、安全注意事项

1. **API Key 等同于「能往你的企微群发消息」的权限** —— 保管好，不进 git、不进日志。`.env` 文件权限设 `600`。
2. **用 HTTPS** —— `X-Ingest-Key` 是明文头，走 HTTP 会被中间人截获。企微回调本身也要求 HTTPS。
3. **限制来源 IP**（可选）—— 如果外部脚本固定在一两台机器上，在反代层（Nginx/Caddy）对 `/api/ingest` 加 IP 白名单，多一层防护。
4. **留空即禁用** —— 不用外部接入时，面板里把 `ingest.api_key` 清空，端点整体 `403`，无攻击面。

## 八、排障

| 症状 | 排查 |
|---|---|
| `403 {"error":"ingest disabled"}` | `ingest.api_key` 为空，端点被禁用 |
| `401 {"error":"unauthorized"}` | `ingest.api_key` 已配，但 `X-Ingest-Key` 头缺失或不匹配 |
| `400 {"detail":"kind 只能是..."}` | `kind` 缺失或不是 `fail`/`recovery`/`info` |
| `422 {"detail":[...]}` | 请求体缺 `source`/`message`，或不是合法 JSON |
| `delivered=false, deduped=true` | 命中了 `dedup_key` 去重窗口，符合预期；想每次都推就别带 `dedup_key`，或换 key |
| `delivered=false, deduped=false` 但非 `info` | 全局静音中，或企微推送失败（查容器日志 `ingest 推送失败`） |
| 企微收不到 | 查面板「设置」→「测试」确认企微连通；查容器日志 `告警发送失败` |
| `events` 表有记录但 `alerts` 没有 | `kind=info` 只入 events，不入 alerts，符合预期 |
