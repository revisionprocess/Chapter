# Tester

A simple list of my projects, open for beta testing. The page itself is titled "Beta Projects". Each entry has a link, a time stamp of when it was added and a short description that opens and closes. The page has light and dark modes.

**Open the list:** https://revisionprocess.github.io/Tester/

Everything is in `index.html`, with no build step or dependencies. It also works as a file you can send to someone.

## Add a project

1. In `index.html`, copy one `<li>…</li>` block.
2. Change the two links, the title, the time stamp (both the `datetime` value and the visible text), the summary's `aria-label` and the description.
3. Keep the description to 4 sentences or fewer.

## Publishing

Settings → Pages → Deploy from a branch → `main`, `/ (root)`. Every push to `main` then updates the page.
