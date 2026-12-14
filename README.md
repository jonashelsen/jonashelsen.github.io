# Jonas Helsen

Personal academic site for [jonashelsen.github.io](https://jonashelsen.github.io/).

Open [index.html](index.html) in a browser to preview the site locally.
Keep the HTML pages, stylesheet and assets together. No build step is needed.

## Editing the site

- [Home](index.html) contains the short bio and profile links. To change the photo, replace [jonas-helsen.jpg](assets/jonas-helsen.jpg) with a square JPEG.
- [Research](research.html) contains the research summary and selected papers. Copy one list item to add a paper.
- [Teaching](teaching.html) lists courses and tutorials. Copy one section to add an entry.
- [Contact](contact.html) contains the office address. If the email changes, update the homepage link too.

[style.css](style.css) controls the layout and colours for all four pages.
The navigation is plain HTML in each page. The current page has `aria-current="page"`.

## Publishing

GitHub Pages serves this site from the root of `main`. Review changes on a branch,
then merge into `main` to publish them. Check the Pages deployment in
[Actions](https://github.com/jonashelsen/jonashelsen.github.io/actions).
