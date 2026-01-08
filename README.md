# 赵国君的个人博客

一个简洁美观的个人博客网站，使用纯HTML、CSS和JavaScript构建。

## 项目简介

这是一个个人博客项目，包含以下功能：
- 个人简介和简历展示
- 项目作品集展示
- 技术笔记文章
- 在线评论系统
- 响应式设计，支持移动端

## 项目结构

```
个人博客项目/
├── 2504000131赵国君/
│   ├── img/                    # 图片资源
│   ├── 个人博客.html           # 主页
│   ├── mssj.html               # 作品展示页
│   ├── 文章1.html              # 文章页面
│   ├── 文章2.html
│   ├── 文章3.html
│   ├── 源代码2.html
│   └── 源代码3.html
└── README.md                   # 项目说明文档
```

## 本地运行

1. 克隆或下载项目到本地
2. 直接在浏览器中打开 `2504000131赵国君/个人博客.html` 文件
3. 或者使用本地服务器（推荐）：

```bash
# 使用 Python 3
cd 2504000131赵国君
python -m http.server 8000

# 使用 Node.js (需要安装 http-server)
npx http-server -p 8000

# 然后在浏览器访问 http://localhost:8000/个人博客.html
```

## 在线部署

### 方案一：GitHub Pages (推荐)

1. **创建GitHub仓库**
   - 登录 GitHub，创建新仓库
   - 仓库名建议：`personal-blog` 或 `zhaoguojun-blog`

2. **上传项目文件**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/你的用户名/仓库名.git
   git push -u origin main
   ```

3. **启用GitHub Pages**
   - 进入仓库设置 Settings
   - 找到 Pages 选项
   - Source 选择 `Deploy from a branch`
   - Branch 选择 `main`，文件夹选择 `/root`
   - 点击 Save

4. **访问网站**
   - 等待1-2分钟，访问 `https://你的用户名.github.io/仓库名/`

### 方案二：Vercel (推荐)

1. **安装Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **部署项目**
   ```bash
   cd 2504000131赵国君
   vercel
   ```

3. **按照提示操作**
   - 登录或注册Vercel账号
   - 设置项目名称
   - 部署完成后会获得一个URL

### 方案三：Netlify

1. **访问 Netlify**
   - 打开 [https://www.netlify.com](https://www.netlify.com)
   - 注册并登录账号

2. **拖拽部署**
   - 将 `2504000131赵国君` 文件夹直接拖拽到Netlify页面
   - 等待部署完成

3. **自定义设置**
   - 可以在 Site settings 中设置自定义域名
   - 可以在 Domain management 中配置HTTPS

### 方案四：Gitee Pages (国内推荐)

1. **创建Gitee仓库**
   - 登录 Gitee，创建新仓库
   - 上传项目文件

2. **启用Gitee Pages**
   - 进入仓库页面
   - 点击 "服务" -> "Gitee Pages"
   - 选择分支（通常是master）
   - 点击启动

3. **访问网站**
   - 访问 `https://你的用户名.gitee.io/仓库名/`

## 自定义域名配置

### GitHub Pages

1. 在域名服务商处添加DNS记录：
   ```
   类型: CNAME
   主机记录: www
   记录值: 你的用户名.github.io
   ```

2. 在仓库根目录创建 `CNAME` 文件，内容为你的域名

### Vercel/Netlify

1. 在项目设置中添加自定义域名
2. 按照提示配置DNS记录

## 项目特性

- ✨ 响应式设计，适配各种设备
- 🎨 现代化的UI设计
- 💬 在线评论系统（使用localStorage存储）
- 📱 移动端友好
- 🚀 快速加载
- 🔧 纯静态，无需后端

## 技术栈

- HTML5
- CSS3
- JavaScript (ES6+)
- Font Awesome (图标库)

## 注意事项

1. **图片路径**：确保所有图片路径正确，使用相对路径 `./img/`
2. **文件编码**：所有HTML文件使用UTF-8编码
3. **浏览器兼容性**：建议使用现代浏览器（Chrome、Firefox、Edge等）
4. **评论数据**：评论数据存储在浏览器的localStorage中，清除浏览器数据会丢失

## 更新维护

### 更新内容

1. 修改HTML文件内容
2. 添加新的文章或项目
3. 更新图片资源

### 重新部署

- GitHub Pages：push代码后自动部署
- Vercel/Netlify：连接Git仓库后自动部署
- Gitee Pages：需要手动更新

## 常见问题

**Q: 部署后图片无法显示？**
A: 检查图片路径是否正确，确保图片文件已上传到正确的位置。

**Q: 评论功能不工作？**
A: 评论功能使用localStorage，需要确保浏览器支持且未禁用。

**Q: 如何修改网站标题？**
A: 修改HTML文件中的 `<title>` 标签内容。

**Q: 如何添加新文章？**
A: 复制现有的文章HTML文件，修改内容，然后在主页添加链接。

## 联系方式

- 姓名：赵国君
- 专业：人工智能技术应用
- 学校：重庆安防职业技术学院

## 许可证

本项目仅供学习和个人使用。

---

祝你部署成功！如有问题，欢迎交流。
