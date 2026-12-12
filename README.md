# 4amfiction: setup (once)
1. Create a free GitHub account and a repository. Upload everything in this folder, including `.pages.yml` (it is a hidden file on Mac: press Cmd+Shift+. to see it).
2. In Cloudflare, create a Pages project from that repository. No build command; output directory is the root (`/`).
3. Sign in at app.pagescms.org with GitHub and open the repository.

# Add a track
Music and profile > tracks > add entry > fill in the fields, upload MP3 and artwork > Save. The site updates after Cloudflare redeploys.

- Use the same album or playlist name on several tracks to group them (one of each per track; album order follows release date, newest first).
- Keep each MP3 under 25 MB. Artwork: square JPG, about 1000px.
- If the editor refuses a large MP3, upload it on GitHub (Add file > Upload files, into `media/audio`), then select it in the editor.
- Use simple file names, e.g. `night-bus.mp3`.
