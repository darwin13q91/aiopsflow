# AIOpsFlow Website

Single-page marketing site for AIOpsFlow — practical IT, web development, and AI automation services.

## Files

```
aiopsflow/
├── index.html          # Complete single-page site
├── styles.css          # Mobile-first responsive styles
├── README.md           # This file
└── aiopsflow-website-ux-ui-spec.md  # Pixel's design spec
```

## Preview Locally

**Option A — Open directly in browser:**
```bash
open /home/darwin/.openclaw/projects/aiopsflow/index.html
# or
xdg-open /home/darwin/.openclaw/projects/aiopsflow/index.html
```

**Option B — Serve with a local server (recommended):**
```bash
cd /home/darwin/.openclaw/projects/aiopsflow
python3 -m http.server 8080
# Then visit http://localhost:8080
```

**Option C — VS Code Live Server:**
Open the folder in VS Code and use the Live Server extension.

## Sections Built

1. ✅ Sticky header — wordmark + nav + CTA
2. ✅ Hero — headline, sub, 3 CTAs, service chips, visual panel
3. ✅ Services — 4-card grid (IT, Web Dev, AI Automation, IT Support)
4. ✅ Why AIOpsFlow — 3 value props
5. ✅ How It Works — 4 steps
6. ✅ Use Cases — 4 use-case cards
7. ✅ FAQ — 6 accordion items
8. ✅ Contact — quote form + direct contact card
9. ✅ Footer — brand, nav, contact links
10. ✅ Sticky mobile CTA bar

## Placeholders to Fill

| Placeholder | Location(s) | What to Replace With |
|---|---|---|
| `[PHONE / WHATSAPP]` | FAQ, Contact card, Footer | Real phone/WhatsApp number |
| `[EMAIL ADDRESS]` | FAQ, Contact card, Footer | Real email address |
| `[CITY / REGION / SERVICE AREA]` | FAQ, Contact card, Footer | Actual service area |
| `[BOOKING URL]` | Contact card | Calendly or booking link |
| `[FORM DESTINATION]` | `index.html` form `action` attribute | EmailJS endpoint, formspree, or backend URL |
| `[BUSINESS HOURS]` | Contact info card | Actual operating hours |
| `[LOGO ASSET]` | Header wordmark | Real logo SVG/image when available |
| `[OPTIONAL TAGLINE]` | Hero eyebrow or header | Real tagline if any |

## Facebook URL (Live ✅)

All "Message Now" CTAs link to the confirmed Facebook page:
`https://www.facebook.com/aiopsflow/`

## Deploy Recommendations

- **Vercel:** Drop the folder on vercel.com/drop or push to a Git repo
- **Netlify:** Drag-and-drop at netlify.com/drop
- **GitHub Pages:** Push to a `gh-pages` branch
- **Any static host:** Upload `index.html` + `styles.css`

No build step required — pure HTML + CSS.

## Color Palette

| Token | Hex | Use |
|---|---|---|
| Blue | `#2563EB` | Primary CTA, icons, links |
| Blue Dark | `#1D4ED8` | CTA hover |
| Background | `#F8FAFC` | Page background |
| Surface | `#FFFFFF` | Cards, panels |
| Dark | `#0F172A` | Footer, headings |
| Text | `#1E293B` | Body text |
| Muted | `#64748B` | Secondary text |
| Border | `#E2E8F0` | Dividers, card edges |

## Tech

- Pure HTML5 + CSS3 — no framework, no build step
- Mobile-first responsive design (tested at 375px, 768px, 1024px, 1280px)
- Google Fonts (Inter) via CDN
- Inline SVG icons — no external icon library dependency
- Accessible: semantic HTML, ARIA labels, focus states, keyboard navigation
- Print stylesheet included
