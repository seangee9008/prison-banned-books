# Site archive

This folder holds an offline copy of the project website, so the project stays viewable if the WordPress site goes down.

## Make the offline copy (run on your own computer)

**Mac/Linux (wget):**
```bash
wget --mirror --convert-links --adjust-extension --page-requisites --no-parent \
     -e robots=off --wait=1 https://bannedinprison.humspace.ucla.edu/
```
This saves every page, image, and stylesheet, and rewrites links so the copy works offline. Copy the folder it creates into this directory.

**Windows / no command line:** use [HTTrack](https://www.httrack.com/), or open each page in Chrome and use **Print → Save as PDF**.

**The Tableau charts and the TimelineJS timeline** are hosted on other services and usually won't come along with the mirror. Take screenshots of them and save them in `../figures/`. Tableau Public workbooks also stay online on their own, so add their links here.

## Optional: host the copy with GitHub Pages
Once the mirrored files are in this repo, go to **Settings → Pages**, choose the `main` branch, and you'll get a permanent `seangee9008.github.io/...` link to the site.
