# Portfolio 2K26

My portfolio site with live previews of deployed work. The project cards embed the sites in iframes instead of showing screenshots. Built with Vite, JavaScript, and Lenis.

[Live site](https://muna-portfolio-2k26.vercel.app/)

## Run Locally

```bash
git clone https://github.com/muneebrahmancmd/muna-portfolio-2k26.git
cd muna-portfolio-2k26
npm ci
npm run dev      # local dev server
npm run build    # production build in dist/
```

Use Node.js 22 (22.12+) or Node.js 24.

## Features

- **Live project previews**: featured work rendered as real iframes of the deployed sites, not static images
- **Motion-first design**: animated loading screen, scattered-image sections and smooth section transitions
- **Responsive**: sized image sets (large / medium / small) so it looks right on every screen
- **Content is data-driven**: projects and text live in simple files, easy to update

## Tech Stack

- **Vite** + **JavaScript (ES modules)**
- HTML partials + CSS for sections (About, Works, Projects, Contact)
- AVIF images, responsive assets, live iframe embeds

## Projects Shown on the Site

**Featured (with live previews):**

| Project | Live |
|---|---|
| Portfolio 2026 | [muneeb-portfolio-2026.netlify.app](https://muneeb-portfolio-2026.netlify.app) |
| Muna Portfolio 2k26 | [muna-portfolio-2k26.vercel.app](https://muna-portfolio-2k26.vercel.app) |
| Muneeb Dev | [muneeb-dev.netlify.app](https://muneeb-dev.netlify.app) |
| Dev Portfolio | [muneeb-dev-portfolio.netlify.app](https://muneeb-dev-portfolio.netlify.app) |
| MR Portfolio | Featured on the site |

Plus a "More projects" list with my other live work: movie and voice apps, earlier portfolios and experiments.

## Edit Content

- Featured live-preview projects and "More projects" list: `src/App/utils/data.js`
- Text sections: `src/App/partials/*.html`
- Images: `static/images`

## Credits

Design by [Rron Berisha](https://www.rronberisha.com). Original open-source code base by [Ylli Ramadani](https://www.ylliramadani.com) (reused under its README terms, credit required).

## Author

**Muneeb Rehman**: Creative Developer & AI Builder, Pakistan 🇵🇰

- Portfolio: [muna-portfolio-2k26.vercel.app](https://muna-portfolio-2k26.vercel.app)
- GitHub: [@muneebrahmancmd](https://github.com/muneebrahmancmd)
- Email: muneebrahman500@gmail.com
