# Arif H. Rezaldy — Portfolio

Personal portfolio site for Arif H. Rezaldy, Senior Engineering Manager.

## Overview

A single-page, dependency-free static website. No build step, no frameworks —
just HTML, CSS, and a small amount of vanilla JavaScript.

## Project structure

```
index.html            Main page
favicon.ico           Site icon
resource/
├── styles.css        All styles
├── script.js         Interactions (scroll reveal, nav, footer year)
├── fonts/            Self-hosted fonts (woff2) + fonts.css
└── images/           Profile photo, company logos and project thumbnails
```

## Running locally

Because it is plain static files, just open `index.html` in a browser. If you
need a local server (e.g. for testing on a phone), any static server works:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Updating projects and open-source repos

1. Copy a card in `#weekend-projects` or `#open-source` in `index.html`. Set
   its title, public link and one-sentence description. For app-only projects,
   name the app in the link text and use the public handoff page as the target.
2. For an open-source repo, label your role **Maintainer** if you have ongoing
   stewardship or **Contributor** if you made a contribution without that role.
   Keep repo cards text-only. If you maintain a fork, link to it and credit the
   original repo separately.
3. For weekend projects, use a local icon or save an approved, optimized preview under
   `resource/images/projects/`. A destination's description and social image
   can be starting points, but review them before copying them; the site does
   not fetch metadata or thumbnails from third parties.
4. Preview on desktop and at a narrow width. When a link, description or role
   changes, edit the card in place. Remove the card and any unused local image
   when the entry no longer belongs on the site.

## Deployment

This is a plain static site, so it can be deployed easily from the `master`
branch. Pushing to `master` publishes the latest version.

## License

See [LICENSE](LICENSE).
