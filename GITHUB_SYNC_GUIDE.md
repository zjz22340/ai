# GitHub 同步指南

## 🚀 快速同步到GitHub私有仓库

### 步骤1：准备GitHub仓库

1. **登录GitHub**
   - 访问 [github.com](https://github.com)
   - 登录您的账户

2. **创建新仓库**
   - 点击右上角的 "+" 按钮
   - 选择 "New repository"
   - 仓库名：`online-mahjong-game`
   - 描述：`An online Mahjong game with AI opponents`
   - 设为私有仓库（Private）
   - 不要勾选 "Add a README file"（我们已经有了）
   - 点击 "Create repository"

### 步骤2：本地项目设置

在项目目录下执行以下命令：

```bash
# 1. 初始化Git仓库
git init

# 2. 添加所有文件到暂存区
git add .

# 3. 进行初始提交
git commit -m "Initial commit: Online Mahjong Game v1.0

Features:
- Complete Mahjong game logic
- 3 AI opponents with different difficulty levels
- Responsive web interface
- Sound effects and animations
- Real-time game state management
- 智能决策系统，支持不同游戏风格"

# 4. 添加远程仓库
git remote add origin https://github.com/YOUR_USERNAME/online-mahjong-game.git

# 5. 创建并切换到main分支
git branch -M main

# 6. 推送到GitHub
git push -u origin main
```

### 步骤3：启用GitHub Pages

1. **进入仓库设置**
   - 在GitHub仓库页面点击 "Settings" 选项卡

2. **配置Pages**
   - 在左侧菜单中找到 "Pages"
   - Source: 选择 "Deploy from a branch"
   - Branch: 选择 "main"
   - Folder: 选择 "/ (root)"
   - 点击 "Save"

3. **获取访问链接**
   - GitHub会提供一个链接：`https://YOUR_USERNAME.github.io/online-mahjong-game`
   - 等待几分钟让部署生效

## 🔐 设置私有访问

### 创建Personal Access Token

1. **进入GitHub Settings**
   - 点击右上角头像 → "Settings"

2. **进入Developer settings**
   - 在左侧菜单底部找到 "Developer settings"
   - 点击进入

3. **创建新Token**
   - 选择 "Personal access tokens"
   - 点击 "Generate new token (classic)"
   - Note: 填写描述，如 "Online Mahjong Game"
   - 选择权限：
     - ✅ repo (完整的仓库访问权限)
     - ✅ workflow (如果需要GitHub Actions)
   - 点击 "Generate token"
   - **重要**：复制生成的token并保存好

### 配置本地访问

```bash
# 使用token作为密码进行认证
git remote set-url origin https://YOUR_USERNAME:ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx@github.com/YOUR_USERNAME/online-mahjong-game.git

# 或者使用SSH（推荐）
# 1. 生成SSH密钥对
ssh-keygen -t ed25519 -C "your_email@example.com"

# 2. 添加SSH公钥到GitHub
# 在GitHub Settings → SSH and GPG keys 中添加

# 3. 修改远程URL为SSH
git remote set-url origin git@github.com:YOUR_USERNAME/online-mahjong-game.git
```

## 📁 项目文件检查

确保以下文件都已正确上传：

```
📁 online-mahjong-game/
├── 📄 index.html              # 主页面 ✓
├── 📄 README.md               # 项目说明 ✓
├── 📄 GITHUB_SYNC_GUIDE.md    # 同步指南 ✓
└── 📁 styles/
    └── 📄 main.css            # 主样式文件 ✓
└── 📁 js/
    ├── 📄 mahjong-data.js     # 麻将数据 ✓
    ├── 📄 game-logic.js       # 游戏逻辑 ✓
    ├── 📄 ai-player.js        # AI逻辑 ✓
    └── 📄 main.js            # 主控制 ✓
```

## 🌐 访问和分享

### 访问游戏
- **GitHub Pages链接**：`https://YOUR_USERNAME.github.io/online-mahjong-game`
- **私有仓库访问**：需要仓库权限的用户才能访问

### 分享给朋友
1. **公开分享**：将GitHub Pages链接发送给他们
2. **邀请协作者**：
   - 进入仓库 → "Settings" → "Manage access"
   - 点击 "Invite a collaborator"
   - 输入对方的GitHub用户名或邮箱

## 🔄 后续更新

### 推送更新到GitHub

```bash
# 修改代码后
git add .
git commit -m "Update: 描述您的更改"

# 推送到GitHub
git push origin main
```

### 自动部署
每次推送到main分支，GitHub Pages会自动更新！

## 🛠️ 故障排除

### 常见问题

1. **Push被拒绝**
   ```bash
   git pull origin main --rebase
   git push origin main
   ```

2. **认证失败**
   - 检查Personal Access Token是否正确
   - 确认token权限足够

3. **Pages未生效**
   - 等待5-10分钟
   - 检查仓库设置中的Pages配置
   - 确保文件结构正确

4. **游戏无法加载**
   - 检查浏览器控制台错误
   - 确认所有文件都已上传
   - 检查GitHub Pages状态

### 获取帮助

如果遇到问题，可以：
- 查看 [GitHub官方文档](https://docs.github.com)
- 提交Issue到仓库
- 检查仓库的Actions标签页查看部署状态

## 🎯 恭喜！

您的在线麻将游戏现在已经成功同步到GitHub私有仓库并可以通过网页访问了！

立即访问：**https://YOUR_USERNAME.github.io/online-mahjong-game**