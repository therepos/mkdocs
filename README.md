## Usage

Template for a MkDocs Material documentation site with a blog, published on GitHub Pages.

## Structure

```
mkdocs
├── .github
│   └── workflows
│       └── ci-publish.yml
├── docs
│   ├── about
│   │   ├── .pages
│   │   └── index.md
│   ├── blog
│   │   └── posts
│   ├── css
│   └── fonts
├── overrides
├── build.py
├── mkdocs.yml
└── requirements.txt
```

- **ci-publish.yml** - builds the site on every change to `main` and publishes it to the `gh-pages` branch.
- **about** - a sample section: copy the folder to add another.
  - **.pages** - the section's title in the menu.
- **posts** - one file per blog post.
- **overrides** - the page footer.
- **build.py** - renames the style file on each publish, so browsers load the new one.
- **mkdocs.yml** - site name, theme, colours and plugins; the front page opens `about`.
- **requirements.txt** - the plugins the build installs; a new plugin in `mkdocs.yml` goes here too.

## Pages

```
Settings
├── Pages
└── Actions > General
```

- **Pages** - set Deploy from a branch to `gh-pages`, or nothing shows.
- **Actions > General** - set Workflow permissions to Read and write, or the publish is refused.

## References

- [Published site](https://therepos.github.io/mkdocs)
- [Licence: Creative Commons Attribution 4.0](https://choosealicense.com/licenses/cc-by-4.0/#)

## Resources

- [MkDocs Material](https://squidfunk.github.io/mkdocs-material/getting-started/)
- [MkDocs Catalog](https://github.com/mkdocs/catalog)
