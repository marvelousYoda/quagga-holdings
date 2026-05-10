# Quagga Holdings LLC — Placeholder Site Design

**Date:** 2026-05-09  
**Status:** Approved

---

## Overview

A static, single-page "Coming Soon" placeholder for Quagga Holdings LLC. No frameworks, no build step, no JavaScript. All CSS is inline in a single `<style>` block inside `index.html`. Deploy by dropping the folder onto any static host.

---

## Content

| Field | Value |
|---|---|
| Company name | Quagga Holdings LLC |
| Tagline | Building enduring value. |
| Contact email | contact@quaggaholdings.com |
| Status label | Coming Soon |

---

## File Structure

```
quagga-holdings/
├── index.html       # page + all styles inline
├── favicon.svg      # SVG lettermark, referenced via <link rel="icon">
├── robots.txt       # Allow all crawlers
└── README.md        # Project description and deploy instructions
docs/
└── superpowers/specs/2026-05-09-quagga-placeholder-design.md
```

---

## Visual Design

### Layout
- Full-screen `100vh` flex container, `column` direction, centered on both axes
- Vertical stack: company name → tagline → thin rule → "Coming Soon" label → email
- No animations, no JavaScript

### Color Palette
| Token | Hex | Use |
|---|---|---|
| Background | `#0a0a0a` | Page background |
| Surface | `#1e1e1e` | Horizontal rule |
| Primary text | `#f0f0f0` | Company name, tagline |
| Muted text | `#888888` | Label, email |
| Accent | `#c8a96e` | Email hover color |

### Typography
| Element | Font | Size | Style |
|---|---|---|---|
| Company name | `Georgia, serif` | `3rem` | Uppercase, letter-spaced |
| Tagline | `system-ui, sans-serif` | `1rem` | Normal weight, muted |
| "Coming Soon" label | `system-ui, sans-serif` | `0.75rem` | Small caps, wide tracking, very muted |
| Email | `system-ui, sans-serif` | `0.85rem` | `mailto:` link, muted; gold on hover |

---

## Favicon

An SVG file (`favicon.svg`) containing a dark square (`#0a0a0a`) with a white "Q" lettermark in Georgia serif. Referenced from `index.html` via:

```html
<link rel="icon" type="image/svg+xml" href="favicon.svg">
```

---

## Supporting Files

### robots.txt
```
User-agent: *
Allow: /
```

### README.md
Three sections:
1. **What it is** — placeholder site for Quagga Holdings LLC
2. **Running locally** — open `index.html` directly in a browser; no server needed
3. **Deploying** — drag-and-drop to Vercel, Netlify, or any static host

---

## Out of Scope

- No navigation, no blog, no social links
- No animations or JavaScript
- No contact form (email link only)
- No sitemap
