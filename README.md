# DeepSeek Chat — 多角色 AI 聊天

免费、零依赖、单文件的 DeepSeek AI 聊天前端，专为手机/iPad 设计。

## 功能

- 🎭 **多角色**：每个角色独立 system prompt
- 💬 **多对话**：每个角色下可创建多个对话
- 📱 **移动端适配**：手机/iPad 专属，支持添加到主屏幕
- 🎨 **极简风格**：无多余装饰，干净清爽
- 💾 **本地存储**：所有数据存在浏览器 localStorage
- 🚀 **流式输出**：支持 DeepSeek API 流式响应
- 🔐 **密码保护**：访问需输入密码

## 部署到 Cloudflare Pages

1. Fork 或上传此仓库到你的 GitHub
2. 打开 [Cloudflare Dashboard](https://dash.cloudflare.com) → Workers 和 Pages → 创建 → Pages → 连接到 Git
3. 选择你的仓库
4. 构建设置：
   - **构建命令**：留空
   - **输出目录**：留空
   - **框架预设**：无(None)
5. 点击 **保存并部署**

无需任何环境变量，用户在前端自行配置 API Key。

## 使用

1. 打开部署后的网址
2. 首次使用设置访问密码和 DeepSeek API Key
3. 创建角色 → 填写 system prompt
4. 开始对话

## 模型

- `deepseek-v4-flash` — 快速
- `deepseek-v4-pro` — 强大

Base URL: `https://api.deepseek.com/v1`
