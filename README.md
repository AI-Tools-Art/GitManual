# Git Cheatsheet (GitManual)

交互式 Git 命令速查手册，按命令影响的区域（stash / workspace / index / local repository / upstream repository）可视化分类，支持多语言切换，纯静态部署于 GitHub Pages。

An interactive visual Git Cheatsheet categorizing commands by the areas they affect (stash, workspace, index, local repository, upstream repository), deployed as a pure static site on GitHub Pages.

---

## 中文

**在线访问：** https://ai-tools-art.github.io/GitManual/

### 功能特点

- **区域可视化**：点击不同区域（`stash`、`workspace`、`index`、`local repository`、`upstream repository`）高亮对应的 Git 命令与流向。
- **多语言支持**：内置英文、简体中文、繁体中文、德语、西班牙语、法语、意大利语、韩语、葡萄牙语、俄语、越南语等 11 种界面语言。
- **纯静态离线运行**：零构建步骤，全部字体、脚本与翻译文件本地托管。

### 本地预览

```bash
python3 -m http.server 8000
```

浏览器打开 `http://localhost:8000/` 即可访问。

### 鸣谢与许可

- 原作可视化交互来自 Andrew Peterson / NDP Software（[ndpsoftware.com](https://ndpsoftware.com/)）。
- 本仓库采用 [MIT License](./LICENSE)。

---

## English

**Live:** https://ai-tools-art.github.io/GitManual/

### Features

- **Visual Command Map**: Select any Git area (`stash`, `workspace`, `index`, `local repository`, `upstream repository`) to inspect commands and data flow across areas.
- **Multilingual UI**: Includes 11 languages (`en`, `zh-cn`, `zh-tw`, `de`, `es`, `fr`, `it`, `ko`, `pt`, `ru`, `vi`).
- **Pure Static & Self-Hosted**: Zero build step; all styles, scripts, fonts, and locale JSON files are self-hosted.

### Run Locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/` in your browser.

### Credits & License

- Original interactive visualization by Andrew Peterson, NDP Software ([ndpsoftware.com](https://ndpsoftware.com/)).
- Licensed under the [MIT License](./LICENSE).
