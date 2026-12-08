# Hosting Guide: pick the right Hostinger plan and set it up

An independent, plain-language guide to Hostinger web hosting, VPS, domains and email.

🌐 **Website: https://hostinger-deal.vercel.app**

## Guides

| Guide | Who it's for |
|---|---|
| [Which Hostinger plan should you pick?](https://hostinger-deal.vercel.app/guides/which-hosting-plan) | Anyone choosing between Premium, Business, Cloud, Website Builder and VPS |
| [Launch your first website in an evening](https://hostinger-deal.vercel.app/guides/launch-website) | Beginners: domain, WordPress or AI builder, SSL and email, in order |
| [Self-host n8n on a VPS](https://hostinger-deal.vercel.app/guides/self-host-n8n-vps) | Developers: sizing, one-click install, security, updates and backups |

## Quick answer

| You're building | Pick |
|---|---|
| First blog or portfolio | Premium Web Hosting |
| Online store | Business Web Hosting |
| No-code site, quickly | Website Builder |
| High-traffic site | Cloud Hosting |
| Apps, Docker, n8n, bots | VPS |

## Before you buy

- **Check the renewal price.** The first-term price is a promotion; the cart shows what renewal costs.
- **Bill yearly.** It's much cheaper per month, and 12-month or longer web hosting plans usually include a free domain for the first year.
- **Pick the nearest server location** to your visitors.
- **Reader discount:** links on the site add 20% off for eligible new customers ([India store](https://hostinger-deal.vercel.app/go-in) · [Global store](https://hostinger-deal.vercel.app/go)), or enter code `FWHFAYAZMLXB` at checkout. Check the discount line in your cart before paying.

## About this repo

Source for the static site. No build step.

```
├── index.html          # Home: plan picker, guide index, FAQ
├── guides/             # The three guide pages
├── 404.html
├── assets/             # CSS, JS, favicon, social image
├── robots.txt
├── sitemap.xml
├── api/visits.js       # Visitor counter (Vercel function + Upstash Redis)
└── vercel.json         # Caching headers + /go and /go-in short links
```

**Deploy:** import the repo on [vercel.com/new](https://vercel.com/new).

Found a mistake or an out-of-date step? Open an issue.

---

<sub>**Disclosure:** This is an independent project and is not affiliated with, owned by or endorsed by Hostinger International Ltd. "Hostinger" is a trademark of its owner and is used only to describe its products. Some links are partner links; the repo owner may earn a commission when you buy, at no extra cost to you. Plan features and prices change, so check Hostinger's site for current details.</sub>
