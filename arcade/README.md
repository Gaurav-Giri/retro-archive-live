# INSERT COIN — Static Pygame arcade

Open index.html in a browser, or serve locally with `python3 -m http.server 8000` from this directory and visit http://localhost:8000.

## Add your real content
- Put MP4 gameplay recordings (H.264 video, AAC audio recommended) in `videos/` with names `furious-racer.mp4`, `galactic-defender.mp4`, `tic-tac-toe.mp4`, `retro-snake.mp4`. Keep each below Cloudflare Pages' per-file limit or use an external video host and change the source URL. Remove the demo-slot note in the corresponding card once added.
- In index.html replace each GitHub and LinkedIn pending span with an anchor, e.g. `<a class="button" href="https://github.com/YOUR/REPO" target="_blank" rel="noopener noreferrer">&lt;/&gt; GITHUB</a>`. Use your actual LinkedIn post URLs in the same way.
- Replace the dash and “Not yet provided” in each reactions area with the real reaction count and an as-of date. Static HTML cannot automatically retrieve LinkedIn reactions; update them manually.
- The SVG game posters are original illustrative artwork, not screenshots. Replace them with actual game screenshots if desired.

## Deploy to Cloudflare Pages
Unzip the project. Upload the contents of the arcade directory as a static Pages project using Direct Upload, or push them to a Git repository and connect that repository to Pages. Framework preset: None. Build command: leave empty. Build output directory: `.` (repository root). No backend, dependencies, or environment variables needed.
