---
title: "Github Repository管理"
date: 2026-12-02T14:58:26+08:00
draft: false
categories: ["学习"]
tags: ["GitHub"]
---

写的代码、小工具上传到 GitHub 是个非常好的习惯，不仅可以作为代码备份，还能分享给别人。

不过在上传之前，有一个**非常重要的事情需要注意**：千万不要把生成的 `build`、`dist` 文件夹和 `.exe` 文件传上去。GitHub 是用来存代码的，传几十兆的 exe 文件会让仓库变得非常臃肿。我们只传代码和说明文档。

为了照顾不同习惯，提供两种上传方法：

### 方法一：在网页端直接上传（最适合新手，零命令）
如果您不想敲命令，直接在浏览器里点点鼠标就能完成。

1. **新建仓库**：登录 GitHub，点击右上角的 `+` 号，选择 **New repository**。
2. **填写信息**：
   - Repository name 填入项目名（如 `IP-Manager`）。
   - 选择 **Public**（公开）或 **Private**（私有）。
   - **不要**勾选 `Add a README file` 等初始化选项。
   - 点击 **Create repository**。
3. **整理本地文件**：在电脑上新建一个文件夹，把 `app.py` 放进去，**千万别把 exe 和 build 文件夹放进去**。您可以再新建一个叫 `README.md` 的文本文件，写一段简单的说明（比如这个软件怎么用、怎么打包）。
4. **上传**：在刚才建好的 GitHub 仓库页面，点击 **"uploading an existing file"** 链接。把您整理好的 `app.py` 和 `README.md` 拖拽进去，点击底部的 **Commit changes** 即可。

### 方法二：用 Git 命令行上传（最标准，适合后续更新）
如果您电脑上装了 Git，或者想在 PyCharm 里直接操作，这是最专业的做法。

#### 1. 先在 GitHub 上建一个空仓库
同方法一，建一个不包含任何初始文件的空仓库，复制页面上给出的仓库地址（比如 `https://github.com/您的用户名/您的项目名.git`）。

#### 2. 创建 `.gitignore` 文件（重要！）
在您的 `app.py` 所在的文件夹里，新建一个名为 `.gitignore` 的文件（注意前面有个点），用记事本打开，把不需要上传的东西写进去：
```text
# 忽略打包生成的文件
build/
dist/
*.spec

# 忽略数据库文件（如果不想把数据传上去）
*.db

# 忽略 Python 缓存
__pycache__/
```
*(提示：如果您希望仓库里带一个空的初始数据库，可以把 `*.db` 这行删掉)*

#### 3. 在 PyCharm 的终端里操作
打开 PyCharm 底部的 Terminal（终端），确保路径在您的代码目录下，依次输入以下命令：

```bash
# 1. 初始化 Git 仓库
git init

# 2. 添加所有文件（此时 .gitignore 会发挥作用，自动屏蔽 exe 和 db）
git add .

# 3. 提交更改，并写上一句备注
git commit -m "first commit: 简易IP管理系统"

# 4. 把本地仓库和 GitHub 关联（替换成您自己的仓库链接）
git remote add origin https://github.com/您的用户名/您的项目名.git

# 5. 推送到 GitHub（如果是第一次用，可能会弹窗让您登录 GitHub 账号）
git branch -M main
git push -u origin main
```

---

## 版本管理

版本管理，主要是在 PyCharm 中完成提交和打标签，然后推送到 GitHub 并创建 Release。下面把版本管理的基础操作和具体发布步骤串起来。

### 一、前置准备：确认 Git 已就绪

进入 `File → Settings → Version Control → Git`，确认 `Path to Git executable` 正确，点击 Test 验证。

如果项目尚未启用 Git，右键项目根目录 → `Git → Init Project`，生成 `.git` 目录即可。

### 二、日常核心：提交与推送

要把这次修改体现为“第二版”，核心是在 PyCharm 里完成 **提交（Commit）** 和 **打标签（Tag）**，然后推送到 GitHub 并基于标签 **创建 Release**。

下面是具体的操作步骤。

#### 📦 第一步：在 PyCharm 中提交为“第二版”

假设你的项目已经和 Git、GitHub 关联好了，这次只是修改了 `IP.py` 文件。

1.  **打开提交窗口**：在 PyCharm 中，按 `Ctrl + K` (Windows/Linux) 或 `Cmd + K` (Mac) 打开 **Commit** 工具窗口。
2.  **填写清晰的提交信息**：勾选被修改的 `IP.py` 文件，在提交信息框中填写一条能说明本次改动的消息。推荐使用 **Conventional Commits** 规范，它能让版本历史更清晰。
    *   **示例**：`feat: 新增按VLAN/网段导出IP列表的功能`
    *   这里的 `feat:` 前缀表示这是一个新功能（New Feature），对应语义化版本中的 **MINOR** 级别更新。
3.  **提交并推送**：点击 **Commit and Push...** 按钮，将这次提交同时保存到本地仓库并推送到 GitHub。

文件颜色可辅助判断状态：**红色**为未跟踪，**绿色**为已暂存，**蓝色**为已修改未暂存。

#### 🏷️ 第二步：在 PyCharm 中打上“v2.0.0”标签

标签（Tag）是给提交历史中的一个特定节点打的“里程碑”标记，非常适合用来标识版本。

