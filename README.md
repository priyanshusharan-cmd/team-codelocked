<div align="center">

<a href="https://priyanshusharan-cmd.github.io/team-codelocked/">
  <img src=".github/assets/banner.svg" alt="TeamCodeLocked — the tech club of BMS College of Engineering, Bengaluru" width="100%">
</a>

<br>

**The official website of TeamCodeLocked, the tech club of BMS College of Engineering, Bengaluru.**

Escape rooms, mystery hunts, coding contests and the people who run them, laid out like a case file.

<br>

[![Live site](https://img.shields.io/badge/live-teamcodelocked-4fd1db?style=for-the-badge&labelColor=0a1322)](https://priyanshusharan-cmd.github.io/team-codelocked/)
[![Deploy](https://img.shields.io/github/actions/workflow/status/priyanshusharan-cmd/team-codelocked/deploy.yml?branch=main&style=for-the-badge&label=deploy&labelColor=0a1322)](https://github.com/priyanshusharan-cmd/team-codelocked/actions/workflows/deploy.yml)
[![Astro](https://img.shields.io/badge/built_with-Astro-e9582b?style=for-the-badge&logo=astro&logoColor=white&labelColor=0a1322)](https://astro.build)
[![License: MIT](https://img.shields.io/badge/license-MIT-f2f4f8?style=for-the-badge&labelColor=0a1322)](LICENSE)

[**Visit the site**](https://priyanshusharan-cmd.github.io/team-codelocked/) ·
[Events](https://priyanshusharan-cmd.github.io/team-codelocked/events/) ·
[Team](https://priyanshusharan-cmd.github.io/team-codelocked/team/) ·
[BitByBit](https://bitbybit-9h8e.vercel.app/) ·
[Instagram](https://www.instagram.com/teamcodelocked/)

</div>

<br>

## 🗂️ What's inside

| Page | What it does |
|------|--------------|
| **Home** | Hero with the Utsav 2026 group photo, hover-to-expand cards for events, BitByBit and the team, and a strip of past events. |
| **Events** | Every event as a coloured case folder: The Last Block, Mind Snap and The Challenge Room, each with its own page. |
| **Team** | The 2026–27 committee with a team filter, plus a pop-up with the full organising and volunteering crews. |
| **Join** | The crews you can apply to, and whether applications are open. |
| **Contact** | Email, Instagram and LinkedIn as tear-off slips you can copy with a tap. |

## ✨ Highlights

- **Case-file design.** Navy folders, paper-clipped photos, typed labels and redacted headings, built from a small set of design tokens.
- **Motion with restraint.** Scroll-driven entrances, cards that widen on hover and a filter that slides people in and out. All of it respects `prefers-reduced-motion`.
- **Fast by default.** A static Astro site with no client framework: plain HTML, CSS and a little TypeScript.
- **Works everywhere.** Keyboard and screen-reader friendly, and laid out for phones as well as desktops.
- **Easy to update.** Events, people and links all live in one data file.

## 🛠️ Built with

<p>
  <img src="https://img.shields.io/badge/Astro-0a1322?style=flat-square&logo=astro&logoColor=e9582b" alt="Astro">
  <img src="https://img.shields.io/badge/TypeScript-0a1322?style=flat-square&logo=typescript&logoColor=4fd1db" alt="TypeScript">
  <img src="https://img.shields.io/badge/CSS-0a1322?style=flat-square&logo=css&logoColor=4fd1db" alt="CSS">
  <img src="https://img.shields.io/badge/GitHub_Pages-0a1322?style=flat-square&logo=github&logoColor=white" alt="GitHub Pages">
  <img src="https://img.shields.io/badge/GitHub_Actions-0a1322?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

## 🚀 Run it locally

You need Node.js 22 or newer.

```bash
git clone https://github.com/priyanshusharan-cmd/team-codelocked.git
cd team-codelocked
npm install
npm run dev
```

Then open <http://localhost:4321>.

| Command | What it does |
|---------|--------------|
| `npm run dev` | Starts the local dev server with live reload |
| `npm run build` | Builds the production site into `dist/` |
| `npm run preview` | Serves the built site to check it before deploying |

## ✏️ Updating the content

Most changes don't need any code. Edit **`src/data/site.ts`**:

- **Events:** title, date, poster, colour and details for each case folder
- **Team:** names, roles, emails and photos for the committee and crews
- **Links:** email, Instagram, LinkedIn, BitByBit, and whether applications are open

Photos go in `public/images/team/` and posters in `public/images/events/`. WebP works best.

The [website manual](docs/USER_MANUAL.md) explains it step by step: adding events, updating the team, preparing photos, publishing, and handing over to the next team.

## 📁 Project structure

```text
team-codelocked/
├── public/
│   ├── brand/          # logo, paperclip, paper grain
│   └── images/         # event posters and team photos
├── src/
│   ├── components/     # Folder, CaseFolder, PersonFile, TeamBoard, Footer …
│   ├── data/site.ts    # all the content: events, people, links
│   ├── layouts/        # the base page layout
│   ├── pages/          # home, events, team, join, contact
│   └── styles/         # design tokens, base styles, motion
└── .github/workflows/  # build and deploy to GitHub Pages
```

## 🌐 Deployment

Every push to `main` builds the site with GitHub Actions and publishes it to GitHub Pages at **[priyanshusharan-cmd.github.io/team-codelocked](https://priyanshusharan-cmd.github.io/team-codelocked/)**.

## 👥 Made by

<table>
  <tr>
    <td align="center"><a href="https://github.com/priyanshusharan-cmd"><img src="https://github.com/priyanshusharan-cmd.png?size=120" width="80" alt=""><br><b>Priyanshu Sharan</b></a></td>
    <td align="center"><a href="https://github.com/Abhishek1835"><img src="https://github.com/Abhishek1835.png?size=120" width="80" alt=""><br><b>Abhishek</b></a></td>
    <td align="center"><a href="https://github.com/Styleads"><img src="https://github.com/Styleads.png?size=120" width="80" alt=""><br><b>U Kruthik</b></a></td>
  </tr>
</table>

Designed and built for TeamCodeLocked, BMSCE.

## 📄 License

Released under the [MIT License](LICENSE). See also the [privacy policy](docs/PRIVACY_POLICY.md) and the [terms](docs/TERMS_AND_CONDITIONS.md).

<div align="center">
<br>
<sub>TeamCodeLocked · BMS College of Engineering · Basavanagudi, Bengaluru</sub>
</div>
