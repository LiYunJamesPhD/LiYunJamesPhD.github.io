# LiYunJamesPhD.github.io

Personal site of Li-Yun (James) Wang, PhD, served by GitHub Pages at <https://liyunjamesphd.github.io>.

## Where to edit

| To change | Edit |
| --- | --- |
| Name, contact links, photo | `_config.yml` (the `author` section) |
| Home page text | `_pages/about.md` |
| Work experience | `_data/experience.yml` (used by both the home and Experience pages) |
| Education, skills, honors | `_pages/cv.md` |
| Resume | replace `files/Li-Yun-Wang-Resume.pdf`, keeping the name |
| Publications | one file per paper in `_publications/` |
| Colors, type, spacing | `_sass/_custom.scss` |

To add a paper, copy an existing file in `_publications/` and change its fields. Set `selected: true` to show it on the home page.

## Run locally

```
bundle install
bundle exec jekyll serve
```

Based on [AcademicPages](https://github.com/academicpages/academicpages.github.io), a fork of the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme by Michael Rose (MIT License, see `LICENSE`). IBM Plex Sans is used under the SIL Open Font License.
