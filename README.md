# sparecrew.dev

Public site and devlog for Sparecrew. Plain static HTML served by GitHub Pages, no build step.

- Add a post: copy `templates/post.html` to `posts/YYYY-MM-DD-slug.html`, fill it in, delete its `robots` line, and add a card to the Devlog list in `index.html` (newest first).
- Publish release notes as soon as they are ready, even if the cover is still in progress. For a cover, save a meme about the post as `assets/covers/YYYY-MM-DD-slug.png` (16:9, under 500 KB) with real `alt` text. Keep the illustration in the release post.
  Add the picture to the post and put the same picture first on the index card. If the cover is pending, omit both image elements until the file is available.

  `<img class="thumb" src="/assets/covers/YYYY-MM-DD-slug.png" alt="…">`
- Never publish money, shares, personal data, internal hostnames or links to private code.
