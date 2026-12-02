# 月光小手机

一个单文件、离线优先的 AI 情感陪伴手机模拟器。用浏览器打开 `小手机.html` 即可使用，不需要安装、构建或后端服务。

## 功能

- 多角色私聊、群聊、人物设定与世界书合集
- 朋友圈、日记、长期记忆、通话文字记录
- 番茄钟、TXT / Markdown / DOCX 文献阅读、PDF 文字提取尝试
- 文献目录、批注、便利贴、选文询问
- 自定义主题、壁纸、图标、锁屏与桌面
- 兼容 OpenAI `/chat/completions` 的接口方案
- 数据保存在本机浏览器：文字在 `localStorage`，媒体在 `IndexedDB`
- 完整备份导出与恢复

## 本地使用

直接双击或用浏览器打开：

```text
小手机.html
```

推荐使用最新版 Edge 或 Chrome。应用不上传聊天数据；如果配置了 API，请求会直接从浏览器发往你填写的接口地址。

## 部署到 GitHub Pages

仓库只跟踪三个部分：

```text
小手机.html
README.md
.github/workflows/deploy-pages.yml
```

部署工作流会在 GitHub Actions 中把 `小手机.html` 复制为 `_site/index.html`，再发布到 GitHub Pages，因此线上首页是干净的根路径，不需要手动维护重复的 `index.html`。

### 1. 创建仓库

在 GitHub 新建一个 **Public** 仓库，例如：

```text
moon-phone
```

不要勾选自动创建 README、`.gitignore` 或 License。

### 2. 推送当前目录

在当前目录执行：

```powershell
git remote add origin https://github.com/YOUR_NAME/moon-phone.git
git branch -M main
git push -u origin main
```

如果已经添加过 `origin`，把第一行换成：

```powershell
git remote set-url origin https://github.com/YOUR_NAME/moon-phone.git
```

### 3. 打开 Pages

进入仓库：

```text
Settings → Pages → Build and deployment → Source
```

选择：

```text
GitHub Actions
```

随后每次推送到 `main`，工作流都会自动部署。部署完成后，地址通常是：

```text
https://YOUR_NAME.github.io/moon-phone/
```

## 数据迁移提醒

浏览器的 `localStorage` 和 `IndexedDB` 按“来源”隔离：

- 本地文件：`file:///...`
- GitHub Pages：`https://YOUR_NAME.github.io/...`

这是两个不同的存储空间。部署后线上版本不会自动出现本地版本的数据。

迁移步骤：

1. 在本地版本的「备份」里导出备份文件。
2. 打开线上版本。
3. 在「备份」里导入刚刚的文件。
4. 确认聊天、图片、音乐和文献都在，再删除旧的本地备份文件。

备份文件包含 API 钥匙和私人内容，**不要提交到 Git 仓库，也不要公开分享**。

## 安全说明

- 源码中不包含 API Key；钥匙只保存在使用者的浏览器中。
- API 请求由浏览器直连接口，遇到跨域限制时应用会提示。
- 仓库的 `.gitignore` 使用白名单模式，只允许应用、README 和部署工作流进入版本库。
- 部署到公开仓库意味着源码公开；应用本身不包含你的本地聊天数据。

## 版本

- `v1.0.0`：当前单文件版本基线。
