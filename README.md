# 🎮 坦克大战 (Tank Battle)

经典坦克大战游戏的 HTML/JavaScript 实现，灵感来源于红白机（FC）上的《Battle City》。

## 在线试玩

直接打开 `index.html` 即可在浏览器中游玩！

## 操作方式

| 按键 | 功能 |
|------|------|
| ↑ ↓ ← → | 移动坦克 |
| W A S D | 移动坦克 |
| Space | 射击 |
| P | 暂停/继续 |

## 游戏特色

- 🧱 **砖墙** — 子弹可以摧毁
- ⛓️ **钢铁墙** — 子弹无法摧毁
- 🦅 **基地（老鹰）** — 保护你的基地！
- 🤖 **AI 敌人** — 智能寻路，自动攻击
- 🎯 **关卡系统** — 3个不同难度的关卡
- 💥 **音效系统** — Web Audio API 生成
- 🏆 **计分 & 生命** — 经典街机玩法

## 技术栈

- 纯 HTML5 + CSS3 + JavaScript
- Canvas 2D 渲染
- Web Audio API 音效
- 无任何外部依赖

## 本地运行

```bash
# 直接用浏览器打开
open index.html

# 或使用 Python 启动本地服务器
python -m http.server 8000
# 访问 http://localhost:8000
```

## 许可证

MIT
