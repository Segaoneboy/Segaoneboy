<h1 align="center">Sergey Peressypkin</h1>

<p align="center">
  <b>Fullstack developer</b> — React · Next.js · TypeScript · Node.js · PostgreSQL
</p>

<p align="center">
  <a href="https://segaoneboy.github.io/sergeyPeressypkin/"><img alt="Portfolio" src="https://img.shields.io/badge/portfolio-live-111?style=flat-square"></a>
  <a href="https://t.me/sega_oneboy"><img alt="Telegram" src="https://img.shields.io/badge/telegram-@sega__oneboy-26A5E4?style=flat-square&logo=telegram&logoColor=white"></a>
  <a href="mailto:peresypkinwork@gmail.com"><img alt="Email" src="https://img.shields.io/badge/email-peresypkinwork@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white"></a>
  <img alt="Open to work" src="https://img.shields.io/badge/open_to-freelance_%26_remote_jobs-2ea44f?style=flat-square">
  <img alt="Timezone" src="https://img.shields.io/badge/timezone-UTC%2B7-informational?style=flat-square">
</p>

I build web products end to end: the interface on React/Next.js and the API, database and auth behind it
on Node.js and PostgreSQL. Not "frontend plus a bit of backend" — I've shipped both halves of the same
product, with tests, CI and deploys.

Every project below has a live demo you can open without registering.

---

## Selected work

### SolV — RWA voucher infrastructure on Solana

<img src="assets/solv.png" width="780" alt="SolV landing page" />

Programmable vouchers, tickets and service credits as on-chain assets: an Anchor program plus a Next.js
client, built for the Solana national hackathon.

- **On-chain:** Rust + Anchor — a PDA per voucher, an escrow vault, and atomic burn-to-redeem that
  prevents double spending; Anchor/TS integration tests
- **Client:** Next.js + `@solana/web3.js`, Privy embedded wallets (email/Google login, no seed phrase)
- **Process:** GitHub Actions on every push, CI green, program deployed to devnet, documented
  architecture and roadmap

[Live demo](https://solv-taupe.vercel.app) · [Code](https://github.com/Segaoneboy/SolV)

---

### Cllario — AI platform for personal development plans

A fullstack product: employees take an assessment, Gemini turns the answers into an adaptive
development plan, and the dashboard shows it back per role.

- **API:** Express 5, Prisma, PostgreSQL — JWT access/refresh tokens in httpOnly cookies, bcrypt,
  Gemini integration, plan versions stored as structured JSON
- **Frontend:** Next.js App Router, Tailwind CSS, TanStack Query, Zustand, react-hook-form,
  role-aware dashboards (employee / team lead / HR) and an admin area
- **Also:** the browser talks to the API through a Next route proxy (no CORS, no tokens in JS),
  Jest + React Testing Library on the client

[Live demo](https://cllario-front.vercel.app) · [Frontend](https://github.com/Segaoneboy/cllario-front) · [API](https://github.com/Segaoneboy/cllario-back)

---

### Runforge — dashboard for AI agent runs

<img src="assets/runforge.png" width="780" alt="Runforge runs dashboard" />

An operations screen where filters, search and sorting live in the URL, so an filtered view can be
shared as a link. Details drawer with terminal-style logs, keyboard navigation, and all four UI states
handled on purpose: loading, empty, error, filled.

- **Stack:** React 19, TypeScript, Vite, Tailwind CSS v4
- **Tested:** 6 integration scenarios in Vitest + React Testing Library
- **Repository:** private — the live demo is public

[Live demo](https://runforge-ochre.vercel.app) · Code available on request

---

## More

**DashLyt** — analytics dashboards for project teams. Team of two, I was team lead and backend:
access/refresh auth, RBAC, analytics endpoints, Chart.js.
[Code](https://github.com/Segaoneboy/dashlyt-frontend)

**Noteboard** — fullstack notes app: Express API with JWT refresh tokens, page-based pagination and
image upload to Supabase Storage, Next.js client with infinite scroll.
[Code](https://github.com/Segaoneboy/noteboard) · [API](https://github.com/Segaoneboy/noteboard-server)

---

## Stack

**Frontend** — TypeScript, React 19, Next.js (App Router), Tailwind CSS, Framer Motion, Zustand,
TanStack Query, Vite
**Backend** — Node.js, Express 5, Prisma, PostgreSQL, MongoDB, JWT (access/refresh), REST, WebSocket
**Testing & quality** — Vitest, React Testing Library, Jest, Postman, ESLint, conventional commits
**DevOps** — Git, GitHub Actions, Docker, Vercel, Linux
**Also** — Solana (Anchor, Rust, `@solana/web3.js`), Privy, Supabase, Figma

---

## How I work

- **Fixed scope, fixed price.** I estimate after reading the task, not on the first message.
- **Tests where they pay off.** Business logic and critical flows get tests; I don't chase 100% coverage.
- **Small commits, visible progress.** You follow the work in the history, not only at the end.
- **Shipped means deployed.** Live URL, README, `.env.example` and a short walkthrough.

---

## Education

**Novosibirsk State Technical University (NSTU)** — Computer Science and Engineering, 2025–2029
Track: trusted system and application software.

---

## Contact

- Email — **peresypkinwork@gmail.com**
- Telegram — [@sega_oneboy](https://t.me/sega_oneboy)
- Portfolio — [segaoneboy.github.io/sergeyPeressypkin](https://segaoneboy.github.io/sergeyPeressypkin/)
- LinkedIn — [sergey-peressypkin](https://www.linkedin.com/in/sergey-peressypkin-97b0332b4)

<sub>Русский — родной · English — B1, активно практикую · Открыт к фриланс-задачам и удалённой работе, UTC+7</sub>

<details>
<summary>По-русски</summary>

Fullstack-разработчик. Делаю веб-продукты целиком: интерфейс на React и Next.js, серверную часть
на Node.js, базу на PostgreSQL. Из последнего — платформа с генерацией планов через Gemini
(Express + Prisma + JWT + Next.js) и dApp на Solana с программой на Anchor.

Работаю так: фиксирую объём и цену после уточнения задачи, показываю прогресс каждые 1–2 дня,
сдаю с деплоем, README и `.env.example`. Гарантия 14 дней на свои ошибки.

Пишите в Telegram — отвечаю в течение дня.

</details>
