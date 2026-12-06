<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo.svg">
    <img src="assets/logo-dark.svg" alt="Zero Index" width="360">
  </picture>
</p>

<p align="center"><b>Free tools for every field.</b><br>
A hand-picked index of 1,400+ free and open-source tools, with no paywalls and no upsells.</p>

<p align="center">
  <img src="assets/social-preview.png" alt="Zero Index cover" width="720">
</p>

## What it is

Zero Index is a single-page directory of tools, resources and references that are genuinely free to use. It covers design, video and audio, science and data, privacy, learning, maps, health, careers, developer tools, open data and much more.

The idea is simple: no big brands with a free plan that nudges you to upgrade. Mostly lesser-known, open-source and public-interest projects.

## Features

- 1,400+ entries in 40+ categories
- Instant search that matches names, descriptions, categories and domains
- Category sidebar with its own scrolling, plus shareable category links (`#design-3d`)
- Cards load 60 at a time, with a "Show more" button
- Animated background that flows and blends between blue tones
- Smooth hover, scroll and filter motion, with reduced-motion support
- No build step, no dependencies, one HTML file

## Screenshots

| Home | Browse | Search |
| --- | --- | --- |
| ![Home](assets/screenshot-home.png) | ![Browse](assets/screenshot-browse.png) | ![Search](assets/screenshot-search.png) |

<p align="center"><img src="assets/screenshot-mobile.png" alt="Mobile view" width="260"></p>

## Run it locally

Open `index.html` in any modern browser. That is all.

Fonts (Geist, Geist Mono and Unbounded) load from Google Fonts. Offline, the page falls back to your system fonts.

## Deploy to GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
4. Save. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

Set `assets/social-preview.png` as the repository social preview under **Settings → General → Social preview**.

## Add a site

All entries live in one block inside `index.html`, inside the `var D=` template string. A category starts with `# Category name`, and each entry is one line:

```
Name|domain.com/optional/path|F|Short description
```

`F` means free to use and `O` means open source. Keep descriptions short, and only add tools that are free without a paid plan hiding behind them. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits

The list was assembled from public lists and my own picks, including [free-for.dev](https://free-for.dev) and the [FMHY wiki](https://fmhy.net), with piracy and freemium products left out. Thank you to everyone who maintains those lists and to the creators of the tools listed here.

Descriptions and links can go out of date. If something is wrong, open an issue.

## License

Code is released under the [MIT License](LICENSE). Listed tools belong to their respective owners.
