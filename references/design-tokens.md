# 美术 Token（primitive → semantic + 装饰 token）

来源：`references/gakuen-branding.json`（firecrawl，置信度 0.875）+ 实机像素取证（`evidence-game-ui.md`）+ 推断值（标注 inferred）。

## 色板 Primitive

| 变量 | 值 | 来源/用途 |
| --- | --- | --- |
| `--pr-orange-500` | `#F39800` | 官网 primary：品牌主色（徽标/强调） |
| `--pr-orange-600` | `#FF7600` | 官网 accent/link：CTA/焦点/链接 |
| `--pr-ink` | `#000000` | 官网 textPrimary：标题/正文 |
| `--pr-paper` | `#FFFFFF` | 官网背景 |
| `--pr-green-700` | `#407040` | 实机舞台绿（取证，只做低透明氛围层） |
| `--pr-pink-300` | `#F0C0C0` | 角色立绘暖粉（取证，选中底/点缀） |
| `--pr-pink-500` | `#C07070` | 角色立绘玫红（取证，装饰高光） |
| `--pr-cream` | `#FFF7EC` | 暖奶油底/侧栏（inferred，承载舞台氛围） |
| `--pr-neutral-600` | `#6E6E73` | 次要文字（inferred） |
| `--pr-line` | `#E8E9EB` | 分隔线/边框（inferred） |

## 色板 Semantic（视觉用途）

```css
--brand:  var(--pr-orange-500); /* 徽标/强调/激活 */
--accent: var(--pr-orange-600); /* CTA/链接/焦点环 */
--ink:    var(--pr-ink);        /* 标题/正文 */
--muted:  var(--pr-neutral-600);/* 元信息/辅助 */
--paper:  var(--pr-paper);      /* 页面/卡片底 */
--rail:   var(--pr-cream);      /* 侧栏/导航底 */
--stage:  var(--pr-green-700);  /* 舞台氛围层（低透明度） */
--blush:  var(--pr-pink-300);   /* 选中底/装饰 */
--line:   var(--pr-line);       /* 描边 */
```

## 装饰形状/纹理 Token

| Token | 值 | 用途 |
| --- | --- | --- |
| 斜切按钮 | `0 43.89px 0 43.89px` | 主 CTA 造型签名（官网特征） |
| 旋钮装饰 | `knob.svg` | 舞台角落装饰，可缓慢旋转 |
| 舞台纹样 | `loading/bg_pc.png`、`loading/bg.png` | 背景重复纹理（低透明度 + 慢漂移） |
| 壁纸层 | `wallpaper/sena-wallpaper-pc.png` 等 | 右侧/局部舞台层（10% 透明度 + 渐隐遮罩） |
| 光晕/渐变 | `radial-gradient` 橙光 + 暖色线性渐变 | 页面氛围底 |

## 字体

- 显示/标题 + 正文：**IBM Plex Sans JP**（官网字体），系统栈兜底 `-apple-system, "Segoe UI", "PingFang SC", sans-serif`。
- 字号参考：14px 正文 / 12px 元信息 / 24px 页头；小写标签字距 0.12em，其余 0。
- 引入：Google Fonts link + `display=swap`；国内环境可自托管子集。

## 间距

- 4px 基数（官网 baseUnit）+ 8px 布局节奏（8/12/16/24/32）。
- 阴影低对比柔和 `0 10px 30px rgba(30,35,40,.06)`；焦点环橙 3px。
