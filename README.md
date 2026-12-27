# Ju Hyun Kim — Game Design Portfolio

A responsive static portfolio prepared for GitHub Pages.

## Main sections
1. About
2. Game Projects (Projects, Prototypes, GDD)
3. Resume
4. Contact & Links

## Add or replace your profile photo
1. Prepare a portrait image (JPG, PNG, or WebP).
2. Open `index.html` and find the `about-profile` block.
3. Replace `assets/images/profile-placeholder.svg` in the image `src` with your image path, for example `assets/images/profile.jpg`.
4. Upload the image into `assets/images/` in the GitHub repository.
5. Keep the image reasonably cropped vertically; the layout uses `object-fit: cover`.

## Add a prototype
1. Publish a playable browser build on a service such as itch.io, or upload a gameplay video to a shareable platform. GitHub Pages is a static website and is not a practical host for most game executable builds.
2. Copy `projects/prototype-01.html` and give the copy a new filename, such as `prototype-platformer.html`.
3. Edit the title, summary, role, engine, dates, contributions, build/video URL, and evidence in the new detail page.
4. In `index.html`, duplicate the card inside the `#prototypes` section. Change its `href` to your new detail page and update the title and short description.
5. Add screenshots to `assets/images/` and reference them from the detail page.

## Add a GDD (Game Design Document)
1. Export a public-safe copy of the GDD as a PDF. Remove private team information and confirm you have permission to share it.
2. Upload the PDF into `assets/documents/` in the GitHub repository. Example: `assets/documents/level-design-gdd.pdf`.
3. Copy `projects/gdd-01.html` to a new filename for each document.
4. In the copied page, update the title, overview, authorship, scope, date, and design takeaways. Replace the sample PDF path in the `document-link` anchor with the exact PDF path.
5. Duplicate the card inside the `#gdd` section in `index.html`; update its `href`, title, and summary to point to the new detail page.

## Preview locally
Open `index.html` in a browser. For best results, use a local development server (for example, VS Code Live Server).

## Publish with GitHub Pages
1. Create a repository named `YOUR-USERNAME.github.io` (replace with your GitHub username), or use an existing portfolio repository.
2. Upload the contents of this folder to the repository root. Do not upload the parent folder itself.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/(root)`, then save.
6. Wait for GitHub Pages to publish.

## Before publishing
- Replace placeholder profile image and resource entries.
- Replace designed placeholder visuals with approved screenshots, blockouts, maps, and gameplay footage.
- Add a resume PDF only if you want it publicly downloadable.
- Check project descriptions, names, and dates.
- Confirm the email and LinkedIn links are the ones you want public.

## Add a game analysis or research project
1. Prepare a public-safe PDF of the paper, report, or presentation. Upload it to `assets/documents/`.
2. Copy one of the templates in `analysis/` (for example, `game-analysis-01.html`) and give the copy a descriptive filename.
3. Edit the page title, course, date, role, overview, thesis/research question, methodology, findings, and deliverable link.
4. Open `analysis-research.html` and duplicate one of the project cards. Update its link, category, title, and summary to point to the new detail page.
5. Keep the public description focused on your own contribution and remove private course/team information.
