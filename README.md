# 千白的小站 · 怪物猎人崛起：曙光百科子站

独立的怪物猎人百科子站仓库（独立于主站 `lingsheqianbai.github.io`、帖子站 `lingsheqianbai.githubimages.io`）。

## 位置与地址

| 项 | 值 |
| --- | --- |
| 本地目录 | `A:\DeepSeekOffice\websites\sites\mhr\`（独立 git 仓库） |
| 规划 GitHub 仓库 | `lingsheqianbai/mhr`（**尚未在 GitHub 创建**，需千白拍板后建仓） |
| 规划线上地址 | `https://lingsheqianbai.github.io/mhr/`（GitHub Pages，main 分支根目录发布） |
| 本地预览 | `http://localhost:8770/`（或在仓库根 `python -m http.server 8770`） |

## 目录结构

- `index.html` — 百科主页（主站顶栏 + 左侧 ribbon 外壳 + 百科切角卡片 + 右侧详情抽屉）
- `data/MHR/tasks.json` — 怪猎收集数据（**子站自有副本**，与主站解耦；初始拷自主站，后续增补数据只改这一份）
- `data/games.json` — 子站顶部 hero 基础信息
- `data/version.json` — 子站独立版本号（初始 `0.1.0`，与主站版本计数无关）
- `common.css` / `theme.css` / `theme.js` / `player.js` — 外壳样式、深浅色主题（06:00–18:00 浅色，其余深色，点击记忆）、背景音乐播放器
- `ZQKNNY-Medium-2.woff2` / `images/` / `music/` — 子站自带字体、背景图/唱片封面、音乐资源（换到 `/mhr/` 子路径下全部自包含）

## 维护约定

1. **外壳**（顶栏 + 左侧 ribbon）保持与主站一致；ribbon 上的主页/动态/项目/帖子等导航链接指向主站完整线上地址（与帖子站一致）。
2. **只改内部内容区**：改版式改 `index.html` 内的 `mhr` 渲染分支与 `mhr-wiki` CSS 块。
3. **不动主站**：主站 `mhr.html` 维持原状；等子站上线验收后，再由千白决定是否把主站项目页怪猎卡片链接改指 `/mhr/`。
4. **数据互补**：详情抽屉已预留前置条件（`require`）、报酬（`note` 的 `报酬：…` 或 `reward`/`rewards`）、说明（`note`/`desc`）、委托人（`client`/`giver`）、目标（`goal`/`goals`）、chips、解锁（`unlocks`）与视频链接（`url`）槽位。后续补数据时只往 `data/MHR/tasks.json` 填字段即可，页面自动显示。

_创建：2026-12-25 · 临02（主从模式：临主刀、千白定设计）_
