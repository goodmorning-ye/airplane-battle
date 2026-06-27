# 🛩️ 飞机大战 (Airplane Battle)

一个纯 HTML5 Canvas 制作的经典飞机大战射击游戏。无需任何依赖，直接在浏览器中打开即可游玩！

## 🎮 游戏特性

- **多波敌人**：每波敌人数量递增，难度逐渐提升
- **Boss 战**：每 5 波会出现一个大型 Boss 敌人
- **多种敌机**：普通型、快速型、坦克型（高血量）、射击型
- **道具系统**：
  - 🛡️ 护盾 (S) - 抵挡一次伤害
  - ⚡ 速射 (R) - 短时间内射速翻倍
  - 🔱 散射 (W) - 短时间内多方向射击
  - ❤️ 生命 (＋) - 增加一条命
  - 💣 炸弹 (B) - 清除所有屏幕上的敌人
- **连击系统**：连续击杀获得分数倍率加成
- **音效**：使用 Web Audio API 生成的游戏音效
- **高分记录**：自动保存最高分到本地存储
- **多种操作方式**：键盘、鼠标、触屏

## 🕹️ 操作方式

| 操作方式 | 移动 | 射击 |
|---------|------|------|
| ⌨️ 键盘 | 方向键 / WASD | 空格键 |
| 🖱️ 鼠标 | 鼠标移动 | 点击并按住 |
| 📱 触屏 | 手指拖动 | 自动射击 |

- 按 **P 键** 暂停/继续游戏

## 🚀 快速开始

1. 克隆仓库：
```bash
git clone https://github.com/YOUR_USERNAME/airplane-battle.git
```

2. 用浏览器打开 `index.html` 即可开始游戏！

或者直接访问 GitHub Pages：`https://YOUR_USERNAME.github.io/airplane-battle/`

## 🛠️ 技术栈

- HTML5 Canvas
- 纯原生 JavaScript（无第三方库）
- Web Audio API（音效）
- localStorage（高分存储）

## 📄 许可证

MIT License
