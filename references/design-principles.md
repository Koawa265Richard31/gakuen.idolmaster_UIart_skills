# 美术规范：舞台氛围 / 装饰元素 / 素材规范

## 舞台氛围做法（页面视觉层次，从底到上）

1. **底色**：白/暖奶油（`--paper`/`--rail`），禁止大面积纯橙或纯绿。
2. **氛围层**：顶部暖橙径向光晕 `radial-gradient(120% 60% at 50% 0%, rgba(243,152,0,.14), transparent 62%)` + 暖色线性渐变。
3. **纹理层**：官网纹样 `loading/bg_pc.png`（PC）/`loading/bg.png`（移动）做背景重复，透明度 ≤ 0.16，可 26s 慢速漂移（`prefers-reduced-motion` 时禁用）。
4. **舞台壁纸层**：`sena-wallpaper-pc.png` 等右侧局部出现，透明度 ~0.1，`mask-image` 向左渐隐，移动端隐藏。
5. **装饰件**：`knob.svg` 旋钮放角落，~0.12 透明度，42s 缓慢旋转。

## 装饰元素清单

| 素材 | 文件 | 用法 |
| --- | --- | --- |
| Logo（橙字版） | `logo_text_or.svg` | 加载页/加载动画主视觉 |
| Logo（白字版） | `logo_color_w.png`（官网） | 深色底时用 |
| 旋钮 | `knob.svg` | 舞台角落装饰 |
| 舞台纹样 | `loading/bg_pc.png` / `bg.png` | 背景纹理 |
| 壁纸 | `wallpaper/*`（sena / halloween） | 舞台层/空状态背景 |
| 头像图标 | `distribution/icon/*` | 角色头像（见命名规范） |
| 头部图 | `distribution/header/header_A-I.jpg` | 横幅/顶部视觉 |

## 素材命名规范（角色头像）

- 文件名即角色中文名：`花海咲季.png`、`月村手毬.png`……
- **`1` 后缀 = Halloween 版本**：`花海咲季halloween.png`、`月村手毬1.png`……
- 名字含空格的保留原样（`篠泽 广.png`、`紫云 清夏.png`），代码按文件名一一映射，**禁止用字母序号猜测人物**。
- 代码里名字必须与图片一致，避免「头像和名字对不上」。

## 视觉铁律（自查清单）

- [ ] 品牌橙只出现在 CTA/徽标/强调，底色白/奶油
- [ ] 墨绿只做低透明度氛围层
- [ ] 斜切造型只在主 CTA 使用
- [ ] 字体统一 IBM Plex Sans JP（有兜底栈）
- [ ] 装饰件（旋钮/纹样/壁纸）透明度克制，不干扰正文可读
- [ ] 所有动效尊重 `prefers-reduced-motion`
