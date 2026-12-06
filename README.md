<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo.svg">
  <img src="assets/logo-dark.svg" alt="Zero Index" width="380">
</picture>

### 💸 Free tools for every field.
**A hand-picked index of 1,400+ free and open-source tools. No paywalls. No upsells.**

<br>

![Tools](https://img.shields.io/badge/tools-1,400%2B-2d8cff?style=for-the-badge)
![Categories](https://img.shields.io/badge/categories-40%2B-6c5ce7?style=for-the-badge)
![Build step](https://img.shields.io/badge/build%20step-none-22c55e?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-f59e0b?style=for-the-badge)
![PRs welcome](https://img.shields.io/badge/PRs-welcome-ec4899?style=for-the-badge)

<br>

<img src="assets/social-preview.png" alt="Zero Index cover" width="780">

<br><br>

[✨ Features](#-features) · [📚 What's inside](#-whats-inside) · [🚀 Quick start](#-quick-start) · [🌐 Deploy](#-deploy-to-github-pages) · [🤝 Contribute](#-add-a-site) · [🙏 Credits](#-credits)

</div>

---

## 🤔 Why Zero Index?

Most "free tools" lists are full of products that give you a taste and then ask for your card.

**Zero Index does the opposite.** It collects lesser-known, open-source and public-interest tools that are genuinely free to use, from video editors and design apps to open data, privacy tools, learning sites and weather maps. One page, one search box, everything in reach.

> 🧭 *Don't search the whole internet for a free alternative. Search here first.*

---

## ✨ Features

| | |
|---|---|
| 🔎 **Instant search** | Matches names, descriptions, categories and domains. Type several words to narrow it down. |
| 🗂️ **40+ categories** | A scrolling sidebar with a sliding highlight. Every category has its own shareable link, like `#design-3d`. |
| 🌊 **Living background** | A flowing, colour-blending blue gradient that never sits still, drawn on a lightweight canvas. |
| 🫧 **Smooth motion** | Jelly-style card hover, scroll reveals, a scroll progress bar and springy transitions. |
| ♿ **Respects your settings** | Reduced-motion support and touch-friendly hover handling. |
| 📱 **Responsive** | Looks right on desktop, tablet and phone. |
| ⚡ **Zero dependencies** | One HTML file. No framework, no build step, no sign-up, no analytics. |

---

## 🖼️ Preview

<div align="center">

| 🏠 Home | 🧭 Browse | 🔍 Search |
| :---: | :---: | :---: |
| <img src="assets/screenshot-home.png" width="260"> | <img src="assets/screenshot-browse.png" width="260"> | <img src="assets/screenshot-search.png" width="260"> |

<img src="assets/screenshot-mobile.png" alt="Mobile view" width="240">

</div>

---

## 📚 What's inside

A few of the 40+ categories:

| | | |
|---|---|---|
| 🎨 **Design & 3D** | 🎬 **Video & Audio** | ✍️ **Writing & Notes** |
| 🎓 **Learning** | 🔬 **Science & Data** | 💰 **Money & Business** |
| 🔒 **Privacy & Security** | 🩺 **Health & Home** | 🧰 **Everyday Tools** |
| 🖼️ **Stock, Fonts & Icons** | 🎮 **Music & Games** | 👩‍💻 **Developer** |
| 🔌 **Free APIs** | 🌐 **Web Checks** | 🏠 **Self-Hosting** |
| 🗺️ **Maps & Travel** | 🚀 **Space & Astronomy** | 🛠️ **Engineering** |
| 🏛️ **Art & Museums** | 📜 **History & Culture** | 🗣️ **Languages** |
| 🍳 **Food & Cooking** | 🌱 **Gardening & Nature** | ⛅ **Weather & Earth** |
| 🚗 **Vehicles** | 💼 **Career & Jobs** | 📰 **News & Reading** |

...and more, from pixel art and 3D CAD to civic data, repair communities and a directory of the independent web.

---

## 🚀 Quick start

```bash
# clone
git clone https://github.com/<your-username>/zero-index.git
cd zero-index

# open it, that's it
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

No install. No build. Just open `index.html` in any modern browser.

> 💡 Fonts (Geist, Geist Mono, Unbounded) load from Google Fonts. Offline, the site falls back to your system fonts.

---

## 🌐 Deploy to GitHub Pages

1. 📤 Push the repo to GitHub.
2. ⚙️ Go to **Settings → Pages**.
3. 🌿 Under **Build and deployment**, choose **Deploy from a branch**, then pick `main` and `/ (root)`.
4. ✅ Save. Your site goes live at `https://<your-username>.github.io/<repo-name>/`.

🖼️ Then set `assets/social-preview.png` as the **Social preview** image under **Settings → General**.

---

## 🤝 Add a site

All entries live in one block inside `index.html`, in the `var D=` data string. Categories start with `# Name`, and every tool is one line:

```text
Name|domain.com/optional/path|F|Short description
```

| Field | Meaning |
|---|---|
| `F` | ✅ Free to use |
| `O` | 🔓 Open source |

**What qualifies**

- ✅ Free forever or open source
- ✅ No paid plan hiding behind it
- ✅ Legal to use and share
- ❌ No piracy, cracked software or freemium traps

Open a pull request, or use the **💡 Suggest a site** issue template. Full guide in [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 🎨 Design & tech

- 🧱 Plain **HTML, CSS and JavaScript**, in a single file
- 🔤 **Geist** and **Geist Mono** for the interface, **Unbounded** for the wordmark
- 🌌 Background drawn on a low-resolution **canvas** with drifting blobs and a film-grain overlay
- 🧲 Magnetic filter buttons, a sliding category indicator and a scroll-linked progress bar
- 🔗 Hash-based category links, with no router and no framework

---

## 🗺️ Ideas for later

- [ ] 🩺 Automatic dead-link checker
- [ ] ⌨️ Keyboard navigation across cards
- [ ] 🌍 More languages
- [ ] 🧩 Optional dark / light switch
- [ ] 📬 A "recently added" shelf

Have an idea? Open an issue. 💬

---

## 🙏 Credits

The list was assembled from public community lists and my own picks, including [free-for.dev](https://free-for.dev) and the [FMHY wiki](https://fmhy.net), with piracy and freemium products left out. Huge thanks to everyone who maintains those lists and to the creators of every tool in the index. 💙

Links and descriptions can go out of date. If you spot one, please open an issue.

---

## 📄 License

Code is released under the **[MIT License](LICENSE)**. Listed tools belong to their respective owners.

<div align="center">

<br>

### ⭐ If Zero Index saved you money, give it a star!

<sub>Built with care for everyone who likes good tools that cost nothing.</sub>

</div>
