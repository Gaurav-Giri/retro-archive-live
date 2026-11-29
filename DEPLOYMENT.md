# Deployment Guide

Retro Archive is a completely static website built using HTML and CSS. It does not require a backend server, database, package manager or build framework.

## Cloudflare Pages

### Prerequisites

- GitHub account
- Cloudflare account
- A GitHub repository containing the website source code

### Deployment Configuration

Connect the GitHub repository to Cloudflare Pages using the following configuration:

| Configuration | Value |
|---|---|
| Production branch | main |
| Framework preset | None |
| Build command | Leave empty |
| Build output directory | `.` |
| Root directory | Repository root |
| Environment variables | None |

Once configured, Cloudflare Pages can automatically deploy changes pushed to the production branch.

### Custom Domain

The production website is available at:

```text
retro-archive.recaliberation.online
```

To configure a custom domain, navigate to the custom domains section of the Cloudflare Pages project and follow the domain verification instructions.

## Adding Gameplay Videos

Place gameplay recordings inside the `videos/` directory using the filenames referenced in `index.html`.

```text
videos/
├── furious-racer.mp4
├── galactic-defender.mp4
├── tic-tac-toe.mp4
└── retro-snake.mp4
```

MP4 videos encoded using H.264 are recommended for broad browser compatibility.

Compress recordings before uploading to reduce bandwidth consumption and improve loading performance. Ensure that each video complies with Cloudflare Pages' individual asset size limits.

Larger recordings may be hosted externally and referenced through their URLs.

## Updating Project Information

Edit `index.html` to update:

- Game descriptions
- GitHub repository links
- LinkedIn post links
- LinkedIn reaction counts
- Gameplay video paths
- Release information

Edit `style.css` to modify the website's visual appearance.

LinkedIn reaction counts are maintained manually because the website does not use an API or backend service.

## Local Testing

Before deploying updates, run:

```bash
python3 -m http.server 8000
```

Visit:

```text
http://localhost:8000
```

Verify navigation, external links, video playback, responsive layouts and asset loading.

## Redeployment

Commit and push the changes:

```bash
git add .
git commit -m "Update Retro Archive"
git push origin main
```

Cloudflare Pages will automatically initiate a new deployment when Git integration and automatic production deployments are enabled.

---

**NO BACKEND. NO BUILD SYSTEM. JUST THE WEB.**