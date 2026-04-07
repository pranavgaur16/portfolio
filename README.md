# Portfolio Template

A clean, Apple-inspired single-page portfolio. Fully self-contained — one HTML file, no frameworks, no build step.

**Features:**
- Smooth scroll animations and IntersectionObserver reveals
- Sticky nav with light/dark mode switching per section
- Hero name expand animation on scroll
- About section with animated headshot reveal
- Impact stats, work history, education, skills, and philosophy sections
- Contact form with inline validation wired to email via Formspree
- Responsive — works on desktop and iPhone

---

## Quick Start

```
portfolio-template/
├── index.html   ← the entire site (edit this)
└── photo.jpg    ← your headshot (replace this)
```

1. Clone or download this repo
2. Add your headshot as `photo.jpg` in the same folder
3. Open `index.html` and follow the steps below
4. When done, open `index.html` in your browser to preview

---

## Customisation Guide

Every piece of personal content is marked with a `<!-- comment -->` or a `YOUR_...` placeholder. Search for `YOUR` to find everything you need to change.

### 1. Name & Title
| Placeholder | What to replace |
|---|---|
| `YOUR NAME` | Your full name (appears in nav, hero, and footer) |
| `YOUR ROLE` | Your job title in the browser tab |
| `YOUR ROLE · SPECIALITY ONE · SPECIALITY TWO` | Tagline under your name on the hero |

### 2. Headshot
Replace `photo.jpg` with your own headshot. For best results use a portrait-orientation photo (3:4 ratio). The file must be named `photo.jpg` unless you update the `src` in `index.html`.

### 3. Hero summary
Find `YOUR FOCUS AREA` in the hero subtitle and replace it with a one-line description of what you do.

### 4. About Me (3 paragraphs)
Find `sl1`, `sl2`, `sl3` in the HTML — these are the three animated text lines in the About section. Write one paragraph each:
- `sl1` — your experience summary
- `sl2` — your current role and key impact
- `sl3` — what you're looking for next

### 5. Impact Stats
Four numbers that appear in the Impact section. Replace `STAT 1` through `STAT 4` and their descriptions with your own metrics (e.g. `$2M+`, `40%`, `3×`).

### 6. Work Experience
There are 3 job cards. For each one replace:
- `COMPANY NAME` — employer name
- `YOUR JOB TITLE` — your role
- `START DATE – END DATE` — e.g. `Jan 2022 – Present`
- `CITY, STATE` — location
- The three bullet points under each role — describe key achievements with metrics where possible
- The skill tags — replace `SKILL 1`, `SKILL 2`, `SKILL 3` with relevant technologies or methods

To add or remove a job card, copy or delete a `<div class="wcard">` block.

### 7. Education
Two education cards. For each replace:
- `DEGREE TYPE · FIELD` — e.g. `B.S. · Computer Science`
- `UNIVERSITY / SCHOOL NAME` — institution name
- `FULL DEGREE NAME` — e.g. `Bachelor of Science in Computer Science`
- Dates and city
- The two bullet points — notable achievements, clubs, or awards

### 8. Skills
Six skill cards. For each replace:
- The emoji icon
- `SKILL NAME` — e.g. `Data Analysis`
- The description paragraph

### 9. Philosophy (optional)
Four principle cards. Replace `YOUR PRINCIPLE 1–4` and their descriptions with your own working beliefs. Delete this section entirely if you prefer — just remove the `<section id="philosophy">` block.

### 10. Contact Section
| Placeholder | What to replace |
|---|---|
| `YOUR CONTACT HEADING` | e.g. `Let's work together.` |
| `YOUR CONTACT SUBHEADING` | A short line about what you're open to |
| `YOUR_EMAIL@example.com` | Your email address (appears twice) |
| `YOUR_LINKEDIN` | Your LinkedIn username, e.g. `johndoe` |

---

## Setting Up the Contact Form

The contact form sends submissions to your email via [Formspree](https://formspree.io) — free, no backend needed.

1. Go to [formspree.io](https://formspree.io) and sign up with your email
2. Create a new form — you'll get an ID like `xabcd1234`
3. In `index.html`, find `YOUR_FORMSPREE_ID` and replace it with your ID
4. Submit the form once — Formspree will send a confirmation email, click the link to activate

---

## Hosting for Free

### GitHub Pages (recommended)
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. Your site will be live at `https://yourusername.github.io/portfolio-template`

### Netlify
1. Drag and drop the `portfolio-template` folder onto [netlify.com/drop](https://app.netlify.com/drop)
2. Your site is live instantly with a public URL

---

## Customising Colours

The colour palette is defined in the `:root` block near the top of `index.html`:

```css
:root {
  --black: #000;
  --white: #fff;
  --blue: #2997ff;      /* ← accent colour — change this */
  --blue-dark: #0077ed; /* ← hover state of accent */
  ...
}
```

Change `--blue` and `--blue-dark` to any colour to update all buttons, tags, links, and highlights at once.

---

## Credits

Built with plain HTML, CSS, and vanilla JS — no dependencies.
