# 美术素材来源与提取命令

## 官方站点（美术/品牌基准）

- 首页：`https://gakuen.idolmaster-official.jp/`
- 角色视觉：`/idol/`
- 实机画面：`/introduction/`、`/system/`
- 素材下载：`/media/`（fankit distribution）
- 常用官方素材 URL（首页 HTML 内可挖）：
  - `assets/img/common/logo_text_or.svg`（橙字 logo）
  - `assets/img/common/logo_color_w.png`（白字 logo）
  - `assets/img/common/knob.svg`（旋钮）
  - `assets/img/top/mv/mv_img.png`（MV 主视觉）
  - `assets/img/top/intro/pic_1_pc.png`（实机画面）

## 本地素材库

`D:\cliStart\mas-sth\assets\`
- `distribution/icon/` — 21 个中文标注头像（`1` 后缀 = Halloween）
- `distribution/wallpaper/` — 12 张 Halloween 壁纸
- `distribution/wallpaper_sena/` — 咲季壁纸（PC/SP）
- `distribution/header/` — header_A-I.jpg 横幅
- `loading/` — bg_pc.png / bg.png 舞台纹样
- `data/img/shuki/` — 咲季纪念 frame

## 提取命令

### extract-design-system（本机已装）

```bash
npx playwright install chromium   # 首次
npx extract-design-system <url>
```

### firecrawl-website-design-clone（本机已装，需 FIRECRAWL_API_KEY）

```bash
firecrawl scrape "https://gakuen.idolmaster-official.jp/" --format branding,images -o gakuen-branding.json --pretty
```

### 素材下载注意

- 官网素材直下即可；GameKee 系图片 CDN 有 WAF（无 Referer 返回 567），下载必须带：
  `curl -H "Referer: https://www.gamekee.com/" -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126" <url>`
