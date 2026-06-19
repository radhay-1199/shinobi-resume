# Radhay's Hidden Code Village

An interactive 3D portfolio resume set inside a stylized Japanese village. The site is a static Three.js experience: walk through the village, discover resume zones, open shinobi-style mission dossier modals, and update the resume content from a simple Markdown file.

## Features

- First-person village exploration with WASD / arrow-key movement.
- Highlighted walkable routes so visitors can see where they can roam.
- Five resume zones: About, Technical Skills, Experience, Projects, and Education.
- Auto-once resume modals with themed mission-dossier styling.
- Markdown-driven resume content for easy updates.
- Background music plus a separate modal-open sound effect.
- No build step required. Runs as a static site on GitHub Pages.

## Project Structure

```text
.
├── index.html
├── content/
│   └── resume.md
├── assets/
│   ├── audio/
│   │   ├── background-theme.mp3
│   │   └── modal-open.mp3
│   └── models/
│       └── village.glb
├── GITHUB_PAGES.md
├── README.md
└── .gitignore
```

## Run Locally

Do not open `index.html` directly from Finder. Browser security rules block local loading of `content/resume.md`, `assets/models/village.glb`, and audio files.

Start a local server from the project folder:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Controls

- `WASD` or arrow keys: walk.
- Mouse movement: look around.
- Mobile thumb pad: walk forward, back, and strafe.
- Mobile scene drag: look around.
- `360 Look`: request pointer-lock look mode.
- `Replay`: reset to the village entrance.
- `Modals: Auto once / Manual`: switch between automatic first-time zone popups and click-only modals.
- `Music: On / Off`: toggle background music.
- `Explore all zones`: open the zone list and jump to a section.

## Edit Resume Content

Update the Markdown file:

```text
content/resume.md
```

Keep these section headings because the app uses them to map content into zones:

```md
## ABOUT ME
## TECHNICAL SKILLS
## EXPERIENCE
## PROJECTS
## EDUCATION
```

Supported formatting:

- `### Subheading`
- `- Bullet item`
- `Tags: Three.js, WebGL`
- `Dates: Summer 2026`
- `[Link text](https://example.com)`
- `**bold text**`

## Replace Assets

Use the same file paths if you want to swap assets without changing code:

- 3D world model: `assets/models/village.glb`
- Background music: `assets/audio/background-theme.mp3`
- Modal-open sound effect: `assets/audio/modal-open.mp3`

If you rename files, update the constants near the top of the script in `index.html`.

## Notes

- The project uses CDN imports for Three.js, so visitors need internet access.
- The GLB is about 10 MB, which is fine for GitHub. If future assets exceed 100 MB, use Git LFS or optimize the model first.
- GitHub Pages works best when all paths remain relative, as they are now.
