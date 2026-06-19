# Publish to GitHub Pages

This project is a static site. You only need to push the folder to GitHub and enable Pages from the repository settings.

## 1. Check the Site Locally

From the project folder:

```bash
python3 -m http.server 8000
```

Open:

```text
http://localhost:8000
```

Confirm that:

- The village loads.
- The `Enter the Village` button works.
- The background music starts after clicking Start.
- Resume modals open.
- Markdown content from `content/resume.md` appears in the modals.

Stop the server with `Ctrl + C` when finished.

## 2. Initialize Git

If this folder is not already a Git repository:

```bash
git init
git branch -M main
git add .
git commit -m "Initial 3D resume site"
```

If it is already a Git repository, use:

```bash
git status
git add .
git commit -m "Clean up static 3D resume site"
```

## 3. Create the GitHub Repository

Option A: GitHub website

1. Go to `https://github.com/new`.
2. Create a repository, for example `shinobi-resume`.
3. Do not add a README, `.gitignore`, or license from GitHub because this folder already has project files.
4. Copy the remote URL.

Then run:

```bash
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Option B: GitHub CLI

If `gh` is installed and authenticated:

```bash
gh repo create <repo-name> --public --source=. --remote=origin --push
```

Example:

```bash
gh repo create shinobi-resume --public --source=. --remote=origin --push
```

## 4. Enable GitHub Pages

1. Open the repository on GitHub.
2. Go to `Settings`.
3. In the left sidebar, open `Pages`.
4. Under `Build and deployment`, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
5. Click `Save`.

GitHub will build and publish the site. It can take a minute or two.

## 5. Open the Published Site

For a normal project repository, the URL will look like:

```text
https://<your-username>.github.io/<repo-name>/
```

Example:

```text
https://radhay-1199.github.io/shinobi-resume/
```

For a user site repository named `<your-username>.github.io`, the URL will be:

```text
https://<your-username>.github.io/
```

## 6. Update the Resume Later

Edit:

```text
content/resume.md
```

Then commit and push:

```bash
git add content/resume.md
git commit -m "Update resume content"
git push
```

GitHub Pages will redeploy automatically.

## Troubleshooting

If the page loads but the village does not:

- Check that `assets/models/village.glb` exists in GitHub.
- Check that the filename capitalization matches exactly.
- Open browser DevTools and look for a `404` on `village.glb`.

If the resume modal is empty:

- Check that `content/resume.md` exists.
- Keep the required `##` headings unchanged.
- Make sure you are using a local server or GitHub Pages, not opening `index.html` directly.

If audio does not start:

- Browsers require a user gesture before playing sound.
- Click `Enter the Village` or `Music: On`.
- Make sure `assets/audio/background-theme.mp3` and `assets/audio/modal-open.mp3` exist.
