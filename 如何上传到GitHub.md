# 如何把本文件夹上传到 GitHub

目标仓库：`https://github.com/<你的账号>/apec2026-shenzhen`（Public）

## 一、建号与建仓

1. 用一个**不绑定真实姓名**的账号登录 GitHub（邮箱可用专用邮箱）。
2. 右上角 `+` → **New repository**。
3. Repository name 填 `apec2026-shenzhen`；Description 填：
   `2026 深圳 APEC 发言资料库：19 篇官方全文、101 条可验证主张、193 份中文 PDF。`
4. 选 **Public**；**不要**勾选 Add a README / .gitignore / license（本文件夹已自带）。
5. Create repository。

## 二、上传（二选一）

### 方式 A：GitHub Desktop（推荐，193 个文件更稳）

1. 安装 GitHub Desktop，登录同一账号。
2. `File` → `Add local repository` → 选择本文件夹 `01_GitHub_仓库`。
3. 提示 “not a Git repository” 时点 **create a repository**，Name 填 `apec2026-shenzhen`，Create。
4. 左下角 Summary 填 `APEC 2026 Shenzhen knowledge base: 193 PDFs`，点 **Commit to main**。
5. 点 **Publish repository**，取消勾选 “Keep this code private”，Publish。

### 方式 B：命令行（已安装 Git）

在本文件夹打开 PowerShell：

```powershell
git init
git add .
git commit -m "APEC 2026 Shenzhen knowledge base: 19 speeches, 101 claims, 193 PDFs"
git branch -M main
git remote add origin https://github.com/<你的账号>/apec2026-shenzhen.git
git push -u origin main
```

首次 push 会要求登录，按提示用浏览器授权即可。仓库约 128 MB，上传需要几分钟。

## 三、发布后设置

1. 仓库首页右侧 **About** → 齿轮：
   - Description 同上；
   - Topics 填：`apec` `apec2026` `shenzhen` `knowledge-base` `speeches` `china`。
2. **Releases** → `Draft a new release`：
   - Tag：`v0.4`；Title：`v0.4：2026 深圳 APEC 发言资料库`；
   - 上传 `发布物料/02_网盘/APEC2026深圳信息库_完整版.zip` 作为附件（约 99 MB）；
   - 说明里写一句“完整 PDF 打包下载，无需 git”。
3. 不需要开启 GitHub Pages。
4. 不需要再添加 LICENSE —— 仓库根目录已有 `LICENSE` 与 `LICENSE-CODE`。

## 四、注意

- 单个 PDF 最大 2.8 MB，远低于 GitHub 100 MB 单文件限制；整体约 128 MB，低于 1 GB 建议上限。
- 若以后加入更多年份的资料导致仓库超过 1 GB，改用 **Git LFS** 或只保留 Release 附件。
- 仓库是公开的，**不要**把 `sources/`（第三方网页快照）、`data/`（含个人判断字段）、本地路径或任何账号信息一起上传。本文件夹已只包含 PDF。
