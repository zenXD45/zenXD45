<div align="center">
  <img src="assets/header.svg" alt="zenXD45 — personal sequencer panel" width="100%" />
</div>

<div align="center">

<a href="https://portfolio.mparag838.workers.dev"><img src="https://img.shields.io/badge/portfolio-15181c?style=flat-square&amp;logo=cloudflare&amp;logoColor=f2952e&amp;labelColor=15181c" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/parag-manwal"><img src="https://img.shields.io/badge/linkedin-15181c?style=flat-square&amp;logo=linkedin&amp;logoColor=f2952e&amp;labelColor=15181c" alt="LinkedIn" /></a>
<a href="mailto:mparag838@gmail.com"><img src="https://img.shields.io/badge/email-15181c?style=flat-square&amp;logo=gmail&amp;logoColor=f2952e&amp;labelColor=15181c" alt="Email" /></a>
<a href="https://github.com/zenXD45"><img src="https://img.shields.io/badge/github-15181c?style=flat-square&amp;logo=github&amp;logoColor=f2952e&amp;labelColor=15181c" alt="GitHub" /></a>

</div>

Full-stack developer in Dehradun, India. I build the parts of a product that are easy to get wrong — **writes that race each other**, **messages that have to be encrypted before they touch the network**, a Linux desktop you actually live in. BCA 2026, mostly React and Node.

## Stack

<p>
  <b>Languages</b><br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts%2Cjs%2Cpython%2Clua%2Cc&amp;theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=ts%2Cjs%2Cpython%2Clua%2Cc&amp;theme=light" />
    <img src="https://skillicons.dev/icons?i=ts%2Cjs%2Cpython%2Clua%2Cc&amp;theme=light" alt="TypeScript, JavaScript, Python, Lua, C" />
  </picture>
</p>

<p>
  <b>Web</b><br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=react%2Cnextjs%2Ctailwind%2Cvite%2Chtml%2Ccss%2Cnodejs%2Cexpress&amp;theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=react%2Cnextjs%2Ctailwind%2Cvite%2Chtml%2Ccss%2Cnodejs%2Cexpress&amp;theme=light" />
    <img src="https://skillicons.dev/icons?i=react%2Cnextjs%2Ctailwind%2Cvite%2Chtml%2Ccss%2Cnodejs%2Cexpress&amp;theme=light" alt="React, Next.js, Tailwind, Vite, HTML, CSS, Node.js, Express" />
  </picture>
</p>

<p>
  <b>Data</b><br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=mongodb%2Cpostgres%2Csupabase%2Cfirebase&amp;theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=mongodb%2Cpostgres%2Csupabase%2Cfirebase&amp;theme=light" />
    <img src="https://skillicons.dev/icons?i=mongodb%2Cpostgres%2Csupabase%2Cfirebase&amp;theme=light" alt="MongoDB, PostgreSQL, Supabase, Firebase" />
  </picture>
</p>

<p>
  <b>System</b><br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=docker%2Cpodman%2Caws%2Cgit%2Cgithub%2Cpostman%2Clinux%2Carch%2Cbash%2Cneovim&amp;theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=docker%2Cpodman%2Caws%2Cgit%2Cgithub%2Cpostman%2Clinux%2Carch%2Cbash%2Cneovim&amp;theme=light" />
    <img src="https://skillicons.dev/icons?i=docker%2Cpodman%2Caws%2Cgit%2Cgithub%2Cpostman%2Clinux%2Carch%2Cbash%2Cneovim&amp;theme=light" alt="Docker, Podman, AWS, Git, GitHub, Postman, Linux, Arch, Bash, Neovim" />
  </picture>
</p>

Also in the toolbag: `Socket.io` `Web Crypto` `IndexedDB` `Capacitor` `Quickshell / QML` `REST` `CI/CD`

## Experience

**Web Developer Intern** — Him Village E-Prahari NGO (HVEP)  
`Oct 2025 — Nov 2025`

Built and maintained the organisation's web assets for its digital presence and community outreach, and worked with the internal team on frontend and backend fixes. Reworked page layouts, visuals and user flows behind their sustainability and **Waste-to-Wonder** initiatives.

