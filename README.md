# Siteflys: Automation Studio Website, Portfolio and Products

**The Siteflys website: automation, bots, apps and websites for businesses. It includes a portfolio, a desktop-tools showcase, product pages, and a live "numbers of the day" page that turns official data into plain language.**

🌐 Live: [siteflys.com](https://siteflys.com/) · 🇮🇱 [עברית](README.he.md)

> This repository is a **showcase**: screenshots and a written walkthrough. The source code is private.

---

## Stack / Layers

| Layer | What it does | Built with |
|---|---|---|
| Front end | Hand-built static Hebrew (RTL) site, mobile-first, with an accessibility panel and reduced-motion support | HTML, CSS, vanilla JavaScript |
| Forms | The contact form posts to an automation workflow | n8n |
| Live data | A small edge worker collects official figures (exchange rates, interest, CPI, regulated prices) into one JSON feed | Cloudflare Worker |
| Product pages | A landing page for each product: Tiyuk, PickCarely, Yesodi Plus, the savings page and DutyFreeks | Static pages per brand |
| SEO | Sitemap, canonical URLs, Open Graph tags, a single canonical host | Static files + server rules |
| QA | Desktop and mobile screenshots, layout checks and unit tests before every release | Headless Chrome, Node test runner |

## Features

- **Home page:** "manual work → automatic" with a before/after flow, the main services, and one consistent "Products by Siteflys" section: a featured product card plus one tile per product.
- **Services:** business automation, bots and n8n, apps, websites and landing pages.
- **Desktop tools showcase:** six Windows office tools (document intake, import/export organizing, tracking and control, reports, data transfer between systems, automation and bots), shown with demo data.
- **Portfolio:** every card follows one format: work type, design style, the features it really has, and the message ("simple for the visitor, a strong engine behind it").
- **Numbers of the day (savings page):** official exchange rates, Bank of Israel interest, CPI, regulated basic-goods prices and mortgage rates. There is a scrolling "what changed" ticker, a rotating banner built only from real changes, and a plain-language explanation on hover. Next to it is a Chrome extension that shows a similar, cheaper product while shopping (coming soon).
- **Tiyuk product page:** a secure document organizer and scanner for Android. Documents are kept on the phone only, with biometric lock, search inside the text, an accountant summary, translation and read-aloud.
- **Accessibility:** text size, high contrast, link highlighting and a "stop motion" mode on every page.

## Walkthrough

### 1. Home
![Home](docs/images/01-home.webp)
*"Turning manual work into automatic work." The main message, with a floating shortcut to the TOOLS site.*

### 2. Before / after
![Before and after flow](docs/images/02-home-flow.webp)
*What a task looks like today, by hand, and after automation.*

### 3. Products by Siteflys
![Products by Siteflys](docs/images/11-products.webp)
*One consistent section for all products: the newest one featured (Tiyuk), and a tile for each of the others.*

### 4. Services
![Services](docs/images/03-services.webp)
*Four directions with one goal: less manual work.*

### 5. Desktop tools showcase
![Tools showcase](docs/images/04-tools-showcase.webp)
*Six Windows tools, shown with demo data. Here, document intake sorts incoming files into folders and gives them consistent names.*

### 6. Portfolio
![Portfolio](docs/images/05-portfolio.webp)
*One card format for every work: type, design style, real features and a link.*

### 7. Numbers of the day
![Numbers of the day](docs/images/06-savings-numbers.webp)
*Official figures in floating cards, a "what changed" ticker, and the source and update time on every card.*

### 8. Tiyuk product page
![Tiyuk](docs/images/07-tiyuk.webp)
*"All your documents. Locked. Only on your phone."*

### 9. Security first
![Tiyuk security section](docs/images/08-tiyuk-security.webp)
*Security comes first: stored only on the device, biometric lock and vault, optional encrypted backup, hidden from screenshots.*

### 10. Mobile
| Home | Numbers of the day |
|---|---|
| ![Home on mobile](docs/images/09-home-mobile.webp) | ![Savings on mobile](docs/images/10-savings-mobile.webp) |

## Architecture

```mermaid
flowchart LR
    V[Visitor] --> S[Static site<br/>HTML · CSS · JS]
    S -- contact form --> N[n8n workflow]
    S -- numbers of the day --> W[Cloudflare Worker<br/>civic.json]
    W --> O[(Official sources:<br/>Bank of Israel, CBS,<br/>Ministry of Economy)]
    S --> P[Product pages<br/>Tiyuk · PickCarely · Yesodi Plus · DutyFreeks]
```

## Privacy & Security

- No phone number or chat link on the site. Contact is by email or the form only.
- The numbers page shows general information from official sources, not advice. Every card names its source and update time.
- The savings page and each app have their own privacy policy and, where relevant, an affiliate disclosure.
- No source code, keys, IPs or internal identifiers are published in this repository.

## Links

- Website: https://siteflys.com/
- Portfolio: https://siteflys.com/portfolio.html
- Numbers of the day: https://siteflys.com/hisachon/
- Tiyuk: https://siteflys.com/tiyuk/
- Contact: siteflys@gmail.com

---

Built with Claude Code.
