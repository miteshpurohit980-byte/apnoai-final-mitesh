# mitesh_builds — business website

Final project for the ApnoAI Web Development track (December 2026 cohort): a complete, real-business website built from the ApnoAI professional starter template.

**Live:** deployed on Vercel (link in the submission)

## The client

`mitesh_builds` — a one-person web and AI service for small businesses, run by Miteshkumar Purohit in Kalyan, Maharashtra. It sells four things: Website Starter, Website Fix, WhatsApp Assistant and AI Receptionist. The site has to do the same job its own customers' sites do: explain the offer in ten seconds and make it easy to start a conversation.

## What's on the page

- **Navbar** — brand lockup (`mitesh_builds` with a small "Websites & AI helpers" line), section links, dark-mode toggle.
- **Hero** — one line of positioning, one supporting line, two calls to action (see services, email).
- **Services** — four cards, each with an inline SVG icon and a concrete description of the deliverable.
- **How it works** — three numbered steps: the call, a demo in three days, launch and handover.
- **About** — who builds it, where, how long a build takes, and what the client owns at the end.
- **Contact** — email, Fiverr profile, working hours and location.
- **Footer** — business contact line plus the ApnoAI credit line.

## Build notes

- Single `index.html`, no build step, no framework. Inline CSS with custom properties, so the whole palette changes from six variables.
- **Mobile-first**: grid sections collapse to a single column under 760px, nav wraps instead of hiding behind a hamburger, tap targets stay at 38px+.
- **Dark mode (the bonus feature)**: the toggle flips a `data-theme` attribute on `<html>`, all colours come from CSS variables, and the choice is saved in `localStorage` so it survives a reload.
- Respects `prefers-reduced-motion`; every animation is decorative and can be switched off.
- No stock photos of people and no invented testimonials: for a real business, fake reviews would be the first thing a visitor distrusts. Icons and layout carry the page instead.

## Design choices

- Blue brand (`#1d4ed8`) with a navy ink: reads as a technical service, not a lifestyle brand.
- One accent colour, generous whitespace, no gradients except the hero.
- Every claim on the page is something the business can actually do today.

## Run it

Open `index.html` in a browser, or visit the live URL. No dependencies, no install.

## Credit

Crafted by **Miteshkumar Purohit** · ApnoAI Web Development Intern, December 2026 · [apnoai.com](https://apnoai.com)
