<div align="center">

# FISH-DOCK-Web

<p>
  <a href="README.md">简体中文</a> · <a href="README.en.md"><b>English</b></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Status-Archived%20%7C%20%E5%B7%B2%E5%BD%92%E6%A1%A3-6e7681?style=flat-square" alt="Status: Archived" />
  <img src="https://img.shields.io/badge/Next.js-Static%20Export-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js Static Export" />
  <img src="https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 18+" />
</p>

<p><b>FISH Dock Showcase Website (Next.js Static Export)</b><br/>
Offline-capable showcase site for <a href="https://github.com/Fish-under-sea/FISH-Dock">FISH Dock</a>, featuring a Three.js 3D Dynamic Island and seven-chapter scroll narrative.</p>

</div>

> [!WARNING]
> **Maintenance Status: Archived** — This repository is archived and read-only for historical reference. For flagship projects, visit [Fish-under-sea](https://github.com/Fish-under-sea).

---

## 🖼️ Preview & Page Sections

Adapted from the [pyisland.com](https://pyisland.com/) website template, preserving its scroll-driven storytelling, 3D Dynamic Island, and styling while replacing all content for FISH Dock (Windows AI desktop host — everything is a plugin):

![Hero Preview](screenshots/hero.png)

Seven wheel-driven sections:

| Section | Contents |
| :--- | :--- |
| **Hero** | Brand title, tagline, and dual action buttons |
| **Core Features** | Desktop Island, Model Workbench, Plugin Center, Appearance Toolchain, Workspaces, Install & Update |
| **Official Plugins** | Feishu Notify, Clash Proxy, Magpie Gateway, OFM Local Models (with versions and status) |
| **Quick Start** | Commands for full install, dev build, plugin install, and data/backup |
| **Contributors** | FISH, Chensy, 梧桐星痕, Jassdingk, 咕咕咕 |
| **Downloads** | FISH Dock `v1.2.3` and four official plugins `v2.0.0` (direct & mirror links) |
| **Footer** | Copyright & placeholder notices |

---

## 🚀 Local Preview & Deployment

### Local Server (Node.js 18+, zero dependencies)

```powershell
node serve.mjs          # http://127.0.0.1:8080/
node serve.mjs 8081     # custom port
```

`serve.mjs` is a zero-dependency Node.js static file server with MIME mapping, path-traversal protection, and `no-store` headers.

### Static Hosting

The repository root can be published directly via **GitHub Pages** (`main` branch root) or any static host (Nginx, Vercel, Cloudflare Pages). Because assets use root-relative paths (`/_next/...`, `/avatar/...`), deploy at the domain root rather than a subpath.

---

## 📁 Structure & Stack

```text
FISH-DOCK-Web/
├── index.html          Landing page (Next.js SSR static output)
├── serve.mjs           Zero-dependency local static server
├── _next/static/       2 CSS bundles + Next.js runtime/page chunks
├── avatar/             Localized contributor avatars
├── screenshots/        README screenshots
├── fonts/fonts.css     Local font fallback stub (Inter → Segoe UI → system-ui)
├── island_w.svg        Site icon
├── favicon.ico / gabatb.png
└── tools/              Mirror, retheme (retheme1~4), CDP screenshot & link-verification scripts
```

- **Frontend bundle**: Next.js App Router static export (React 19, Three.js 3D Dynamic Island, Tailwind & CSS Modules).
- **Release assets**: Targets FISH Dock `v1.2.3` (`FISH-Dock-Setup-1.2.3.exe`) and four `v2.0.0` official plugins (`feishu/clash/magpie/ofm.fish-plugin`). Legacy upstream version-check API calls are disabled so cards link directly to release assets.
- **Historical update workflow**: Since this repo stores built static output rather than the Next.js source project, updates were applied via `tools/mirror.mjs` and `tools/retheme.mjs` → `retheme4.mjs` (backing up originals to gitignored `tools/backup/`).

---

## 📜 Credits & Notice

- Page template, layout, styles, and original visual assets belong to the [Pyisland](https://pyisland.com/) team.
- FISH Dock copy, plugin metadata, contributor credits, and links belong to [Fish-under-sea](https://github.com/Fish-under-sea).
- Provided strictly for non-commercial showcase and historical reference.
