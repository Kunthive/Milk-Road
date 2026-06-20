# 🥛 Milk Road — Free Crypto Research Reports

> A free, searchable archive of 126+ Milk Road Pro crypto research reports, built with Next.js.

Milk Road is a static content site that makes a library of 126+ in-depth crypto research reports freely accessible. Each report is authored in Markdown and rendered as its own page, with category tagging, full-text search and filtering in the archive, related-report suggestions, bookmarking, an RSS feed, and a bold neo-brutalist dark UI. The site is statically generated from the Markdown files in `newsletters/`, so there is no backend or database.

**Live demo:** https://milk-road.vercel.app

## ✨ Features

- **126+ research reports** sourced from Markdown files and rendered as individual report pages.
- **Archive with search & filtering** — browse and search the full library by title and category.
- **Automatic categorisation** — reports are tagged (DeFi, NFTs, Layer 2, Tokenomics, Market Analysis, Solana, Ethereum, Bitcoin, Staking, Gaming, AI, DePIN, Stablecoins, Real World Assets) by keyword matching in `lib/categories.ts`.
- **Related reports** suggestions on each report page.
- **Bookmarking** of reports for quick return.
- **Table of contents** generated for long reports.
- **Dark mode** toggle with a neo-brutalist visual style.
- **Share buttons** and a **scroll-to-top** control.
- **SEO built in** — generated `sitemap.xml`, `robots.txt`, RSS feed (`/rss.xml`), Open Graph image, and PWA manifest.

## 🛠️ Tech Stack

- **Next.js 14** (App Router) — static site generation
- **React 18** + **TypeScript**
- **Tailwind CSS 3** for styling
- **react-markdown** + **remark-gfm** — Markdown rendering with GitHub-flavoured Markdown
- **gray-matter** — front-matter parsing for report metadata
- **Vercel** for deployment

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm (or your preferred package manager)

### Installation

```bash
git clone git@github.com:Kunthive/Milk-Road.git
cd Milk-Road
npm install
```

### Running locally

```bash
npm run dev      # start the dev server at http://localhost:3000
```

### Building for production

```bash
npm run build    # produce an optimized production build
npm start        # serve the production build
npm run lint     # run Next.js lint
```

## 📁 Project Structure

```
.
├── app/                      # Next.js App Router
│   ├── page.tsx              # Home page
│   ├── archive/              # Searchable report archive
│   ├── report/[slug]/        # Individual report pages (dynamic route)
│   ├── contact/              # Contact page
│   ├── intent/               # Intent page
│   ├── rss.xml/              # RSS feed route
│   ├── sitemap.ts            # Generated sitemap
│   ├── robots.ts             # Generated robots.txt
│   ├── manifest.ts           # PWA manifest
│   └── opengraph-image.tsx   # OG image
├── components/               # UI components (search, dark-mode toggle,
│                             #   bookmarks, TOC, share, markdown content, …)
├── lib/                      # Markdown loading, categories, related reports, SEO
├── newsletters/              # 126+ report source files (Markdown)
├── next.config.js
└── tailwind.config.ts
```

## 📄 License

Public domain / open source — research content is provided free for all.

---

Built by [Kunthive](https://kunthive.in)
