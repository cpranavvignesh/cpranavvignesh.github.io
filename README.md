# cpranavvignesh.github.io

Personal website, built with Jekyll on GitHub Pages. The theme is a restyled
[AcademicPages](https://github.com/academicpages/academicpages.github.io) (a fork of Minimal Mistakes, MIT licensed).

## Editing

- `_config.yml`: name, sidebar links, profile photo (`author.avatar`, a file in `images/`)
- `_pages/about.html`: home page
- `_pages/research.md`: research statement
- `_pages/cv.md`: experience, education, awards
- `_publications/*.md`: one file per paper; shown newest first on `/publications/`
- `_data/navigation.yml`: header links
- `_sass/_custom.scss`: colours, fonts and layout tweaks

## Local preview

```
bundle install
bundle exec jekyll serve
```
