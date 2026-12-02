<div align="center">

# FISH-DOCK-Web

<p>
  <a href="README.md"><b>简体中文</b></a> · <a href="README.en.md">English</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Status-Archived%20%7C%20%E5%B7%B2%E5%BD%92%E6%A1%A3-6e7681?style=flat-square" alt="Status: Archived" />
  <img src="https://img.shields.io/badge/Next.js-Static%20Export-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js Static Export" />
  <img src="https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 18+" />
</p>

<p><b>FISH Dock 官网展示页（Next.js 静态产物）</b><br/>
<a href="https://github.com/Fish-under-sea/FISH-Dock">FISH Dock</a> 的可离线运行官网展示页，含 Three.js 3D 灵动岛与七章节滚动叙事。</p>

</div>

> [!WARNING]
> **维护状态：已归档（Archived）** — 本项目已停止维护并设为只读归档，代码与文档仅作历史参考。核心主力项目请见 [Fish-under-sea 主页](https://github.com/Fish-under-sea)。

---

## 🖼️ 页面预览与结构

页面基于 [pyisland.com](https://pyisland.com/) 官网模板改造，保留滚动叙事结构、3D 灵动岛与视觉样式，内容替换为 FISH Dock（Windows AI 桌面宿主，一切皆插件）：

![首屏预览](screenshots/hero.png)

滚动叙事共七个章节，由滚轮驱动切换：

| 章节 | 内容 |
| :--- | :--- |
| **Hero** | 品牌标题、标语「一切皆插件，桌面岛与模型工作台，统一收进 Dock」与双入口按钮 |
| **核心功能** | 桌面岛、模型工作台、插件中心、外观工具链、工作区、安装更新 |
| **官方插件** | 飞书通知、Clash 代理、Magpie 网关、OFM 本地模型（含版本号与状态） |
| **快速开始** | 完整安装、开发构建、插件安装、数据与备份四类命令 |
| **贡献者** | FISH、Chensy、梧桐星痕、Jassdingk、咕咕咕（来自两个仓库的贡献记录） |
| **下载** | FISH Dock `v1.2.3` 与四个官方插件 `v2.0.0`（宿主提供直链与镜像下载） |
| **页脚** | 版权与备案占位 |

---

## 🚀 本地运行与部署

### 本地运行（需 Node.js 18+，零依赖）

```powershell
node serve.mjs          # 默认 http://127.0.0.1:8080/
node serve.mjs 8081     # 指定自定义端口
```

`serve.mjs` 为零依赖原生 HTTP 静态服务器，内置正确 MIME 类型映射、路径穿越防护与 `no-store` 缓存策略。

### 静态部署

仓库根目录即为完整静态站点，可直接发布至 **GitHub Pages**（`main` 分支根目录）或任意静态托管（Nginx / Vercel / Cloudflare Pages）。由于资源引用为绝对路径（`/_next/...`、`/avatar/...`），需部署在域名根路径而非子目录。

---

## 📁 目录结构与技术栈

```text
FISH-DOCK-Web/
├── index.html          首页（Next.js SSR 静态产物）
├── serve.mjs           零依赖本地静态服务器
├── _next/static/       2 个 CSS 样式表与 Next.js 运行时 / 页面 chunks
├── avatar/             本地化贡献者头像
├── screenshots/        README 预览截图
├── fonts/fonts.css     本地字体回退样式（Inter → Segoe UI → system-ui）
├── island_w.svg        站点图标
├── favicon.ico / gabatb.png
└── tools/              抓取、文案替换与验证脚本（mirror / retheme1~4 / shot2 / verify-links）
```

- **页面产物**：Next.js App Router 静态导出（React 19、Three.js 3D 灵动岛、Tailwind 与 CSS Modules）。
- **内容与版本**：记录宿主 `v1.2.3`（`FISH-Dock-Setup-1.2.3.exe`）与四款官方插件 `v2.0.0`（`feishu/clash/magpie/ofm.fish-plugin`）；原模板版本查询 API 已禁用，直接使用卡片内资产链接。
- **历史更新方式**：无原始 Next.js 工程源码，通过 `tools/` 下的 `mirror.mjs` 与 `retheme.mjs` → `retheme4.mjs` 对构建产物进行文本替换（改动前备份至未入库的 `tools/backup/`）。

---

## 📜 版权与致谢

- 页面模板、布局、样式与原始素材版权归 [Pyisland 官网](https://pyisland.com/) 团队所有。
- FISH Dock 文案、插件信息、贡献者资料与链接归 [Fish-under-sea](https://github.com/Fish-under-sea) 项目所有。
- 本仓库仅用于 FISH Dock 项目历史展示与学习参考，不用于商业用途。
