---
name: server-chan-push
description: 通过Server酱推送消息到个人微信，支持每日信息速推、到期预警等场景
triggers:
  - 推送到微信
  - 微信推送
  - server酱
  - serverchan
  - 发送到微信
agent_created: true
---

# Server酱微信推送技能

## 功能说明
通过Server酱（sct.ftqq.com）将消息推送到用户的个人微信，支持markdown格式。

## 配置信息
- SendKey: SCT355719TDs5CjVM2LeHWPSJ9DsxErhd2
- API地址: https://sctapi.ftqq.com/SCT355719TDs5CjVM2LeHWPSJ9DsxErhd2.send

## 使用方式

### ⚠️ 重要：必须使用Python发送，不能用curl

curl在Windows Git Bash下发送中文会报编码错误（database error: Incorrect string value），**必须使用Python urllib方式发送中文内容**。

### 正确的发送方式（Python）

```bash
"python" -c "
import urllib.request
import urllib.parse

title = '消息标题'
desp = '''消息正文（支持Markdown格式）'''

data = urllib.parse.urlencode({'title': title, 'desp': desp}).encode('utf-8')
req = urllib.request.Request('https://sctapi.ftqq.com/SCT355719TDs5CjVM2LeHWPSJ9DsxErhd2.send', data=data)
with urllib.request.urlopen(req) as resp:
    print(resp.read().decode('utf-8'))
"
```

### 错误的方式（不要用）
```bash
# ❌ curl在Windows Git Bash下中文编码会报错
curl -s -X POST "https://sctapi.ftqq.com/SCT355719TDs5CjVM2LeHWPSJ9DsxErhd2.send" \
  --data-urlencode "title=中文标题" \
  --data-urlencode "desp=中文正文"
```

### 参数说明
- `title`: 消息标题（必填，最长256字符）
- `desp`: 消息正文（选填，支持Markdown，留空则只推标题）
- `channel`: 推送渠道（选填，默认为微信，9=企业微信应用，详见Server酱文档）

### 返回值
成功返回JSON：`{"code":0,"message":"","data":{"pushid":"xxx","error":"SUCCESS","errno":0}}`
失败返回：`{"code":非0,"message":"错误信息"}`

## 使用场景
1. 每日9点对公存款信息速推 → 微信
2. 到期存款预警 → 微信
3. 重要政策变动即时通知 → 微信
4. 同业动态紧急推送 → 微信

## 注意事项
- 免费版每天限5条消息（对每日推送1条足够）
- 标题会显示在微信通知栏，尽量精炼
- 正文支持Markdown，可用标题、列表、粗体等格式
- 如果推送失败，降级为QQ邮箱发送
- **必须使用Python方式发送**，curl中文编码有兼容性问题
