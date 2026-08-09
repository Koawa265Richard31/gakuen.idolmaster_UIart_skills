# 实机配色取证：证据与取色方法

主导色来自官网实机画面图片的像素统计（12px 步长采样 + 16 级量化去噪）。

## 取证结果

| 素材 | 路径 | 主导色（占比） |
| --- | --- | --- |
| 游戏介绍实机图 PC | `gakuen.idolmaster-official.jp/assets/img/top/intro/pic_1_pc.png` | 墨绿 `#407040` 系 45%，黑 5%，白 3% |
| 游戏介绍实机图 移动 | `.../top/intro/pic_1.png` | 墨绿 `#407040` 系 49% |
| MV 主视觉 | `.../top/mv/mv_img.png` | 暖橙 `#F0A070` 系 30%+（黄昏舞台） |
| 角色立绘（咲季） | `.../footer/chara/saki/chara.png` | 墨绿底 63% + 暖粉 `#F0C0C0`/玫红 `#C07070` |

## 结论

- 品牌橙 `#F39800/#FF7600` 与 MV 暖橙同色系 → 主色选择正确。
- 墨绿 `#407040` 是实机舞台/教室背景 → 只用于低透明度氛围层/空状态。
- 暖粉/玫红是角色主题色 → 用于选中底、徽标、点缀。

## 取色方法（复现）

1. 下载官网实机图，或直接取 `D:\cliStart\mas-sth\assets\` 内素材。
2. PNG 解码需支持调色板索引色（color type 3，读 PLTE/tRNS）。
3. 采样步长 12px、RGB 按 16 量化去噪，`Counter.most_common(8)` 取占比。

## 注意

- firecrawl 官网 branding 的 `fontSizes` 是解析噪声（6.25px），不要使用。
- 官网截图类抓取若返回文本文件（非 PNG），按 URL 下载原始图再取色。
