---
name: gakuen-idolmaster-ui-art
description: 按《学园偶像大师（学マス）》官网美术与游戏实机画面的视觉语言设计偶像主题美术/视觉：品牌橙 #F39800/#FF7600 点缀、IBM Plex Sans JP 字体、斜切按钮造型、暖奶油舞台调、墨绿氛围层、暖粉点缀。当需要复刻/延续学园偶像大师的配色、字体、装饰、舞台氛围、角色素材视觉规范，或从参考站提取美术 token 与实机配色取证时使用。
---

# Gakuen Idolmaster 美术设计

把《学园偶像大师》的舞台感（温暖、高能量、偶像应援）落到视觉/美术上。只讲**美术与视觉**：配色、字体、装饰、氛围、素材。

## 美术身份（5 条铁律）

1. **品牌橙只做点缀**：`#F39800`/`#FF7600` 用于 CTA、徽标、焦点、强调；大面积底色保持白/奶油，禁止大片橙。
2. **斜切是签名造型**：主视觉按钮用对角斜切 `border-radius: 0 43.89px 0 43.89px`（官网特征），别处慎用。
3. **墨绿只做氛围层**：实机舞台绿 `#407040` 只以低透明度渐变/纹理出现，禁止大面积纯绿。
4. **暖粉做点缀与选中**：`#F0C0C0`/`#C07070` 用于选中底、徽标、装饰高光。
5. **字体统一 IBM Plex Sans JP**：显示/正文同一家族，系统字体兜底。

## 参考基准（美术）

- 官网美术页：`https://gakuen.idolmaster-official.jp/`（`/idol/` 角色、`/media/` 素材）
- 实机画面：`/introduction/`、`/system/`（游戏内 UI 截图）
- 本地素材库：`D:\cliStart\mas-sth\assets\`（icon / wallpaper / loading / header）
- 已提取证据：`references/gakuen-branding.json`、`references/evidence-game-ui.md`

## 工作流

1. **提取**：对官网跑 `extract-design-system` 或 firecrawl branding 抓美术 token（色/字体/圆角）。
2. **取证**：下载实机截图做像素主导色统计（方法见 `references/evidence-game-ui.md`）。
3. **合成**：按 `references/art-tokens.md` 组织成 primitive → semantic 色板 + 装饰 token。
4. **应用**：按 `references/art-directives.md` 的舞台氛围做法与素材规范落地。
5. **自查**：对照 `references/art-directives.md` 的视觉铁律清单检查。

## 索引

- `references/art-tokens.md` — 色板 / 字体 / 装饰形状与纹理 token（做视觉必读）
- `references/art-directives.md` — 舞台氛围做法 / 装饰元素 / 素材命名与使用规范（落地必读）
- `references/evidence-game-ui.md` — 实机配色取证数据与取色方法
- `references/source-references.md` — 美术素材来源与提取命令
- `examples/fan-lounge-application.md` — 学园通信粉丝页**视觉落地**样板（token→视觉映射）
- `references/gakuen-branding.json` — firecrawl 官网原始 branding 数据
