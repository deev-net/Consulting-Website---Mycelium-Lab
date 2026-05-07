# Mycelium Lab — Website

A single-file website for **Mycelium Lab**, a consulting firm that modernizes small family businesses through invisible digital integration.

## Pages

| Page | Description |
|------|-------------|
| Home | Hero, feature grid, marquee, CTA strip |
| About | Philosophy, why-us cards, pull quote |
| Services | 3-step process, benefits grid, CTA |
| Contact | Contact form + live Calendly booking embed |
| Questionnaires | Password-protected full client intake form |

## Deploying to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`

> The site runs from a single `index.html` file — no build step, no dependencies, no framework required.

## Questionnaire Password

The questionnaire page is password-protected. The current password is stored in `index.html`:

```js
const SITE_PASSWORD = 'website';
```

To change it, find that line in `index.html` and update the value.

## Calendly

The booking widget on the Contact page pulls from:
`https://calendly.com/grahamdeever/30min`

To update, search `calendly.com` in `index.html` and replace the `data-url` value.

## Formspree (Questionnaire Submissions)

Questionnaire submissions are sent via Formspree:
`https://formspree.io/f/xlgzrazg`

To update, search `FORMSPREE_URL` in `index.html` and replace the URL.

## Fonts

Loaded via Google Fonts (no local files needed):
- **Bebas Neue** — display headings
- **Instrument Serif** — italic accents
- **DM Sans** — body copy
