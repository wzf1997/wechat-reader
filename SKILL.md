---
name: wechat-reader
description: >
  查询微信聊天记录、联系人和会话的技能，通过 wechat MCP server 提供智能中文交互。
  当用户提到以下场景时触发：
  "查聊天记录"、"看看我和XX的对话"、"微信消息"、"查一下微信"、
  "最近谁给我发消息"、"搜微信"、"微信联系人"、"帮我找一下微信里"、
  "wechat"、"最近的会话"、"和XX聊了什么"、"XX发给我的消息"。
---

# 微信聊天记录查询

通过 `wechat` MCP server 查询本地解密后的微信数据库，支持会话列表、聊天记录、消息搜索、联系人查询。

## 工具选择

| 用户意图 | 使用工具 |
|---------|---------|
| 最近聊了谁 / 最新消息 / 未读消息 | `get_recent_sessions` |
| 和某人的聊天内容 / 看XX的消息 | `get_chat_history` |
| 找某条消息 / 搜索关键词 | `search_messages` |
| 查找某个联系人 / TA的微信号 | `get_contacts` |
| 数据不是最新的 / 手动刷新 | `sync` |

## 工具参数速查

```
get_recent_sessions(limit=20)
get_chat_history(chat_name, limit=50, start_date="", end_date="")
  - 日期格式: "YYYY-MM-DD" 或 "YYYY-MM-DD HH:MM"
search_messages(keyword, limit=20)
get_contacts(query="", limit=50)
sync()
```

## 使用原则

- **优先模糊匹配**：`get_chat_history` 和 `get_contacts` 都支持模糊匹配，直接传用户说的名字即可，无需先查 ID
- **找不到联系人时**：先调用 `get_contacts(query=名字)` 确认联系人存在，再用精确名字查记录
- **日期筛选**：用户说"上周"、"昨天"、"3月"等时，换算成具体日期传入 `start_date`/`end_date`
- **数据自动同步**：每次查询会自动同步（60 秒冷却），通常不需要手动调 `sync`
- **全程中文回复**：用友好自然的中文整理并呈现结果

## 常见场景示例

**"最近谁给我发消息了"**
→ `get_recent_sessions(limit=20)`，输出：时间、发送人、最新一条消息摘要

**"查一下我和张三的聊天记录"**
→ `get_chat_history(chat_name="张三")`

**"帮我找一下上周五微信里关于报销的消息"**
→ `search_messages(keyword="报销")`，结合日期上下文在结果里筛选

**"查李四最近一个月发给我的消息"**
→ `get_chat_history(chat_name="李四", start_date="2026-02-18", end_date="2026-03-18", limit=100)`

**"找一下我有没有叫小王的联系人"**
→ `get_contacts(query="小王")`

## 输出格式建议

- 展示消息时注明时间（`MM-DD HH:MM`）
- 群聊消息注明发言人
- 消息较多时做简要摘要，重要内容完整引用
- 找不到联系人时提示用户确认备注名/昵称
