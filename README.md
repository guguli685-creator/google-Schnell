# Google Schnell · Google 账号快捷中心

> 把所有 Google 账号相关的功能，装进一个箱子，打开就能用。
> Put everything you need for your Google account in one box — open it and go.

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://guguli685-creator.github.io/google-Schnell/)
[![HTML](https://img.shields.io/badge/HTML-Single%20Page-orange)](./index.html)

**在线体验 Live Demo:** https://guguli685-creator.github.io/google-Schnell/ 

**备用 Backup:** http://schnell.ccwu.cc/

**语言 Language:** [中文](#-中文) · [English](#-english)

---

## 🇨🇳 中文

### 这是什么？

一个纯前端、单页面的 Google 账号快捷中心。不用装应用、不用注册账号，打开 `index.html` 就能用。

它把平时最常用、但最难找的 9 个 Google 账号设置入口收在一起，再加上多账号切换、搜索、导入导出，让你在不同账号、不同地区之间快速跳转。

### ✨ 功能清单

| 功能 | 说明 |
|---|---|
| 🚀 一键直达 | 9 个默认快捷入口，点击卡片直接打开对应页面 |
| 👥 多账号切换 | 保存多个账号槽位，按 `authuser` 序号切换，不用反复退出登录 |
| 🔗 会话校验跳板 | 跳转前经 `accounts.google.com/ServiceLogin?passive=true` 同步跨子域登录态，可开关 |
| 🔍 搜索 | 按名称或网址关键词快速找到快捷入口 |
| ➕ 自定义卡片 | 新增、编辑、删除快捷入口，自定义名称、链接和图标 |
| 📦 导入 / 导出预设 | 把全部网页导出为 `.zco` 预设文件，也可一键导入，支持追加合并或覆盖导入 |
| 📦 内置预设 | `presets/` 里的预设随网页自动载入，刷新后无需重新导入 |
| 🎨 外观主题 | 浅色 / 深色 / 跟随系统 |
| 🌫️ 渐进式模糊 | 顶部模糊强度：关闭 / 柔和 / 标准 / 强效，支持减弱动态偏好 |
| 🌐 四种语言 | 中文 / English / 日本語 / 한국어，界面内即时切换，语言卡片可长按拖动排序 |

### 默认的 9 个快捷入口

| 入口 | 目标 |
|---|---|
| 确认账号当前的国家或地区 | Google 服务条款 |
| 修改账号当前的国家或地区 | 国家 / 地区关联表单 |
| 谷歌个人首页 | Google 账号首页 |
| 语言设置 | 账号语言设置 |
| 设备管理 | 已登录设备活动 |
| 更改密码 | 登录选项 · 密码 |
| 更改辅助邮箱 | 账号安全设置 |
| 更改手机号 | 救援电话设置 |
| 身份验证器 | 两步验证 · 身份验证器 |

### 📦 内置预设（自动载入）

仓库里有个 `presets/` 文件夹，专门放预设文件。网页打开时会自动从同目录载入这些预设，刷新后也不用重新导入；只会追加本地还没有的链接，不会覆盖你自己的快捷入口。

| 预设 | 内容 |
|---|---|
| 余宣灵 | Google 账号管理常用入口合集：查看归属地、修改国家/地区、密码、辅助邮箱、手机号、身份验证器、通行密钥、付款中心与账号恢复等 15 个链接，一站式管理账号安全与资料 |

想再加预设：把 `.zco` 文件放进 `presets/`，再在 `presets/index.json` 里加一行（文件名、名称、介绍），下次打开网页就自动载入。

### 🖥️ 怎么用

1. 打开 https://guguli685-creator.github.io/google-Schnell/ ，或本地双击打开 `index.html`
2. 先在浏览器里登录你的 Google 账号（点「在浏览器中登录新 Google 账号」）
3. 在「多账号切换」里添加账号槽位，例如 `0` 或 `1`，起个显示名，点「添加并激活」
4. 回到首页，点任意卡片，就会带着当前账号直接打开对应页面

### ⚡ 瘦身版说明

仓库里的当前版本是性能瘦身版：

- Tailwind 由 CDN 运行时编译改为预编译的最小静态 CSS，首屏更快、离线也能打开
- 去掉 Google Fonts，改用系统字体栈
- 只内联中文语言包，英文 / 日文 / 韩文拆到 `lang/`，切换语言时才按需加载
- 顶部渐进模糊由 6 层减为 3 层

### 🔒 安全与隐私

- **不存密码、不存 Token、不读 Cookie。** 页面只在本地保存显示名和 `authuser` 序号，登录态本身一直留在浏览器里。
- 头像只允许 Google 头像域名（`*.googleusercontent.com`），其他链接一律丢弃。
- `.zco` 预设只做安全的 JSON 解析，不执行其中的代码。
- 不会把你的账号信息上传到任何服务器。

### 📁 文件结构

```text
.
├── index.html          # 主页面（瘦身版，中文内联）
├── lang/
│   ├── en.js           # 英文语言包，按需加载
│   ├── ja.js           # 日文语言包，按需加载
│   └── ko.js           # 韩文语言包，按需加载
├── presets/
│   ├── index.json        # 内置预设清单
│   └── yu-xuanling.zco  # 预设：余宣灵（15 个账号管理入口）
└── README.md
```

> 注意：`index.html` 和 `lang/` 要保持相对位置，单独只拷 `index.html` 时，切换到英文 / 日文 / 韩文会加载不到语言包，中文不受影响。

---

## 🇬🇧 English

### What is this?

A pure front-end, single-page quick hub for your Google account. No install, no sign-up — just open `index.html`.

It collects the 9 Google account settings pages you use most but can never find, plus multi-account switching, search, and import / export, so you can jump between accounts and regions quickly.

### ✨ Features

| Feature | Description |
|---|---|
| 🚀 One-tap shortcuts | 9 default shortcuts, tap a card to open the matching page |
| 👥 Multi-account switching | Save multiple account slots and switch by `authuser` index, no repeated sign-outs |
| 🔗 Session bridge | Syncs cross-subdomain session via `accounts.google.com/ServiceLogin?passive=true` before opening, can be toggled off |
| 🔍 Search | Find a shortcut by name or URL keyword |
| ➕ Custom cards | Add, edit, and delete shortcuts with custom names, URLs, and icons |
| 📦 Import / export presets | Export all links as a `.zco` preset, or import one — append & merge, or replace all |
| 📦 Built-in presets | Presets in `presets/` auto-load with the page — no re-import after refresh |
| 🎨 Themes | Light / Dark / Follow system |
| 🌫️ Progressive blur | Top blur strength: Off / Soft / Standard / Strong, respects reduced-motion |
| 🌐 4 languages | 中文 / English / 日本語 / 한국어, switch instantly in the app, reorder language cards by long-press drag |

### The 9 default shortcuts

| Shortcut | Destination |
|---|---|
| Confirm your account's country / region | Google Terms |
| Change your account's country / region | Country association form |
| Google account home | Google Account home |
| Language settings | Account language |
| Device management | Signed-in device activity |
| Change password | Sign-in options · Password |
| Change recovery email | Account security |
| Change phone number | Rescue phone |
| Authenticator | 2-Step Verification · Authenticator |

### 📦 Built-in presets (auto-loaded)

The repo has a `presets/` folder for preset files. The page auto-loads them from the same directory on startup, so they survive refreshes with no manual re-import. Only links you don't already have are added — your own shortcuts are never overwritten.

| Preset | Contents |
|---|---|
| 余宣灵 | Google account management shortcuts: account region, country, password, recovery email, phone, authenticator, passkeys, payments and account recovery — 15 links for managing your account in one place. |

To add another preset: drop the `.zco` file into `presets/` and add one entry (file, name, description) to `presets/index.json`. It auto-loads on the next page open.

### 🖥️ How to use

1. Open https://guguli685-creator.github.io/google-Schnell/ , or double-click `index.html` locally
2. Sign in to your Google account in the browser first (use “Sign in to a new Google Account in browser”)
3. In multi-account switching, add an account slot, e.g. `0` or `1`, give it a display name, and tap “Add & Activate”
4. Go back home and tap any card — it opens the matching page with the active account

### ⚡ Slim build notes

The version in this repo is the slim build:

- Tailwind moved from the CDN runtime compiler to precompiled minimal static CSS — faster first paint, works offline
- Google Fonts removed, system font stack instead
- Only the Chinese pack is inlined; English / Japanese / Korean live in `lang/` and load on demand
- Top progressive blur reduced from 6 layers to 3

### 🔒 Security & privacy

- **No passwords, no tokens, no cookies are stored or read.** The page only keeps a display name and an `authuser` index in local storage; the login session itself stays in your browser.
- Avatars are only allowed from Google's avatar domain (`*.googleusercontent.com`); all other URLs are dropped.
- `.zco` presets are parsed as safe JSON only — no code inside them is executed.
- Nothing about your account is uploaded anywhere.

### 📁 File structure

```text
.
├── index.html          # Main page (slim build, Chinese inlined)
├── lang/
│   ├── en.js           # English pack, loaded on demand
│   ├── ja.js           # Japanese pack, loaded on demand
│   └── ko.js           # Korean pack, loaded on demand
├── presets/
│   ├── index.json        # Built-in preset manifest
│   └── yu-xuanling.zco  # Preset: 余宣灵 (15 account management links)
└── README.md
```

> Keep `index.html` and `lang/` together. If you copy `index.html` alone, Chinese still works, but switching to English / Japanese / Korean will not find the language packs.