1.  **打开 Git 日志**：在 PyCharm 底部打开 **Git** 工具窗口，并切换到 **Log** 选项卡。
2.  **定位提交**：在提交历史中，找到你刚刚为“第二版”所做的提交记录。
3.  **创建标签**：右键点击该提交，选择 **New Tag...** (新建标签)。
4.  **填写标签信息**：
    *   **Tag Name**：输入 `v2.0.0`。这是遵循 **语义化版本（Semantic Versioning）** 的格式，主版本号.次版本号.修订号。因为这次是新增了功能，同时保持了向后兼容，所以主版本号可以从 `v1` 升到 `v2`。
    *   **Message**：可以填写这个版本的说明，例如 `第二版：新增CSV和ZIP导出功能`。填写后会创建一个附注标签（Annotated Tag），更推荐这种方式。
5.  **推送标签**：创建好标签后，需要手动将它推送到 GitHub。在 PyCharm 中，可以再次使用 **Push** 功能（`Ctrl+Shift+K` / `Cmd+Shift+K`），在弹出的窗口中勾选这个标签并推送。

#### 🚀 第三步：在 GitHub 上创建 Release

标签推送到 GitHub 后，就可以基于它来创建一个正式的 **Release** 页面，这对使用者来说非常友好，别人可以直接下载您的打包软件。

1.  进入你 GitHub 上的仓库主页。
2.  点击右侧的 **Releases**，然后点击 **Draft a new release** 按钮。
3.  在 **Choose a tag** 下拉菜单中，选择你刚刚推送的 `v2.0.0` 标签。
4.  填写 **Release title**（例如：`v2.0.0 - 支持CSV和ZIP导出`），并在 **Describe this release** 框中详细描述这个版本的新增功能。
5.  在底部的 **Attach binaries by dropping them here** 区域，把您打包好的 `exe` 文件直接拖拽进去。
6. 点击 **Publish release** 即可完成发布。
这样，别人进入您的 GitHub 项目时，就能在右侧看到 Releases 区域，直接下载到您打包好的独立程序，而您的代码仓库依然干净清爽。

通过以上步骤，你的“第二版”就不仅在代码上完成了功能，也在版本控制系统中有了清晰的记录和发布标识。

### 三、分支管理（可选，更规范）

为了让版本管理更规范，你也可以在开发新功能时使用分支。

*   **创建功能分支**：可以从 `main` 分支创建一个名为 `feature/export-functionality` 的分支来进行开发。
*   **完成开发后合并**：开发完成并测试后，再通过 Pull Request 将功能分支合并回 `main` 分支。
*   **再打标签**：合并完成后，再到 `main` 分支上执行上面的打标签和创建 Release 的步骤。这是一种更符合团队协作规范的做法。

### 四、查看历史与回滚

- **未提交的修改**：右键文件 → `Git → Rollback`，丢弃本地改动（慎用）。
- **已提交的版本**：Log 中右键提交 → `Revert Commit` 生成新提交抵消旧提交（相对安全）；`Reset Current Branch to Here` 可回退指针，Hard 模式会丢弃后续代码，需谨慎。
- **本地快照**：右键文件/文件夹 → `Local History → Show History`，可找回未提交的改动，适合误删补救。

## 如何打包软件
Python 写的程序，可以通过**打包工具（PyInstaller）**把 `.py` 脚本连同 Python 环境、Flask 框架一起打包成一个独立的 `.exe` 可执行文件。

打包好之后，发给任何人（哪怕他电脑上没装 Python），双击就能运行。

下面是完整的打包步骤：

### 第一阶段：安装打包工具
在PyCharm中
1. 看软件最下方，找到 **Terminal（终端）** 标签并点击。
2. 在终端里输入以下命令并回车，安装 `pyinstaller` 工具：
   ```bash
   pip install pyinstaller
   ```
3. 等待安装完成。

### 第二阶段：执行打包命令
在刚才的 Terminal（终端）里，输入以下命令并回车：

```bash
pyinstaller -F -n "校园IP管理系统" app.py
```
这样打出来的就是 `校园IP管理系统.exe`。

**参数解释：**
*   `-F`：代表打包成一个独立的 `.exe` 文件（而不是一堆散装文件）。
*   `app.py`：您的主程序文件。

按下回车后，终端会疯狂滚动很多英文字母。等到最后出现 `Building EXE from EXE-00.toc completed successfully.` 就代表打包成功了。

### 第三阶段：找到并运行您的软件
1. 打包成功后，看 PyCharm 左侧的项目目录，会多出几个文件夹（`build`、`dist`、还有一个 `app.spec` 文件）。
2. 打开 **`dist`** 文件夹，里面那个 **`校园IP管理系统.exe`** 就是您的独立软件！
3. 双击 `校园IP管理系统.exe`，它会弹出一个黑色窗口，同时 1.5 秒后您的浏览器会自动打开系统页面。
4. **注意**：第一次运行 exe 时，它会在 exe 所在的当前目录下生成一个 `ip_manager.db` 数据库文件。**以后您的数据都在这里**。如果您把 `app.exe` 拷贝到 U 盘里，记得把 `ip_manager.db` 一起拷走。

### 完整节奏

改代码 → `Ctrl+K` 提交 → 需要时开分支 → 完成后合并 → 打 `v2.0.0` 标签并推送 → GitHub 创建 Release。

PyCharm 中提交和分支操作很顺手，唯一需注意的是：**标签默认不随 Push 一起走，必须手动推送**。