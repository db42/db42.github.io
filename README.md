# db42.github.io

My personal site, built with [Quarto](https://quarto.org).

## Preview locally

```bash
brew install --cask quarto
quarto preview
```

## Write a post

1. Create `posts/<short-name>/index.md`.
   The folder name becomes the URL.
2. Start it with this header:

   ```yaml
   ---
   title: "Post title"
   description: "One or two sentences, shown in the post list and in link previews."
   date: 2027-01-15
   categories: [AI agents]
   draft: true
   ---
   ```

3. Remove `draft: true` when it is ready.

Posts with `draft: true` are left out of the site, but the file is still public in this repository.

## Publish

Pushing to `master` builds and publishes the site through GitHub Actions.
In the repository settings, Pages must use "GitHub Actions" as its source.

Posts from 2014 to 2016 live in the year folders so that their old addresses keep working.
