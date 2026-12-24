# my-vue

## 项目说明

本项目按照截图中的课堂案例要求生成，使用 Vue + Vite，包含本地开发、生产打包和部署上线所需的目录结构。

## 常用命令

```bash
# 本地开发
npm run dev

# 项目打包（服务器上不可能上传整个 my-vue 文件夹，通过 Vite 工具将项目打包成 dist 目录，服务器上传 dist 文件夹）
npm run build

# 本地预览打包结果
npm run preview
```

## 部署线上访问

github：线上的代码仓库，保管项目代码。

vercel：静态网站托管平台（免费的服务器），可以将打包好的 vue 应用上传，外网访问。

## 自动化部署步骤

### 1. 注册 GitHub 和 Vercel 账号

- GitHub 注册：访问 github.com -> signup -> 通过邮箱注册 GitHub 账号
- Vercel 注册：访问 vercel.com -> login -> continue with github -> 输入 GitHub 账号密码登录

### 2. 在 GitHub 上新建远程仓库，将本地 Vue 项目上传至 GitHub 远程仓库

前提：电脑安装 Git 工具（分布式版本控制系统，多人协作开发工具）-> 访问 git-scm.com -> install for windows -> Click here to download（下载 Git 工具）。

Git 安装就是一直点击 Next 直到开始安装。

#### a. GitHub 新建远程仓库

1. 进入 GitHub 创建仓库页面，General 选项，输入仓库名称、项目简介。
2. Configuration 选择仓库为 private（私有的，被人访问不了）；public 其他人可以访问我们的代码仓库。
3. 点击 create repository 创建仓库。
4. 创建完成后会跳转仓库页面，复制下方本地和远程仓库关联的命令。

#### b. 在本地项目根目录右键打开 Git Bash 窗口

在安装完 Git 工具后，右键新增的选项中，依次执行下面命令：

```bash
git config --global user.name "填写注册的GitHub用户名"
git config --global user.email "填写你的GitHub邮箱"
```

> 上方 2 个命令是 Git 工具的全局配置，只需要执行一次即可，后续再 Git 上传代码无需重复执行。

```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/zmWeb2017/my-vue.git
git push -u origin main
```

以上命令执行完毕后，刷新 GitHub 仓库页面就会有 my-vue 项目。

### 3. 在 Vercel 中导入 GitHub 仓库完成自动部署

1. 打开 Vercel 官网，登录 GitHub 账号。
2. 点击 Add New -> Project，选择本项目对应的 GitHub 仓库。
3. 保持框架预设为 Vite，输出目录为 dist，点击 Deploy。
4. 部署完成后，Vercel 会生成外网访问地址。

## 本次作业已完成内容

- 已生成 Vue + Vite 源码项目。
- 已执行 `npm install` 安装依赖。
- 已执行 `npm run build` 生成 `dist` 生产打包目录。
- 在线注册 GitHub、授权 Vercel、推送代码和发布站点需要使用本人账号完成。
