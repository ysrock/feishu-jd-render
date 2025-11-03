# Feishu JD Converter (Render)

飞书群里有人发 JD 链接 -> 机器人回复你的返现短链。Render 一键部署（Docker）。

## 部署步骤（Render）
1. 把本项目推到 GitHub（包含 Dockerfile）。
2. 打开 Render → New + → **Web Service** → 连接你的 GitHub，选择此仓库。
3. Render 会自动识别 Dockerfile。保持默认（Build Command/Start Command 为空）。
4. 在 **Environment** 里添加变量：
   - FEISHU_APP_ID
   - FEISHU_APP_SECRET
   - JD_APP_KEY
   - JD_APP_SECRET
   - JD_SITE_ID
   - JD_POSITION_ID
5. 部署完成后，在服务页面复制 `onrender.com` 域名。
6. 飞书自建应用 → 事件订阅：
   - 请求网址：`https://你的服务.onrender.com/event`
   - 订阅 `im.message.receive_v1`
   - 安装机器人到目标群
7. 群里发一个京东链接，机器人应该会回复返现短链。

## 健康检查
访问 `GET /healthz`，返回 `ok` 即服务正常。可在 Render 「Health Checks」里配置此路径。

## 常见问题
- 403/权限：确保勾选“读取群聊消息”“以机器人身份发送消息”，并把机器人装进群。
- URL 验证失败：先确认 `https://…onrender.com/healthz` 可访问。
- 转链失败：检查 `siteId/positionId` 是否属于同一站点；AppKey/Secret、签名规则正确性等。

## 本地运行
```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # 填好变量
python main.py
# 浏览器打开 http://127.0.0.1:8080/healthz
```
