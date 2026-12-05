# In Manga Read

A personal, mobile-friendly home for original short manga.

## Current manga
- **My Cat Is a Yakuza Boss!** — 5-page comedy one-shot.

## Add another manga
1. Create a folder inside `manga/`, for example `manga/my-next-story/`.
2. Upload the complete PDF into that folder.
3. Add a new manga card in `index.html` and point its reader link to that PDF.
4. Keep PDFs reasonably compressed so the site loads quickly on mobile.

## GitHub Pages
The workflow in `.github/workflows/pages.yml` deploys the site on pushes to `main`. In the repository, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source if it is not already selected.

No backend, account system, or API is required.
