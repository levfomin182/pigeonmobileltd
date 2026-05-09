# Pigeon Mobile Website

A clean, fast, deploy-anywhere static site. No build step. No framework. Just HTML, CSS, and a touch of JS.

## File structure
```
index.html         — Homepage
what-we-do.html    — Services page
careers.html       — Careers + jobs list
partner.html       — Contact form
about.html         — Team + values
styles.css         — Global styles, nav, footer, fonts, colors
home.css           — Homepage-specific styles
pages.css          — Inner pages styles
script.js          — Mobile nav + scroll animations
```

## How to edit (the easy way)

### Change colors site-wide
Open `styles.css`. The first 12 lines control everything:

```css
--color-bg: #F5F1EA;          /* page background */
--color-ink: #0E1F1C;         /* main text color */
--color-accent: #1F6B5C;      /* the green for buttons/highlights */
--color-accent-bright: #2BA68A; /* hover green */
```

Change those hex codes and the whole site rebrands. That's it.

### Change fonts site-wide
Same `styles.css`, lines 14-15:
```css
--font-display: 'Fraunces', Georgia, serif;
--font-body: 'Inter', system-ui, sans-serif;
```
Pick any Google Font and update the `<link>` tag at the top of every HTML file.

### Change text content
Open any `.html` file in any text editor (even Notepad works). Find the text. Change it. Save.

Recommended free editors:
- **Cursor** (cursor.com) — has AI built in, you can literally say "change this section to X"
- **VS Code** (code.visualstudio.com)
- Even just TextEdit works

## How to deploy on Vercel (free)

1. Go to **vercel.com**, sign up with GitHub or email
2. Click **"Add New" → "Project"**
3. Either:
   - **Easy way**: Drag the entire `pigeon-mobile` folder onto the page
   - **Better way**: Push the folder to GitHub, then "Import" the repo in Vercel
4. Click **Deploy**
5. Done. You get a live URL in about 10 seconds (e.g. `pigeon-mobile.vercel.app`)

### Custom domain
1. Buy domain (Namecheap, Cloudflare Registrar — ~$10/year)
2. In Vercel dashboard → your project → **Settings → Domains** → add your domain
3. Point your domain's DNS to Vercel (they show you exactly what to change)
4. Wait 10 minutes. SSL/HTTPS is automatic.

## Adding a real form backend
The `partner.html` form just shows an alert right now. To make it actually email you:
1. Sign up at **formspree.io** (free for 50 submissions/month) or **web3forms.com** (free)
2. They give you a URL endpoint
3. Replace the form's `onsubmit` with `action="THEIR_URL" method="POST"`

## Adding analytics or tracking pixels
Just paste the script tag from Google Analytics, Meta Pixel, or whatever — right before `</head>` in each HTML file. Works exactly like every other site.

## Notes
- All images right now are inline SVG (placeholders). Swap with real photos by replacing the `<svg>...</svg>` blocks with `<img src="your-image.jpg" alt="...">`
- Logo is text + a green dot. Replace `pigeon•mobile` with an `<img>` tag if you have a logo file
- Everything is fully responsive (mobile, tablet, desktop tested)
