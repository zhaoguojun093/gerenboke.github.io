# 部署指南

## 快速开始

选择以下任一平台进行部署，推荐使用 **GitHub Pages** 或 **Vercel**。

---

## 方案一：GitHub Pages（最推荐）

### 步骤 1：创建 GitHub 账号

1. 访问 [https://github.com](https://github.com)
2. 点击 "Sign up" 注册账号
3. 完成邮箱验证

### 步骤 2：创建新仓库

1. 登录 GitHub
2. 点击右上角 "+" 号，选择 "New repository"
3. 填写仓库信息：
   - Repository name: `personal-blog`（或其他你喜欢的名字）
   - Description: `赵国君的个人博客`
   - 选择 Public（公开）
4. 点击 "Create repository"

### 步骤 3：上传项目文件

#### 方法 A：使用 Git 命令行（推荐）

1. 安装 Git：[https://git-scm.com/downloads](https://git-scm.com/downloads)
2. 打开命令行工具（CMD、PowerShell 或 Git Bash）
3. 进入项目目录：
   ```bash
   cd "c:\Users\zgj99\Desktop\2504000131--赵国君\个人博客项目"
   ```
4. 初始化 Git 仓库：
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```
5. 连接到 GitHub 仓库：
   ```bash
   git branch -M main
   git remote add origin https://github.com/你的GitHub用户名/personal-blog.git
   git push -u origin main
   ```

#### 方法 B：直接上传文件

1. 在新创建的仓库页面，点击 "uploading an existing file"
2. 将 `2504000131赵国君` 文件夹中的所有文件拖拽到上传区域
3. 在底部填写提交信息："Initial commit"
4. 点击 "Commit changes"

### 步骤 4：启用 GitHub Pages

1. 进入仓库页面
2. 点击 "Settings" 标签
3. 在左侧菜单中找到 "Pages"
4. 在 "Build and deployment" 部分：
   - Source: 选择 "Deploy from a branch"
   - Branch: 选择 "main" 分支，文件夹选择 "/root"
5. 点击 "Save"

### 步骤 5：访问你的网站

1. 等待 1-2 分钟
2. 刷新 Pages 页面
3. 你会看到网站地址，例如：`https://你的用户名.github.io/personal-blog/`
4. 点击链接访问你的博客

### 步骤 6：访问主页

GitHub Pages 默认会访问 index.html，但你的主页是 `个人博客.html`，所以：

1. 访问完整地址：`https://你的用户名.github.io/personal-blog/2504000131赵国君/个人博客.html`
2. 或者创建一个 index.html 文件重定向到主页

---

## 方案二：Vercel（部署最快）

### 步骤 1：注册 Vercel 账号

1. 访问 [https://vercel.com](https://vercel.com)
2. 点击 "Sign Up"
3. 可以使用 GitHub 账号登录（推荐）

### 步骤 2：部署项目

#### 方法 A：使用 Vercel CLI

1. 安装 Node.js：[https://nodejs.org](https://nodejs.org)
2. 安装 Vercel CLI：
   ```bash
   npm install -g vercel
   ```
3. 进入项目目录：
   ```bash
   cd "c:\Users\zgj99\Desktop\2504000131--赵国君\个人博客项目\2504000131赵国君"
   ```
4. 运行部署命令：
   ```bash
   vercel
   ```
5. 按照提示操作：
   - Set up and deploy? → Y
   - Link to existing project? → N
   - Project name: 输入项目名称
   - In which directory is your code located? → ./
6. 等待部署完成，会获得一个 URL

#### 方法 B：使用 Vercel 网页

1. 登录 Vercel
2. 点击 "Add New" → "Project"
3. 导入 GitHub 仓库（需要先上传到 GitHub）
4. 点击 "Deploy"

### 步骤 3：访问网站

部署完成后，Vercel 会提供一个 URL，例如：`https://personal-blog.vercel.app/`

---

## 方案三：Netlify

### 步骤 1：注册 Netlify 账号

1. 访问 [https://www.netlify.com](https://www.netlify.com)
2. 点击 "Sign up"
3. 可以使用 GitHub 账号登录

### 步骤 2：拖拽部署

1. 登录 Netlify
2. 在首页找到 "Sites" 区域
3. 将 `2504000131赵国君` 文件夹拖拽到 "Drag and drop your site output folder here" 区域
4. 等待上传和部署完成

### 步骤 3：访问网站

部署完成后，Netlify 会提供一个随机生成的 URL，例如：`https://random-name.netlify.app/`

### 步骤 4：更改站点名称

1. 进入 Site settings
2. 点击 "Change site name"
3. 输入你想要的名称，例如：`zhaoguojun-blog`
4. 新的 URL：`https://zhaoguojun-blog.netlify.app/`

---

## 方案四：Gitee Pages（国内访问快）

### 步骤 1：创建 Gitee 账号

1. 访问 [https://gitee.com](https://gitee.com)
2. 点击 "注册"
3. 完成注册和登录

### 步骤 2：创建新仓库

1. 点击右上角 "+" 号，选择 "新建仓库"
2. 填写仓库信息：
   - 仓库名称：`personal-blog`
   - 仓库介绍：`赵国君的个人博客`
   - 选择 "公开"
3. 点击 "创建"

### 步骤 3：上传项目文件

#### 方法 A：使用 Git 命令行

```bash
cd "c:\Users\zgj99\Desktop\2504000131--赵国君\个人博客项目"
git init
git add .
git commit -m "Initial commit"
git remote add origin https://gitee.com/你的Gitee用户名/personal-blog.git
git push -u origin master
```

#### 方法 B：直接上传文件

1. 在仓库页面点击 "文件" → "上传文件"
2. 上传所有文件
3. 填写提交信息，点击 "提交"

### 步骤 4：启用 Gitee Pages

1. 进入仓库页面
2. 点击 "服务" → "Gitee Pages"
3. 选择分支：`master`
4. 启动目录：选择 `2504000131赵国君`
5. 点击 "启动"
6. 等待部署完成（可能需要几分钟）

### 步骤 5：访问网站

访问地址：`https://你的用户名.gitee.io/personal-blog/`

---

## 自定义域名配置（可选）

### GitHub Pages

1. 在域名服务商（如阿里云、腾讯云）添加 DNS 记录：
   ```
   类型: CNAME
   主机记录: www
   记录值: 你的用户名.github.io
   ```

2. 在项目根目录创建 `CNAME` 文件：
   ```
   www.yourdomain.com
   ```

3. 在 GitHub Pages 设置中添加自定义域名

### Vercel

1. 在 Vercel 项目设置中点击 "Domains"
2. 添加你的域名
3. 按照提示配置 DNS 记录

### Netlify

1. 在 Netlify Site settings 中点击 "Domain management"
2. 点击 "Add custom domain"
3. 配置 DNS 记录

---

## 常见问题解决

### 问题 1：图片无法显示

**原因**：图片路径错误

**解决**：
- 检查 HTML 文件中的图片路径是否正确
- 确保使用相对路径 `./img/`
- 确认图片文件已上传到 `img` 文件夹

### 问题 2：页面样式错乱

**原因**：CSS 文件路径错误或未加载

**解决**：
- 检查 CSS 文件路径
- 确认 CSS 文件已上传
- 检查浏览器控制台是否有错误

### 问题 3：评论功能不工作

**原因**：localStorage 被禁用或清除

**解决**：
- 确保浏览器支持 localStorage
- 不要使用隐私模式
- 评论数据存储在本地，清除浏览器数据会丢失

### 问题 4：GitHub Pages 部署失败

**原因**：仓库设置或文件结构问题

**解决**：
- 确保仓库是公开的（Public）
- 检查分支名称是否正确（main 或 master）
- 查看 GitHub Pages 的部署日志

### 问题 5：访问速度慢

**原因**：服务器响应慢或网络问题

**解决**：
- 使用 CDN 加速
- 优化图片大小
- 使用国内平台（如 Gitee Pages）

---

## 更新网站内容

### 更新文章或项目

1. 修改本地 HTML 文件
2. 提交更改：
   ```bash
   git add .
   git commit -m "更新内容"
   git push
   ```
3. 等待自动部署完成

### 添加新文章

1. 复制现有的文章 HTML 文件
2. 修改内容和文件名
3. 在主页添加链接
4. 提交并推送

---

## 推荐的部署平台对比

| 平台 | 免费额度 | 国内访问速度 | 自定义域名 | 难度 |
|------|---------|------------|-----------|------|
| GitHub Pages | ✅ 无限 | ⚠️ 慢 | ✅ 支持 | ⭐⭐ |
| Vercel | ✅ 无限 | ⚠️ 慢 | ✅ 支持 | ⭐ |
| Netlify | ✅ 100GB/月 | ⚠️ 慢 | ✅ 支持 | ⭐ |
| Gitee Pages | ✅ 1GB | ✅ 快 | ✅ 支持 | ⭐⭐ |

**推荐**：
- 国外用户：GitHub Pages 或 Vercel
- 国内用户：Gitee Pages

---

## 下一步

1. ✅ 选择一个部署平台
2. ✅ 按照步骤完成部署
3. ✅ 访问你的网站
4. ✅ 分享给朋友
5. ✅ 持续更新内容

---

祝你部署成功！🎉