**BCA, Computer Science** — Swami Rama Himalayan University  
`2023 — 2026`

## Selected work

### FlowBoard — a collaborative Kanban that stays in sync

`React 19` `Vite` `Express 5` `MongoDB` `Socket.io` `dnd-kit`
[Source](https://github.com/zenXD45/flowboard) · [Live](https://flowboard-nine-cyan.vercel.app)

HTTP handles reads, acknowledged socket commands handle every mutation. Optimistic card moves are checked server-side against ordering versions, so a stale drag gets rejected instead of quietly corrupting the board. Owners, members and viewers each get their own permissions; comments, assignments, due dates and live presence all sync across every open tab.

### Cipher — chat the server can't read

`React` `Node` `MongoDB` `Socket.io` `Web Crypto` `IndexedDB`
[Source](https://github.com/zenXD45/cipher)

AES-256-GCM messages are sealed in the browser, content keys are wrapped with RSA-OAEP, and private keys never leave IndexedDB. The server relays ciphertext it has no way to open; JWT auth, delivery and read receipts ride over Socket.io.

### ZenShell — a Hyprland desktop written in QML

`QML` `Quickshell` `Arch Linux` `★ 8`
[Source](https://github.com/zenXD45/zenshell)

Dynamic island, dock, spotlight search and fifteen generated themes, drawn entirely in QML on Quickshell. It is my daily driver, so it gets fixed the moment something annoys me.

<img src="assets/desktop.jpg" alt="ZenShell on Hyprland with the dynamic island, theme switcher and dock" width="100%" />

<details>
<summary><b>Everything else</b></summary>

<br />

| Project | What it is |
| --- | --- |
| **[ats-reviewer](https://github.com/zenXD45/ats-reviewer)** | ATS resume checker and builder that scores a resume on its own engine · [live](https://ats-reviewer.vercel.app) |
| **[HFP](https://github.com/zenXD45/HFP)** | Full-stack heart-failure risk prediction on a Random Forest model · [live](https://hfp-ten.vercel.app) |
| **[touch-grass](https://github.com/zenXD45/touch-grass)** | Gardenwise — offline-first garden planner for Hacktoberfest: frost dates, weekly checklist, in-browser assistant |
| **[indian-taste](https://github.com/zenXD45/indian-taste)** | Marketing site for a family restaurant and homestay in Uttarakhand — Next.js 16, Tailwind v4, Motion |
| **[scroll-hero-animation](https://github.com/zenXD45/scroll-hero-animation)** | Scroll-driven car hero — GSAP ScrollTrigger and Lenis |
| **[walker-gif-picker](https://github.com/zenXD45/walker-gif-picker)** | Walky Gifs — a native GIF picker inside the Walker launcher for Hyprland and Sway |
| **[Ani_backend](https://github.com/zenXD45/Ani_backend)** | Anime scraping API with multiple providers, containerised with Docker |
| **[chat-app](https://github.com/zenXD45/chat-app)** | Earlier MERN chat build — the seed for Cipher |
| **[frontend-assessment](https://github.com/zenXD45/frontend-assessment)** | Next.js + MUI + Zustand assessment against DummyJSON, with NextAuth credentials |
| **[avenly-bakehouse](https://github.com/zenXD45/avenly-bakehouse)** | Bakery brand site built with Vite |
| **[Zen-Shell](https://github.com/zenXD45/Zen-Shell)** | The earlier glassmorphic Hyprland shell — dynamic island, dock, spotlight, desktop widgets |
| **[portfolio](https://github.com/zenXD45/portfolio)** | This profile's site · [live](https://parag-portfolio-red.vercel.app) |

</details>

<div align="center">

<br />

Reach me at [mparag838@gmail.com](mailto:mparag838@gmail.com) — or find me on [LinkedIn](https://www.linkedin.com/in/parag-manwal).

<img src="https://komarev.com/ghpvc/?username=zenXD45&amp;label=views&amp;color=15181c&amp;style=flat-square" alt="Profile views" />

</div>
