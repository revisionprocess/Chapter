# Chapter

A simple list of my projects, open for beta testing. The page itself is titled "Beta Projects". Each entry has a title link, a project code, and two sections that open and close: Bio (what it is) and Info (when the GitHub link was added). The page has light and dark modes.

The colored dot beside each project is a personal tag for testers. It starts yellow, and each tap moves it to green, blue, red and back to yellow. Tags are saved only in that person's browser.

**Open the list:** https://revisionprocess.github.io/Chapter/

Everything is in `index.html`, with no build step or dependencies. It also works as a file you can send to someone.

## Change a project code

[Edit `index.html`](https://github.com/revisionprocess/Chapter/edit/main/index.html), find `Project code: 001`, change the number and commit.

## Add a project

1. In `index.html`, copy one `<li>…</li>` block.
2. Change the links, number and title, project code, Bio, Info time stamp (both the `datetime` value and the visible text) and the two `aria-label`s.
3. Keep the Bio to 4 sentences or fewer.

## Last updated

On the website, the time at the top is when the page was last published, so it updates itself after every change. A copy saved as a file shows the time written in `index.html`.

## Publishing

Settings → Pages → Deploy from a branch → `main`, `/ (root)`. Every push to `main` then updates the page.
