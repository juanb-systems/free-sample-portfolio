# Free Sample Portfolio

A clean, single-file HTML/CSS personal portfolio template — no frameworks, no build tools, no dependencies.

**Live demo:** [free-sample-portfolio.vercel.app](https://free-sample-portfolio.vercel.app/)

---

## What's included

- Sticky navigation bar
- Hero section with circular profile photo
- Profile summary cards
- Skills & tools table with tags
- Work experience list
- Projects grid
- Contact bar
- Cal.com floating "Book a Call" button
- Fully responsive (mobile-friendly)

## File structure

```
free-sample-portfolio/
├── index.html      # Everything — markup, styles, and scripts in one file
├── profile.jpg     # Profile photo (replace with your own)
├── README.md
└── CHANGELOG.md
```

## How to use

1. Fork or download this repository
2. Open `index.html` and find/replace the following with your own details:

| Placeholder | Where to find it |
|---|---|
| Name, tagline, location | `<header class="hero">` |
| Email, website, GitHub links | `.hero-links` and `.contact-links` |
| Profile section cards | `.profile-grid` |
| Skills table rows | `.skills-table tbody` |
| Experience entries | `.exp-list` |
| Project cards | `.project-grid` |

3. Replace `profile.jpg` with your own photo (keep the same filename, or update the `src` in the `<img>` tag)
4. To use the Cal.com booking button, replace `juanb-systems/discovery-call` in the embed script with your own Cal.com link
5. Deploy anywhere — Vercel, Netlify, GitHub Pages, or any static host

## Deploying to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/juanb-systems/free-sample-portfolio)

1. Click the button above, or import this repo from the Vercel dashboard
2. No build configuration needed — Vercel serves `index.html` directly
3. Add your custom domain if desired

## Deploying to GitHub Pages

1. Go to your repository **Settings → Pages**
2. Set source to `main` branch, `/ (root)`
3. Your site will be live at `https://<your-username>.github.io/<repo-name>/`

## Customizing colors

All colors are defined as CSS variables at the top of the `<style>` block:

```css
:root {
  --blue: #1a5f9e;        /* primary accent */
  --blue-light: #e8f0f9;  /* tag backgrounds, table cells */
  --text: #1e293b;        /* body text */
  --muted: #64748b;       /* secondary text */
  --border: #e2e8f0;      /* card borders */
  --bg: #f8fafc;          /* page background */
}
```

Change `--blue` and `--blue-light` to match your personal brand.

## Credits

Built by [Juan Bismonte](https://jfbismonte.carrd.co) · Shared freely for anyone to use and adapt.
