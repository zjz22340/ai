# 在线麻将 - 人机对战

一个功能完整的在线麻将游戏，支持与智能AI对手进行4人麻将对战。

## 🎮 游戏特性

### 核心功能
- **完整的麻将规则**：支持标准的4人麻将游戏规则
- **智能AI对手**：3个不同难度的AI玩家，具备不同的游戏风格和策略
- **实时游戏体验**：流畅的游戏流程和实时状态更新
- **响应式设计**：支持桌面和移动设备
- **音效系统**：完整的游戏音效（可开关）

### 游戏玩法
- 1个真人玩家 + 3个AI玩家
- 标准13张起手牌
- 支持胡牌、碰牌、杠牌、吃牌等所有麻将动作
- 智能AI决策系统，支持不同难度级别
- 实时分数统计和游戏结果

### AI特性
- **AI玩家个性化**：每个AI都有独特的游戏风格
  - 激进型：更倾向于积极进攻
  - 保守型：注重防守，等待机会
  - 平衡型：综合考虑各种策略
  - 机会主义型：善于把握时机
- **智能决策**：基于手牌评估、风险分析的决策系统
- **学习能力**：AI会从游戏中学习和调整策略

## 🛠️ 技术架构

### 前端技术栈
- **HTML5 + CSS3 + JavaScript (ES6+)**
- **响应式布局**：使用CSS Grid和Flexbox
- **模块化设计**：清晰的文件结构和组件分离
- **现代UI设计**：深色主题，优雅的视觉效果

### 文件结构
```
├── index.html              # 主页面文件
├── styles/
│   └── main.css           # 主样式文件
├── js/
│   ├── mahjong-data.js    # 麻将数据定义
│   ├── game-logic.js      # 游戏核心逻辑
│   ├── ai-player.js       # AI玩家逻辑
│   └── main.js           # 主控制文件
└── README.md             # 项目说明文档
```

### 核心模块说明

#### 1. MahjongGame (game-logic.js)
- 游戏状态管理
- 牌型判断和胡牌检查
- 玩家动作处理
- 分数计算

#### 2. AIPlayer (ai-player.js)
- AI决策算法
- 手牌评估系统
- 个性化AI行为
- 学习能力

#### 3. MahjongGameController (main.js)
- 用户界面控制
- 事件处理
- 游戏状态同步
- 音效管理

## 🚀 快速开始

### 本地运行
1. 下载或克隆项目文件
2. 用现代浏览器打开 `index.html`
3. 开始游戏！

### GitHub部署

#### 方法1：GitHub Pages部署
1. 在GitHub创建新仓库
2. 上传所有项目文件到仓库
3. 进入仓库设置 → Pages
4. 选择"Deploy from a branch"
5. 选择"main"分支和"/ (root)"文件夹
6. 访问提供的URL即可游戏

#### 方法2：本地Git操作
```bash
# 初始化Git仓库
git init
git add .
git commit -m "Initial commit: Online Mahjong Game"

# 添加远程仓库（替换为您的仓库地址）
git remote add origin https://github.com/yourusername/your-repo-name.git

# 推送到GitHub
git branch -M main
git push -u origin main
```

#### 方法3：使用GitHub CLI
```bash
# 如果已安装GitHub CLI
gh repo create your-repo-name --public --push
git branch -M main
git push -u origin main
```

## 🎯 游戏操作指南

### 桌面端操作
- **鼠标左键点击牌张**：选择要出的牌
- **鼠标左键双击牌张**：快速出牌
- **空格键**：摸牌
- **回车键**：出选中的牌
- **点击动作按钮**：执行游戏动作

### 移动端操作
- **点击牌张**：选择牌张
- **再次点击选中牌张**：出牌
- **点击动作按钮**：执行胡牌/碰牌/杠牌等动作

### 游戏流程
1. **发牌阶段**：每个玩家获得13张牌
2. **游戏回合**：
   - 摸牌 → 出牌 → 等待动作 → 下一个玩家
3. **动作处理**：按优先级处理胡牌、杠牌、碰牌、吃牌
4. **游戏结束**：有人胡牌或牌墙耗尽

## 🎨 自定义配置

### 修改AI难度
在 `js/main.js` 中修改AI配置：
```javascript
const aiConfigs = [
    { id: 1, difficulty: 'beginner', name: 'AI - 小明' },
    { id: 2, difficulty: 'intermediate', name: 'AI - 小红' },
    { id: 3, difficulty: 'advanced', name: 'AI - 小刚' }
];
```

### 自定义颜色主题
在 `styles/main.css` 中修改CSS变量：
```css
:root {
    --primary-500: #00A99D;  /* 主色调 */
    --success-500: #10B981;  /* 成功色 */
    --warning-500: #F59E0B;  /* 警告色 */
    /* 更多颜色变量... */
}
```

### 添加新音效
在 `js/main.js` 的 `playSound` 方法中添加音效文件支持。

## 🔧 扩展开发

### 添加新AI策略
1. 在 `ai-player.js` 中扩展AI决策算法
2. 添加新的游戏策略方法
3. 更新AI个性系统

### 增加新牌型
1. 修改 `mahjong-data.js` 中的牌型定义
2. 更新 `game-logic.js` 中的胡牌判断逻辑
3. 调整UI显示逻辑

### 多人在线对战
- 添加WebSocket通信
- 实现房间管理系统
- 添加实时同步机制

## 🐛 已知问题

1. **移动端性能**：复杂动画可能影响低端设备性能
2. **音效加载**：首次加载可能需要时间
3. **AI平衡性**：部分AI策略可能需要进一步调优

## 📝 版本历史

### v1.0.0 (当前版本)
- ✅ 完整的麻将游戏逻辑
- ✅ 智能AI对手系统
- ✅ 响应式用户界面
- ✅ 音效和动画效果
- ✅ 游戏统计功能

### 计划功能
- 🔲 多种麻将规则变体
- 🔲 多人在线对战
- 🔲 游戏回放功能
- 🔲 更丰富的AI策略
- 🔲 用户账户系统

## 🤝 贡献指南

欢迎提交Issue和Pull Request！

1. Fork 项目
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 🙏 致谢

- 麻将规则参考：中华麻将竞赛规则
- AI算法灵感：蒙特卡洛树搜索和强化学习
- UI设计灵感：现代游戏界面设计

## 📞 联系支持

如有问题或建议，请通过以下方式联系：
- 提交 GitHub Issue
- 发送邮件至项目维护者
- 在项目Wiki中查看更多信息

---

享受您的麻将游戏时光！🀄️