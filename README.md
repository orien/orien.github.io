orien.github.io
===============

Source for https://orien.io/, built with [Hugo](https://gohugo.io/) and the [TeXify3](https://github.com/michaelneuper/hugo-texify3) theme, and deployed to GitHub Pages by `.github/workflows/deploy.yaml` on every push to `main`.

Set up after cloning (needs Hugo, Dart Sass and Node.js):

```sh
git submodule update --init
npm install
```

Write a post:

```sh
hugo new content posts/my-post.md   # starts as a draft; published at /posts/my-post/
hugo server -D                      # preview at http://localhost:1313/, drafts included
```

Set `draft: false` in the post's front matter to publish it. Add `math: true` to a post to render LaTeX with KaTeX.
