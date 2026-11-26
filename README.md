# Music Lesson 1 — GitHub Pages

This folder contains a small, responsive lesson page and the MP4 media file.

## Files

- `index.html` — the web page
- `assets/music-lesson-1.mp4` — the audio recording in MP4 format (19.6 MB; duration 18:40)

The MP4 is stored as a separate asset instead of being Base64-encoded inside the HTML. This keeps the HTML lightweight and lets the browser request and play the media directly.

## Publish with GitHub Pages

1. Upload the contents of this folder to the root of your GitHub repository.
2. Make sure `index.html` is in the repository root and the `assets` folder is beside it.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your publishing branch (usually `main`) and folder `/ (root)`, then save.
6. After GitHub Pages finishes deploying, open the published site URL.

## Custom domain

In **Settings → Pages → Custom domain**, enter your domain and save. Configure the DNS records GitHub shows for your domain, then enable **Enforce HTTPS** once the certificate is ready.

## Important

- This page streams the separate MP4 file from the same GitHub Pages site.
- Visitors need an internet connection to load the audio.
- The player is compatible with modern desktop and mobile browsers, including Microsoft Edge.
- Keep the MP4 filename and folder path unchanged unless you also update the `<source src>` path in `index.html`.
- GitHub Pages is intended for static sites. If the recording becomes much larger or traffic grows significantly, consider a dedicated media host/CDN.
