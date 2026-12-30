# Black Ridge Download Site

A simple static website:
- Fullscreen Black Ridge artwork on the homepage.
- Download button in the top-right corner.
- Separate `/download/` page with a ZIP download card.

## Required files

Upload these two files together into the repository root:

- `image.webp` — the original Black Ridge artwork.
- `black-ridge.zip` — the ZIP download.

The homepage and download page already reference these exact paths. Vercel is connected to the `main` branch and will automatically deploy when you commit the files.

No build command or output directory is required.
