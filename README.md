# rs2b2t Vote Hub

A lightweight, responsive voting page for the rs2b2t community.

**Website (after GitHub Pages is enabled):** https://36y.github.io/rs2b2t-vote/

## Voting links

- [RSPS List — direct vote](https://www.rsps-list.com/index.php?a=in&u=Essence)
- [RSPS.org — direct vote](https://rsps.org/server/rs2b2t/vote)
- [RSPSList — direct vote](https://rspslist.com/server/rs2b2t/vote)

## Banner image

The supplied image-share page is https://ibb.co/tTg7Cgfp. GitHub Pages needs a direct GIF image URL or an image file committed to this repository. The site currently displays a styled header placeholder instead of embedding the HTML sharing page.

To add the banner, save the GIF as `assets/banner.gif` in this repository. Replace the `directGifUrl = ''` value at the bottom of `index.html` with `'./assets/banner.gif'`.

## Deployment

The workflow at `.github/workflows/deploy.yml` deploys on pushes to `main`. In the repository go to **Settings → Pages → Build and deployment → Source → GitHub Actions**. GitHub Pages must be enabled there by a repository administrator.

The site uses plain HTML/CSS/JavaScript: no build dependencies and no analytics.
