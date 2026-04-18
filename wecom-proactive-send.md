# 企业微信主动发消息

## 连接配置（Bot WebSocket 模式）

| 项目 | 值 |
|------|-----|
| Bot ID | `aib7QD15dPRDT3NtOW775amxj0K0dPqdCno` |
| Corp ID | `ww48e7453cd27a6478` |
| Secret | `doIxyw3QzNxPD8F7iZL8vPhTrl04vSt0RtPKILWbaCT` |
| 连接方式 | 机器人 WebSocket 长连接 |

## 方式一：使用 message 工具（推荐，已配置）

```javascript
message({
  action: "send",
  channel: "wecom",
  target: "用户ID",      // 如 "23999"
  message: "消息内容"
})
```

**前提条件：** Gateway 设备配对已完成，`paired.json` 中设备拥有 `operator.write` 权限。

## 方式二：通过 Cron 定时主动发送

### 创建 Cron 任务

```bash
openclaw cron create \
  --name "每日提醒" \
  --schedule "0 9 * * *" \
  --message "您的每日提醒：今天有个会议在10点" \
  --to 23999
```

### 查询 Cron 任务

```bash
openclaw cron list
```

### Cron 表达式说明

| 表达式 | 含义 |
|--------|------|
| `0 9 * * *` | 每天 9:00 |
| `0 9 * * 1-5` | 工作日 9:00 |
| `*/30 * * * *` | 每 30 分钟 |
| `0 9,18 * * *` | 每天 9:00 和 18:00 |

## 常见问题排查

### 错误：`gateway closed (1008): pairing required`

**原因：** 当前工具调用的设备未在 `paired.json` 中获得足够权限。

**解决方法：** 手动修改 `paired.json` 提升设备权限。

1. 找到文件：
   ```
   C:\Users\<用户名>\.openclaw\devices\paired.json
   ```

2. 找到对应的 deviceId 条目，确保 `scopes` 和 `approvedScopes` 包含：
   ```json
   "scopes": [
     "operator.write",
     "operator.admin",
     "operator.read",
     "operator.approvals",
     "operator.pairing",
     "operator.talk.secrets"
   ]
   ```

3. 同时清空 `pending.json`：
   ```
   C:\Users\<用户名>\.openclaw\devices\pending.json
   写入：{}
   ```

4. 重启 Gateway：
   ```bash
   openclaw gateway restart
   ```

### 状态一直是 `SETUP - no token`

Bot WebSocket 模式下 `no token` 是正常现象（Bot 模式不需要 token），只要能收到消息就说明连接正常。

## 目标用户 ID 查询

发送消息前需确认目标用户的 WeCom ID，可通过以下方式获取：

- 通讯录查询（需配置 contact 权限）
- 查看消息中的 `sender_id`
- 在企业微信后台「我的企业」→「用户管理」查看
