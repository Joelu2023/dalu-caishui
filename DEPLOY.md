# 大陆财税工作室 · 长期分享部署指南（Vercel）

按下面步骤做完，你会得到一个**固定网址**（如 `https://xxx.vercel.app`），发给你大哥后，他在广州随时打开，无需你电脑开机。

---

## 第一步：注册 GitHub 并安装 Git（如尚未安装）

1. **GitHub 账号**  
   - 打开 https://github.com ，没有账号就点 “Sign up” 注册。

2. **安装 Git**  
   - 打开 https://git-scm.com/download/win 下载 Windows 版，安装时一路默认即可。  
   - 安装完成后，在 Cursor 里**新开一个终端**，输入 `git --version` 能出现版本号即表示安装成功。

---

## 第二步：在 GitHub 上新建仓库

1. 登录 GitHub，右上角 **“+”** → **“New repository”**。  
2. **Repository name** 填：`dalu-caishui`（或任意英文名，如 `lu-peide-site`）。  
3. 选择 **Public**，**不要**勾选 “Add a README file”。  
4. 点 **“Create repository”**。  
5. 创建完成后，页面上会有一个仓库地址，形如：  
   `https://github.com/你的用户名/dalu-caishui.git`  
   先复制这个地址，后面会用到。

---

## 第三步：在本地把项目推送到 GitHub

**重要**：所有 git 命令都要在**网站项目文件夹**里执行（即包含 `package.json`、`src` 的那个文件夹），这样推上去的才是网站本身，Vercel 才能正确识别。

根据你现在的目录，项目在 **`dalu caishui`** 里。在 Cursor 里打开**终端**，**先进入该文件夹**，再执行下面的命令（把 `你的用户名` 换成你的 GitHub 用户名，例如 `Joelu2023`）：

```powershell
cd "D:\3.2026\dalu caishui"
git init
git add .
git commit -m "大陆财税工作室网站"
git branch -M main
git remote add origin https://github.com/你的用户名/dalu-caishui.git
git push -u origin main
```

- 若你的 3.2026 在别的盘或路径（例如 `D:\FILES\3.2026`），把第一行改成：  
  `cd "D:\FILES\3.2026\dalu caishui"`（按你电脑实际路径来）。
- 第一次 `git push` 时，可能会弹出浏览器让你用 GitHub 登录并授权，按提示完成即可。  
- 若提示输入用户名/密码：用户名为你的 GitHub 用户名，密码改为在 GitHub 里生成的 **Personal Access Token**（GitHub → Settings → Developer settings → Personal access tokens → Generate new token，勾选 repo 权限，生成后复制粘贴到终端）。

推送成功后，在 GitHub 网页上刷新仓库，应能看到 **src**、**public**、**package.json** 等，而不是 1月、2月等其他文件夹。

---

## 第四步：用 Vercel 部署

1. 打开 https://vercel.com ，点 **“Sign Up”**，选择 **“Continue with GitHub”**，用你的 GitHub 账号登录并授权。  
2. 登录后若提示 “Add your Git provider”，选 **GitHub** 并完成授权。  
3. 在 Vercel 首页点 **“Add New…”** → **“Project”**。  
4. 在 “Import Git Repository” 里找到你刚推送的仓库（如 `dalu-caishui`），点 **“Import”**。  
5. **Configure Project** 页面一般不用改：  
   - Framework Preset 已是 **Next.js**；  
   - Root Directory 保持默认；  
   - Build and Output Settings 保持默认即可。  
6. 直接点 **“Deploy”**。  
7. 等待一两分钟，出现 **“Congratulations”** 和 **“Visit”** 按钮时，说明部署完成。

---

## 第五步：拿到网址并分享给大哥

1. 点击 **“Visit”**，或打开 **“Domains”**，你会看到一个地址，形如：  
   `https://dalu-caishui-xxx.vercel.app`  
   或  
   `https://dalu-caishui-你的用户名.vercel.app`

2. 把这个链接**复制下来**，发微信给你大哥。  
3. 他在广州用手机或电脑浏览器打开即可，**无需你电脑开机**，以后也可以随时访问、收藏。

---

## 以后更新网站怎么同步？

1. 在 Cursor 里打开 **dalu caishui** 项目并改好代码后，在终端执行（注意当前目录要在 `dalu caishui` 里）：  
   ```powershell
   cd "D:\3.2026\dalu caishui"
   git add .
   git commit -m "更新文案"
   git push
   ```  
   若项目路径不同，把第一行的路径改成你本机的实际路径。
2. Vercel 会自动检测到 GitHub 有新提交，并自动重新部署，几分钟后大哥刷新同一个网址就能看到最新版。

---

## 常见问题

- **部署报错**：若 Build 失败，在 Vercel 项目里点进那次部署 → “Building” 或 “Logs”，看报错信息。常见原因是某段代码在构建环境报错，把报错贴给开发者即可排查。  
- **AI 顾问在线上不回答**：线上环境没有配置 `OPENAI_API_KEY`。若需要线上也用 AI，在 Vercel 项目 **Settings → Environment Variables** 里添加变量名 `OPENAI_API_KEY`，值为你的 API Key，保存后重新部署一次。  
- **地图不显示**：确认 `public/map.jpg` 已提交到 GitHub（在仓库里能看到该文件），重新部署后即可。

按以上步骤做完，就是**长期分享**方案；你大哥只要保存这个 Vercel 网址，就可以随时访问。
