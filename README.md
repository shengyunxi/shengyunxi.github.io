# shengyunxi.github.io

A Jekyll blog published to GitHub Pages with GitHub Actions.

## Publish a post

Add a Markdown file to `_posts/` using this filename format:

```text
YYYY-MM-DD-short-title.md
```

Add front matter at the top of the file:

```yaml
---
layout: post
title: "Your post title"
date: YYYY-MM-DD
categories: [your-category]
---
```

Commit or merge the change to `main`. The repository's existing GitHub Pages
configuration builds and publishes the site automatically. Posts are listed
newest first, six per page, with the category overview above the list.

## Local preview

GitHub Pages uses Jekyll to build the site. With Ruby and Bundler installed,
run:

```sh
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000`.
