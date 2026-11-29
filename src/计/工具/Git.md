# Git

> [官网](https://git-scm.com/)；

## 安装配置

> [下载](https://git-scm.com/downloads)；

```shell
apt install -y git
```

### gitconfig

全局：`~/.gitconfig`

```ini
[alias]
  st = status
  ci = commit
  br = branch
  co = checkout
  # #图形化，hash值简化，单行
  lg = log --graph --abbrev-commit --pretty=oneline
  lgc = log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
  # 查看最近的提交
  last = log -1 HEAD

  # 撤销上一次提交 (代码保留在暂存区，写错 commit 信息时极度好用)
  undo = reset HEAD~1 --soft
  # 撤销暂存区的修改
  unstage = reset HEAD --
  # 撤销所有未提交的本地修改 (直接抛弃工作区改动)
  discard = checkout --
  # 清理未跟踪的文件
  cleanall = "!git clean -df"

  # 带参数的交互式变基：用法 `git rebh 3` (合并最近3个提交)
  rebh = "!git rebase -i HEAD~"

[color]
    # 让终端的 Git 输出带颜色
    ui = auto
[core]
  # 关闭 quotepath，使中文不以八进制的字符编码显示，而是显示汉字
  quotepath=false
  # 自动处理跨平台换行符（Windows 提交时转 LF，拉取时转 CRLF，Mac/Linux 保持原样）
  autocrlf = input
  # 设置默认编辑器（如果是用 vim 就写 vim，vscode 写 code --wait）
  editor = vim

[http]
  # http 代理
  proxy = http://<proxy_server_addr>:<port>
[https]
  # https 代理
  proxy = https://<proxy_server_addr>:<port>
  # 关闭证书校验
  sslVerify = false

[push]
    # 第一次 push 时自动建立本地与远程分支的追踪关系（不需要每次写 -u origin xxx）
    default = current
    # 设置默认推送策略（只推当前分支）
    autoSetupRemote = true
[pull]
    # 拉取时默认使用 rebase 策略（避免产生难看的 Merge branch 'main' of... 记录）
    rebase = true

[user]
  name = Tianchi
  email = yuanyatianchi@gmail.com
```

仓库：`<git-repository>/.git/config`

```shell
cat > ~/.gitconfig <<EOF
# 内容同上
EOF
# 查看
git config --list
```

### gitignore

仓库：`<git-repository>/.gitignore`

```gitignore
# ==========================================
# 🐍 Python
# ==========================================
# 字节码与缓存
__pycache__/
*.py[cod]
*$py.class

# 虚拟环境
.venv/
venv/
env/
ENV/

# 测试与工具缓存
.pytest_cache/
.coverage
htmlcov/

# 打包与构建产物
build/
dist/
*.egg-info/
.eggs/

# Jupyter Notebook
.ipynb_checkpoints/

# ==========================================
# 🐹 Go
# ==========================================
# 编译生成的二进制可执行文件
*.exe
*.exe~
*.dll
*.so
*.dylib
*.test
*.out

# 编译输出目录
bin/
pkg/

# Go 工作区文件
go.work
go.work.sum

# ==========================================
# 🦀 Rust
# ==========================================
# 编译产物（极大，绝不提交）
target/
*.pdb
*.rs.bk

# ==========================================
# 🌐 前端 (Node.js / TS / React / Vue 等)
# ==========================================
# 依赖包（极其重要，绝不提交）
node_modules/

# 构建产物与打包目录
dist/
build/
out/
.next/
.nuxt/
.output/

# 各类前端工具缓存
.npm/
.yarn/
.pnpm-store/
.eslintcache
.parcel-cache
.cache/

# 测试覆盖率
coverage/
.nyc_output/

# 前端环境变量
.env.local
.env.*.local

# ==========================================
# 🛠️ 编辑器 / 操作系统 / 通用临时文件
# ==========================================
# 系统垃圾文件
.DS_Store
Thumbs.db

# 编辑器配置
.vscode/
.idea/
*.swp

# 通用备份与日志
*.bak
*.log
*.tmp
```

## 场景参考

### 清除全部提交信息 by update-ref

```Shell
# 1. 软重置到最初状态（保留所有代码，只是清空了 git 的提交记录）
git update-ref -d HEAD

# 2. 重新把所有文件加进去
git add .

# 3. 创建一个全新的、唯一的 commit
git commit -m "chore: 重新初始化仓库，合并所有历史提交"

# 4. 强制推送到 GitHub
git push -f origin main
```

## Git 约定式提交规范 (Conventional Commits) 速查表

格式：`<type>(<scope>): <subject>`
（注：`(scope)` 为可选的作用域，比如 `auth`、`ui`、`api`）

#### 🏆 核心高频标记（日常 90% 场景适用）

- `feat`: 新增功能 (Feature)
  - 示例: `feat(auth): 增加微信登录模块`
- `fix`: 修复 Bug (Fix)
  - 示例: `fix(ui): 修复移动端侧边栏无法点击的问题`
- `docs`: 仅修改文档，如 README、Markdown 笔记 (Documentation)
  - 示例: `docs: 更新 GitHub Actions 部署说明`
- `chore`: 日常杂务、构建过程或辅助工具的变动（不影响业务逻辑） (Chore)
  - 示例: `chore: 升级 cargo 依赖包` 或 `chore: 更新 .gitignore`
- `refactor`: 代码重构（既不增加新功能，也不修复 bug，仅优化结构） (Refactor)
  - 示例: `refactor: 提取公共请求方法`

#### 🛠️ 进阶与特定场景标记

- `style`: 代码格式调整（不影响运行的变动，如空格、缩进、分号）
  - 示例: `style: 格式化整个项目代码`
- `test`: 增加测试或修改现有测试
  - 示例: `test: 增加登录功能的单元测试`
- `perf`: 优化性能、提升运行速度 (Performance)
  - 示例: `perf: 减少首页加载时的网络请求`
- `build`: 影响构建系统或外部依赖的更改（如 webpack、cargo 配置）
  - 示例: `build: 修改 Cargo.toml 构建参数`
- `ci`: 对 CI/CD 配置文件或脚本的更改 (Continuous Integration)
  - 示例: `ci: 优化 mdBook 自动部署流程`
- `revert`: 回滚之前的某个提交
  - 示例: `revert: 回滚 feat(auth): 增加微信登录模块`

#### 🚀 为什么使用这种规范？

1. **可读性极强**：一眼看穿每次提交的目的。
2. **自动化**：机器可以通过扫描 `fix`（发 Patch 版本）、`feat`（发 Minor 版本）等前缀，自动生成更新日志（Changelog）和版本号。
3. **个人建议**：不用死记硬背所有标记。日常开发中，记住 **`feat`、`fix`、`docs`、`chore`** 这四个就完全够用了。

## 基本操作

#### clone

#### init

#### remote

```shell
# 添加
git remote add <origin_name> <git@x.x:x/x.git or https://x.x/x/x.git>
# 删除

# 修改 url
git remote set-url <origin_name> <git@x.x:x/x.git or https://x.x/x/x.git>
# 查看
git remote
# 查看详细地址


git remote -v
# 删除远程的仓库的所有跟踪分支和配置设置
git remote remove <repositoryName>
# 重命名远程仓库在本地的简称
git remote rename <oldName> <newName>
# 查看
git remote show `<repositoryName>`：

```

#### tag

```
# ==========================================
# 🏷️ Git Tag (标签) 常用操作速查表
# ==========================================

# ------------------------------------------
# 1. 创建标签
# ------------------------------------------
# 创建轻量标签（仅作为 commit 指针，不推荐用于正式发布）
git tag v1.0.0

# 创建附注标签（包含作者、日期、说明，强烈推荐）
git tag -a v1.0.0 -m "Release version 1.0.0"

# 给指定的历史 commit 打标签
git tag -a v0.9.0 <commit-hash> -m "历史版本 0.9.0"


# ------------------------------------------
# 2. 查看标签
# ------------------------------------------
# 列出所有标签
git tag

# 使用通配符过滤标签（如查看所有 v1.x 版本）
git tag -l "v1.*"

# 查看某个标签的详细信息（包括 commit 信息和说明）
git show v1.0.0

# 查看距离当前 HEAD 最近的标签（查当前版本号极其好用）
git describe --tags --abbrev=0


# ------------------------------------------
# 3. 推送与拉取标签
# ------------------------------------------
# 注意：默认的 git push 不会推送标签，必须显式操作！

# 推送单个标签到远程
git push origin v1.0.0

# 推送本地所有未推送的标签到远程
git push origin --tags

# 从远程拉取所有标签
git fetch --tags


# ------------------------------------------
# 4. 删除标签
# ------------------------------------------
# 删除本地标签
git tag -d v1.0.0

# 删除远程标签（注意：执行后本地标签依然存在，需要单独执行上面的命令）
git push origin --delete v1.0.0


# ------------------------------------------
# 5. 基于标签切分支（常用于紧急修复 Bug）
# ------------------------------------------
# 基于标签创建并切换到新分支（旧语法）
git checkout -b hotfix-v1.0.1 v1.0.0

# 基于标签创建并切换到新分支（Git 2.23+ 推荐的安全语法）
git switch -c hotfix-v1.0.1 v1.0.0
```

#### branch

#### pull

- `git pull [option]... <远程主机名> [branch-name]:[local-branch-name]`

```shell
git pull origin remoteBranch:localBranch #获取远程origin上的分支branch1，并合并到本地的分支branch2

# rebase pull避免产生 merge commit 记录
git pull --rebase <remote_name> <branch_name>

# 拉取分支；--allow-unrelated-histories：可选参数，可以合并两个独立启动仓库的历史
git pull <--rebase> `<repositoryName>` `<branchName>` <--allow-unrelated-histories>
```

#### push

git push <--set-upstream> `<repositoryName>` `<branchName>`：推送到远程仓库

#### merge

我的需求在 `feature/tianchi/xxx`分支上写完，要合并到 `develop`里面，需要先选择到开发分支再去merge我的分支，会是 `Merge branch 'feature/tianchi/xxx' into 'develop'`，千万**不要**在我的分支上去merge开发分支，会变成 `Merge branch 'develop' into 'feature/tianchi/xxx'`

```shell
#正确操作如下
git pull origin develop:develop
git checkout develop
git merge feature/tianchi/xxx
```

#### revert

<https://juejin.im/post/6844903614767448072>

重提回退版本

```shell
git revert -n xxxxxxx
git commit -m "恢复到xxxxxxx版本"
```

重提回退到指定版本，将此次回退作为新的提交重提，不删除该版本之后的提交。效果如下

```shell
$ git log
xxxxxx3 第3次提交
xxxxxx2 第2次提交
xxxxxx1 第1次提交
$ git revert -n xxxxxx2
$ git commit -m "恢复到第2次提交"
$ git log
xxxxxx4 恢复到第2次提交
xxxxxx3 第3次提交
xxxxxx2 第2次提交
xxxxxx1 第1次提交
```

推荐使用，尤其是在将回退版本的后面的提交已推送到远程仓库时，revert 后也能简单直接提交

#### reset

重设回退版本

```shell
# HEAD 直接指向指定版本号
git reset --hard xxxxxxx
# 前移 HEAD，几个^表示前移几个版本
git reset --hard HEAD^
```

重设回退到指定版本，该版本之后的提交都将被删除。效果如下

```shell
$ git log
xxxxxx3 第3次提交
xxxxxx2 第2次提交
xxxxxx1 第1次提交
$ git reset --hard HEAD^
$ git log
xxxxxx2 第2次提交
xxxxxx1 第1次提交
```

参数

- \--soft： 回退后a分支修改的代码被保留并标记为add的状态（git status 是绿色的状态）
- \--mixed： 重置索引，但不重置工作树，更改后的文件标记为未提交（add）的状态。默认操作。
- \--hard： 重置索引和工作树，并且a分支修改的所有文件和中间的提交，没提交的代码都被丢弃了。
- \--merge： 和--hard类似，只不过如果在执行reset命令之前你有改动一些文件并且未提交，merge会保留你的这些修改，hard则不会。【注：如果你的这些修改add过或commit过，merge和hard都将删除你的提交】
- \--keep： 和--hard类似，执行reset之前改动文件如果是a分支修改了的，会提示你修改了相同的文件，不能合并。如果不是a分支修改的文件，会移除缓存区。git status还是可以看到保持了这些修改。

视情况使用，尤其不建议在将回退版本的后面的提交已推送到远程仓库时使用，否则本地版本落后于远程版本，只有强推才能覆盖推送，风险较大

#### rebase

### clean

```sh
git clean -f
git clean -d -fx #强制删除Untracked files
```

## GitHub

### Github Desktop

> [GitHub Desktop](https://desktop.github.com/)；

通过 Github Desktop 操作仓库无需代理。

### 搜索

匹配语法。

- 模糊匹配：`in:<field> <xxx>`，表示匹配某字段中包含 xxx 字符串
  - name：`in:name xxx`
  - readme：`in:readme xxx`
  - descriptio：`in:description xxx`
- 数字
  - stars:>1000 或 star>1000
  - forks:>1000 或 fork>1000
- 日期
  - pushed:>2019-04-15，表示2019年4月15日后有更新的
- 语言
  - language:go，表示 go 语言项目

## 其他

### 合并工程

- 假如有master、test、develop分支，现在有一个需求从master切出来一个demand，需求子任务从demand切出来一个demand/child：`git pull origin demand:demand`，`git ch demand`，`git ch -b demand/child`
  - 任务开发完后，需要merge demand/child into develop。切到任务分支 `git ch demand/child`，拉取develop分支 `git pull origin develop:develop`，会有很多改变，会因版本而merge develop into demand/child的相关提示，中止merge `git merge --abort`，不能让merge develop into demand/child发生，这反了，切到dev `git ch develop`，merge demand/child into develop `git merge demand/child`，编译检查 `go build xxx`，提交之前再检查版本 `git lg -5`是否是merge demand/child into develop，推送 `git push origin develop:develop`
  - develop环境调试完，需要merge demand/child into demand。切到任务分支 `git ch demand/child`，直接拉取远程demand并合并到demand/child `git pull origin demand:demand/child`，因为demand本来就是demand/child的源，所以直接合并之后要再合并回去 `git push origin demand/child:demand`，不会有什么影响，也能将其他人的更改合并进来，如果develop也这么做的话，会将demand/child不需要的develop的内容合并进来，那就只有回退版本再重新操作了

### git flow

开发

```shell
# 创建 feature/<brance_name> 分支
git flow feature start brance_name
# 合并 feature/<brance_name> 到 develop，删除 feature/<brance_name>，并切换到 develop
git flow feature finish brance_name
```

发布

```shell
# 创建 release-1.1.1 分支
git flow release start 1.1.1
# 合并 release-1.1.1 到 master，使用 release-1.1.1 分支名称打 tag，回合 release-1.1.1 到 develop，删除 release-1.1.1，并切换到 develop
git flow release finish 1.1.1
```

紧急修复

```shell
# 创建 hotfix-1.1.1 分支
git flow hotfix start 1.1.1
# 合并 hotfix-1.1.1 到 master；
# 如果存在 release-1.1.1，则合并 hotfix-1.1.1 到 release-1.1.1，否则合并 hotfix-1.1.1 到 develop；
# 删除 hotfix-1.1.1，并切换到 develop
git flow release finish 1.1.1
```