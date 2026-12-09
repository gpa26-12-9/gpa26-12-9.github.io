# 江宇恒的角落 · 《计算机基础》课程设计

一个用 HTML + CSS 手工编写的个人主题网站，共 5 个页面，可直接上传到 GitHub Pages 发布。

## 一、文件说明

```
myweb/
├── index.html          主页（含其它 4 个分页面入口）
├── about.html          关于我
├── hobby.html          我的爱好
├── notes.html          学习笔记（含代码块与复习节奏）
├── contact.html        给我留言（含表单交互）
├── css/
│   └── style.css       全站公共样式（约 490 行，含响应式）
└── images/             5 张配图，共约 0.8 MB
```

所有页面之间的链接、图片、样式表**全部使用相对路径**，整个 `myweb` 文件夹放到任何位置打开都能正常显示。

## 二、本地预览

双击 `index.html` 用浏览器打开即可。建议用 VS Code + Live Server 插件预览，改完刷新更快。

## 三、上传到 GitHub 并发布（本站实际采用的流程）

1. 注册 / 登录 GitHub，右上角 **+ → New repository**，仓库名填 `gpa26-12-9.github.io`（**仓库名与账号同名**，Pages 才会把页面挂在根路径），可见性选 **Public**，创建。
2. 把本文件夹里的**全部内容**（`index.html`、`about.html`、`hobby.html`、`notes.html`、`contact.html`、`css/`、`images/`、`README.md`）传到仓库**根目录**。
   - 网页端：仓库首页 **Add file → Upload files**，把整个文件夹拖进去。
   - 命令行：`git add . && git commit -m "完成课程设计网页" && git push origin main`。
3. 确认仓库根目录下能直接看到 `index.html`，`css`、`images` 两个文件夹也在根目录，而不是被套了一层文件夹。
4. 打开仓库页面 → **Settings → Pages** → Source 选 **Deploy from a branch** → 分支选 **main**、目录选 **/ (root)** → **Save**。
5. 等待 1～2 分钟刷新页面，顶部出现 “Your site is live at …” 即发布成功。
6. 访问地址：`https://gpa26-12-9.github.io/index.html`
   把这个链接填进作业提交表。

## 四、常见问题

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| 图片全部裂开 | 上传时少传了 images 文件夹，或图片名大小写不一致 | 确认 images 与 index.html 同级；GitHub 区分大小写，统一用英文小写命名 |
| 打开网址是 404 | Pages 未开启、分支选错，或部署还没完成 | 回到 Settings → Pages 检查分支与目录，等待 1～2 分钟后强制刷新 |
| 首页能开，点链接 404 | 文件名写错，或用了中文文件名 | 逐一核对 href 与实物文件名是否完全一致 |
| 页面没有样式 | css 文件夹没传，或路径写成了绝对路径 | 确认 `<link rel="stylesheet" href="css/style.css">` 且 css 文件夹已上传 |
| 手机上看排版乱 | 页面缺少 viewport 声明 | 本站在各页面 `<head>` 中已加入，若自行新建页面记得补上 |

## 五、二次修改建议

- **换配色**：只改 `css/style.css` 顶部 `:root` 里的 `--accent`、`--warm` 两个变量，全站立即统一换色。
- **换成自己的信息**：把 5 个页面里的姓名、简介、联系方式替换掉；`images/` 里的插画可换成自己的图片（保持文件名不变最省事）。
- **加页面**：复制 `about.html` 改名为 `works.html`，把 5 个页面导航栏里的 `<ul class="nav-list">` 都补上一个 `<li>`，保证导航一致。
- 提交前删除本说明文件也可以，不影响网页运行。

## 六、说明

站内配图为扁平插画风格的示意素材，用于展示图文排版效果；网页结构与样式未使用任何现成模板，均按课程要求手工编写。