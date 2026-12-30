# /dev/

[![Actions Status](https://github.com/masci/dev/workflows/publish/badge.svg)](https://github.com/masci/dev/actions)

This repo contains the data and tools needed to build and publish my personal
webiste at [https://dev.pippi.im](https://dev.pippi.im). HTML contents are
generated from Markdown sources using [Hugo](https://gohugo.io/) and hosted on
GitHub Pages. A GitHub workflow automatically deploys the website at every
commit on the `main` branch of this repo.

## Usage

To create a new book entry:
```sh
$ hugo new book/019_book_title_in_snake_case/index.md
```

To create a blog post:
```sh
$ hugo new writing/YYYY-post-title-with-dashes/index.md
```
