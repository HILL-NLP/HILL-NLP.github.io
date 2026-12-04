# HILL Lab website

Website of the Human Interaction in Language and Learning (HILL) Lab at Texas State University,
published at <https://hill-nlp.github.io>.

Built with Jekyll and Bootstrap, adapted from the [Allan Lab template](https://github.com/mpa139/allanlab)
(MIT License).

## Editing content

Most updates only need the plain-text data files in `_data/`:

| What | File |
|---|---|
| News (home page sidebar + /news/) | `_data/news.yml` — newest first |
| Director | `_data/team_members.yml` |
| PhD / MS / undergrad students | `_data/phd_students.yml`, `_data/ms_students.yml`, `_data/undergrads.yml` |
| Alumni | `_data/alumni.yml` |
| Publications | `_data/publist.yml` — `highlight: 1` features a paper |

Photos go in `images/teampic/` (set `photo: name.jpg`; leave blank for a placeholder).
Paper images go in `images/pubpic/`.

Page text lives in `_pages/` (home, research, join, contact). The navigation bar is
`_includes/header.html`, the footer is `_includes/footer.html`, and colors are set at the
top of `css/main.scss`.

YAML is strict about indentation: copy an existing entry and keep the spacing identical.

## Building locally

```bash
bundle install
bundle exec jekyll serve
# open http://localhost:4000
```

GitHub Pages rebuilds the site automatically on every push to the default branch.
