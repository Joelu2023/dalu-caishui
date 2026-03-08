# 陆沛德 Lu Peide · 数字化 AI 财税专家

高端个人专家品牌网站，Next.js + Tailwind CSS。

## 本地运行

```bash
npm install
npm run dev
```

浏览器打开 [http://localhost:3000](http://localhost:3000)。

## 地图图片

将 PPT 里的大湾区地图截图保存为 **map.jpg**，放入项目根目录的 **public** 文件夹（即 `public/map.jpg`），首页「35年实战版图」模块会自动显示；未放置时显示占位说明。

## 公网分享（如 cpolar）

本地运行后，用 [cpolar](https://www.cpolar.com/) 等工具将本机 3000 端口映射到公网，把生成的临时链接发给对方即可预览。

## AI 财税顾问

- 右侧悬浮「AI」按钮打开聊天窗口；未配置 API 时，接口会返回友好提示，建议用户直接预约咨询。
- 接入 OpenAI：在项目根目录新建 **.env.local**，添加：
  ```env
  OPENAI_API_KEY=你的OpenAI密钥
  ```
- 接口：`/api/ai-chat`，使用 `gpt-4o-mini`，系统提示词已包含「地产财税顾问 + 推荐陆沛德」设定；回答后会展示「预约咨询」转化钩子。

## 咨询表单

- 提交到 `/api/consulting`，当前仅做控制台打印，便于调试。
- 后续可在此接口内接入：写数据库、发邮件、对接 CRM 等。

## 生日彩蛋

- 首页左下角礼物盒按钮，点击后全屏金色粒子 + 祝福浮窗。

## 技术栈

- Next.js 14（App Router）
- Tailwind CSS
- TypeScript
