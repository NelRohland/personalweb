git init
git add .
git commit -m "Initial site"
git remote add origin <your-remote-url>
git push -u origin main
Personal Website — Quick Setup & Personalization

This is a minimal, coffee-themed personal website ready to publish on GitHub Pages.

Files created:
- `index.html` — single-page site with hero, about, projects, contact
- `styles.css` — responsive styling and coffee-themed animations

Personalization notes
- I populated the site with the information you provided (Nel Rohland). Review `index.html` and replace any links or text you want to change.
- GitHub stats: the site includes a GitHub stats image powered by `github-readme-stats`. Replace `YOUR_GITHUB_USERNAME` inside `index.html` with your real GitHub username to show your stats.

Publish to GitHub Pages (PowerShell)

1. Create a new GitHub repository (for a user site name it `yourname.github.io`). If you name the repo `yourname.github.io` and push to `main`, Pages will publish automatically.

2. From this folder in PowerShell, run:

```powershell
# initialize git, add files, commit

git add .
git commit -m "Initial site — Nel Rohland"
# add remote (replace <your-remote-url> with the HTTPS or SSH repo URL)
git remote add origin <your-remote-url>
git branch -M main
git push -u origin main
```

3. In GitHub: open the repository Settings → Pages and enable publishing from the `main` branch (root). Your site will then be available at `https://<your-username>.github.io/`.

GitHub stats & extras
- To show your personal GitHub contribution/stats cards, replace the placeholder in `index.html`:

	- Example image source:
		`https://github-readme-stats.vercel.app/api?username=YOUR_GITHUB_USERNAME&show_icons=true&theme=dark&bg_color=0b0a09`

- If you want dynamic, client-side GitHub stats (instead of image cards) I can add a small script that queries the GitHub API and renders selected info; you'll need to provide your GitHub username and optionally a GitHub token for higher rate limits.

Resume (downloadable)

- The site includes a `Resume` button that downloads a file named `resume.pdf` from the site root. To enable this:
  1. Add your `resume.pdf` file to the project root (same folder as `index.html`).
  2. The resume link already uses the `download` attribute, so clicking it will download the file instead of opening it in the browser in most browsers. If a browser still opens the PDF, users can right-click -> Save as.

If you'd like, I can create a simple placeholder `resume.pdf` for you, or add an HTML resume page if you'd prefer an in-browser resume view instead of a direct download.

Assets (headshot & cv2025.pdf)

- Headshot: place your photo named `headshot.svg`, `headshot.png`, or `headshot.jpg` in the project root. The site currently references `headshot.svg`; the image should be roughly square (recommended 300x300 px) and named `headshot.svg` to replace the placeholder.

- CV / Resume (cv2025.pdf): if you want the download button to download a specific filename, add `cv2025.pdf` into the project root and update the `href` on the `Resume` button in `index.html` to `cv2025.pdf` (or rename your file to `resume.pdf`). The current link targets `resume.pdf` — here's how to change it:

	1. Open `index.html` and find the Resume link:
		 `<a class="button ghost" href="resume.pdf" download aria-label="Download Nel Rohland resume">Resume</a>`
	2. Replace `resume.pdf` with `cv2025.pdf` if you prefer that filename.

Example: replace the link with:

```html
<a class="button ghost" href="cv2025.pdf" download aria-label="Download Nel Rohland CV 2025">Resume</a>
```

If you'd like, I can add a `cv2025.pdf` placeholder now and update the link for you.

Next steps I can help with
- Swap in your real GitHub/LinkedIn/Instagram URLs and resume.pdf. Paste them here and I'll update.
- Add a deploy workflow (GitHub Actions) to automatically publish after pushes.
- Add a small JS widget that displays latest commits, repo list or a contribution graph.

If you'd like me to wire your GitHub username into the page now, paste your GitHub handle and I'll update `index.html` and verify the stats image renders.

