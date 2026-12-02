# Fox Phone

一个单文件、离线优先的 AI 情感陪伴手机模拟器。用浏览器打开 `小手机.html` 即可使用，不需要安装、构建或后端服务。

> 项目对外名称是 **Fox Phone**。源文件暂时保留原名 `小手机.html`，避免改变本地文件地址后，浏览器找不到原来的 localStorage / IndexedDB 数据；部署时会自动复制为 `index.html`。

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

## 线上地址

部署完成后：

```text
https://teafox87.github.io/fox-phone/
```

打开后直接进入 Fox Phone 的锁屏，点一下进入桌面。

## 仓库结构

仓库只跟踪：

```text
小手机.html
README.md
.gitignore
.gitattributes
.github/workflows/deploy-pages.yml
```

部署工作流会把 `小手机.html` 复制为 `_site/index.html`，再发布到 GitHub Pages，因此线上首页是干净的根路径。

## 部署到 GitHub Pages

### 1. 创建仓库

仓库地址：

```text
https://github.com/teafox87/fox-phone
```

仓库需要是 **Public**。

### 2. 推送

在 `D:\biyesheji` 执行：

```powershell
git remote add origin https://github.com/teafox87/fox-phone.git
git push -u origin main
git push origin v1.0.2
```

如果已经添加过 `origin`：

```powershell
git remote set-url origin https://github.com/teafox87/fox-phone.git
git push -u origin main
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

### 4. 运行部署

进入：

```text
Actions → Deploy Fox Phone Pages → Run workflow
```

部署完成后访问：

```text
https://teafox87.github.io/fox-phone/
```

## 数据迁移提醒

浏览器的 `localStorage` 和 `IndexedDB` 按“来源”隔离：

- 本地文件：`file:///...`
- GitHub Pages：`https://teafox87.github.io/...`

这是两个不同的存储空间。部署后线上版本不会自动出现本地版本的数据。

迁移步骤：

1. 在本地版本「备份」里导出备份文件。
2. 打开线上版本。
3. 在「备份」里导入备份文件。
4. 确认聊天、图片、音乐和文献都在，再删除旧备份。

备份文件包含 API 钥匙和私人内容，**不要提交到 Git 仓库，也不要公开分享**。

## 更新网站

以后修改 `小手机.html` 后：

```powershell
cd D:\biyesheji
git add 小手机.html
git commit -m "update Fox Phone"
git push
```

GitHub Actions 会自动重新部署，通常 1 分钟左右生效。

## 安全说明

- 源码中不包含 API Key；钥匙只保存在使用者的浏览器中。
- API 请求由浏览器直连接口，遇到跨域限制时应用会提示。
- `.gitignore` 使用白名单模式，只允许应用、README、Git 配置文件和部署工作流进入版本库。
- 部署到公开仓库意味着源码公开；应用本身不包含你的本地聊天数据。

## 版本

- `v1.0.0`：初始单文件版本
- `v1.0.1`：品牌名改为 Fox Phone，保留本地数据兼容的源文件名
- `v1.0.2`：Fox Phone 品牌文案与间距微调
- `v1.0.3`：手机浏览器全屏视口适配，避免页面整体上下滚动
- `v1.0.4`：群聊回复按钮改为全员依次回复，补充输入头像并支持右滑退出群聊
