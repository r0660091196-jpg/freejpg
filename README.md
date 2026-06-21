# YouTube Thumbnail Downloader

A production-ready Next.js 15 website for downloading YouTube video thumbnails in multiple resolutions.

## Tech Stack

- **Next.js 15** (App Router)
- **TypeScript**
- **Tailwind CSS**
- **SEO Optimized** (meta tags, JSON-LD, sitemap, robots.txt)
- **Google AdSense Ready** (placeholder ad components)

## Features

- 🎯 Extract thumbnails from any YouTube URL format
- 📐 5 resolution options: Max HD (1280×720), SD (640×480), HQ (480×360), MQ (320×180), Default (120×90)
- ⬇️ One-click download with proper filenames
- 🔗 Copy image URL to clipboard
- 📱 Fully responsive mobile-first design
- ⚡ Fast static generation for all pages
- 🔍 Full SEO with JSON-LD structured data

## Pages

- `/` — Home with thumbnail tool, features, how-to, FAQ, SEO content
- `/blog` — 10 blog posts about YouTube thumbnails
- `/blog/[slug]` — Individual blog post with sidebar
- `/faq` — FAQ page
- `/contact` — Contact form
- `/privacy-policy` — Privacy policy
- `/terms-of-use` — Terms of use

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Deploy to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

1. Push to GitHub
2. Import to Vercel
3. Update `metadataBase` URL in `app/layout.tsx` to your domain
4. Deploy

## AdSense Integration

Replace `AdBanner` components with your actual AdSense code:

```tsx
// components/AdBanner.tsx
// Replace placeholder div with your Google AdSense script
```

## Customization

- **Domain**: Update all `https://ytthumbdownloader.com` references in `app/layout.tsx` and `app/sitemap.ts`
- **Colors**: Modify `tailwind.config.ts` primary/secondary colors
- **Content**: Edit `lib/blog-data.ts` and `lib/faq-data.ts`
