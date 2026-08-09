# 视觉落地样板：学园通信粉丝页（纯美术向）

生产已上线页面的**视觉层**映射样板。只讲美术：配色、字体、装饰、背景层次、加载视觉。

## 页面视觉层次（从底到上）

```
舞台氛围层（radial 橙光 + 暖色渐变，全页）
├─ 纹理层（loading/bg_pc.png，opacity .16，26s 慢漂移）
│   └─ 壁纸层（sena-wallpaper-pc.png，右侧 44vw，opacity .1，mask 向左渐隐）
├─ 侧栏（奶油底 .rail + 暖粉渐变「今日练习」卡 + knob.svg）
└─ 对话卡（白底气泡 + 暖粉选中 + 斜切发送按钮）
```

## token → 视觉映射

| 语义 token | 视觉用途 |
| --- | --- |
| `#FF7600` accent | 发送按钮底、eyebrow 小标签、焦点环、激活态橙条 |
| `#F39800` brand | 头像呼吸环、徽标 |
| `#FFF7EC` rail | 侧栏底 |
| `#F0C0C0` blush | hover/选中底、今日练习卡渐变 |
| `#407040` stage | 页面顶部氛围渐变（低透明度） |
| `0 43.89px 0 43.89px` | 发送按钮斜切造型 |
| IBM Plex Sans JP | 全站字体（Google Fonts + 兜底栈） |

## 装饰用法

- **Loading**：橙字 logo `logo_text_or.svg` + 随机角色头像呼吸环（品牌橙描边）+ 三点脉冲，720ms 后淡出。
- **头像**：按 `distribution/icon/*` 中文名文件一一对应；`1` 后缀为 Halloween 变体；加载失败切 logo 兜底。
- **旋钮** `knob.svg`：右上角装饰，0.12 透明度，42s 旋转。

## 视觉铁律落地检查

- [x] 底色白/奶油，橙只做 CTA/徽标/焦点
- [x] 墨绿仅出现在顶部氛围渐变（低透明度）
- [x] 斜切只在发送按钮
- [x] 字体 IBM Plex Sans JP + 系统兜底
- [x] 动效尊重 prefers-reduced-motion
