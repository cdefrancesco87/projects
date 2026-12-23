<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
    <img src="logo.svg" alt="cdframes.it logo: the letters C and D inside two offset frames" width="140">
  </picture>
</p>

# cdframes.it — portfolio site for a photographer

**[cdframes.it](https://cdframes.it)** · Astro · Sanity · Cloudflare Workers · TypeScript · Tailwind CSS

A bilingual portfolio for Claudio De Francesco, an emerging photographer based in Pisa. It is built around a single goal: turn visitors into people who write to him. It runs entirely on free plans, the owner publishes new work without touching code, and no visitor data is stored anywhere.

## The brief

- **Three audiences, one page each:**
  - **People:** portraits and personal branding.
  - **Artists and artisans:** one story per project.
  - **Events:** reportage of events and nights out.
- **Fast to read.** A visitor should understand within seconds what he photographs and where, and always be one tap away from contacting him.
- **Simple to run.** The owner is a photographer, not a developer: publishing a project must be as simple as filling in a form.
- **Low running costs.** Free plans only, no servers to maintain.
- **Respect for privacy.** No tracking, no cookie banner, no copies of people's messages.
- **Italian and English,** with English addresses for the English pages.

## The solution

```
Sanity Studio ──publish──▶ Cloudflare Workers Builds (build + deploy) ◀── push to main (GitHub)
                                         │
                                         ▼
visitor ──▶ Cloudflare network (DNS, TLS, firewall)
              ├─ pages, images, fonts: static files, no code runs
              └─ contact form ──▶ Worker ──▶ Turnstile ──▶ Cloudflare Email Service ──▶ owner's inbox
```

**A static site, rebuilt on every publication.**
- Astro turns the content into plain HTML at build time.
- When the owner presses *Publish* in Sanity, a webhook starts a new build on Cloudflare. About two minutes later the site is updated.
- Visitors only ever download static files from Cloudflare's network.

**One small piece of server code.** The only code that runs on request is the contact form endpoint, a Cloudflare Worker. It:
- checks the request;
- verifies Cloudflare Turnstile;
- sends the owner a plain-text email through Cloudflare's own email service;
- forgets everything.

## Key decisions

| Decision | Why |
| --- | --- |
| **Astro, static output** | No server at request time: fast, free to host, almost nothing to attack. JavaScript only for the mobile menu, the lightbox and the form. No front-end framework shipped to visitors. |
| **Sanity, read only at build time** | A friendly editor for the owner. If Sanity is slow or down, visitors notice nothing. The plain client is enough, with no extra integration. |
| **Content validated during the build** | A project without photos or without alt text stops the build, and the live site stays as it was. A mistake in the editor can never break the site. |
| **Images and fonts served from the site itself** | Sizes and modern formats are made at build time, with metadata stripped. Browsers never contact third parties, which helps privacy and keeps the Content Security Policy strict. |
| **Cloudflare for everything else** | Hosting, DNS, TLS, firewall, bot protection and email sending in one free account. No mail provider and no API key to manage. |
| **Turnstile instead of reCAPTCHA** | Bot protection without tracking cookies, and usually without a puzzle. No cookie banner needed. |
| **Nothing stored** | Messages go straight to the owner's inbox. No database means nothing to breach and no personal data to manage. |
| **English only when complete** | A project appears on the English site only once every English text is filled in, so visitors never see half-translated pages. The editor warns the owner about what is missing. |

## Features

**For visitors**
- **Home, services, projects:** a home page, one page per service, and project pages with a story and a full-screen gallery (keyboard and swipe).
- **About, contact, privacy:** an about page, a contact page and a privacy notice, all in Italian and English.
- **Language switch:** every page links to the same page in the other language.
- **Contact form:**
  - it can arrive with the right service already selected;
  - dates are offered from tomorrow onwards;
  - required fields are clearly marked;
  - errors are shown in the visitor's language;
  - a confirmation dialog appears after sending.
- **No tracking:** no cookies of its own, no analytics, no ads.

**For the owner**
- **Bilingual editing:** an Italian and an English tab on every document in Sanity Studio.
- **Automatic rebuild** on every publication.
- **Ready-to-use emails:** the visitor is set as Reply-To, the requested date comes with a one-click "add to Google Calendar" link, and requests from the English site are flagged.
- **Tidy menus:** empty categories are hidden automatically.

## Security

Built on defence in depth, with independent layers that each stop common abuse on their own:

- **Edge:**
  - HTTPS only, modern TLS, HSTS;
  - firewall and rate limiting rules in front of the form endpoint.
- **Browser:**
  - a strict Content Security Policy, with no inline code and no third-party scripts except Turnstile on the contact page;
  - no framing by other sites, a strict referrer policy, and camera, microphone and location disabled.
- **Form endpoint:**
  - strict validation on the server, with only the expected fields and values accepted;
  - nothing that could alter an email's headers ever gets through;
  - server-side Turnstile verification that refuses whenever in doubt;
  - several independent anti-abuse measures and rate limits.
- **Email:**
  - fixed sender and recipient, plain text only;
  - SPF, DKIM and DMARC set to the strictest policy, so nobody can send mail pretending to be the domain.
- **Data:** nothing stored, nothing personal logged, error messages never repeat what was sent, secrets only in Cloudflare.
- **Verification:**
  - automated security tests cover injection attempts, malformed input, Turnstile failures, spoofed headers and rate limits;
  - each protection was disabled once on purpose to prove a test catches it;
  - the live configuration was checked from outside after deployment.

## Quality

- **Lighthouse (mobile, at launch):** 100 for performance, accessibility and best practices. LCP 1.1 s, CLS 0.
- **Accessibility:** WCAG 2.2 AA checked with axe on every page, in both languages, on desktop and on a small phone.
- **Tests:** 127 automated tests with Playwright, run on every push in GitHub Actions. They use fixture content, Turnstile test keys and simulated email, so no real data is ever involved.
- **Types:** TypeScript in strict mode across the site, the endpoint and the tests.

## Problems worth mentioning

- **"Required" images that were not.** The CMS accepted an image field with alt text but no uploaded file. The build caught it and stopped, as designed, but the owner only found out after publishing. A custom validation now blocks it in the editor, before publishing.
- **Test keys that behave differently.** Turnstile's test keys accept the same token twice, unlike the real service. Tests use a fake that behaves like Cloudflare, so the single-use rule is covered properly.
- **A leftover from the old registrar.** The domain still had an email policy from its previous provider, which sent reports to a third party. It was replaced with the strictest policy and reports collected by Cloudflare.
- **Tests that interfered with each other.** Adding the English pages pushed the number of form submissions in one run over the per-client rate limit on CI. Each test now runs as its own client, so the limit stays real and the tests stay independent.

## Stack

| Area | Tools |
| --- | --- |
| Site | Astro 7 (static), TypeScript 6 (strict), Tailwind CSS 4, self-hosted fonts |
| Content | Sanity (Studio on Sanity hosting, content read at build time) |
| Hosting and edge | Cloudflare Workers with static assets, Workers Builds, DNS, WAF, rate limiting |
| Form | Cloudflare Worker, Turnstile, Email Service |
| Quality | Playwright, axe-core, GitHub Actions |

## Status

Live since December 2026. The owner is replacing the sample projects with real work; search engine indexing will be switched on once that is done.
