# CO3133 · Deep Learning and Its Applications

Course website for CO3133, taught by Dr. Thanh-Sach Le. GitHub Pages publishes this repository at <https://ltsach.github.io/co3133/>.

This project is separate from the personal homepage at <https://ltsach.github.io/>. Do not copy these files into `LTSACH.github.io`.

The site is Jekyll 3.9. `baseurl` is `/co3133`. Internal links use `relative_url`, so they keep the `/co3133/` prefix. Do not add a `.nojekyll` file.

## Preview locally

From this directory, with Ruby 3.3 (`brew install ruby@3.3`):

```bash
export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

Open <http://127.0.0.1:4000/co3133/>.

## Deploy

1. Use a public repository named `co3133` under the GitHub account `LTSACH`.
2. Push the `main` branch. Do not commit `_site/`, `vendor/`, or `.bundle/`.
3. In Settings → Pages, publish from branch `main` and folder `/`.

GitHub Pages builds Jekyll. The first build can take a minute. Existing PDF addresses stay under `files/`.

Old addresses forward to the new pages:

- `/co3133/syllabus.html` → `/co3133/overview/`
- `/co3133/semester-261.html` → `/co3133/semesters/261/`

## What is published

Semester 261 is the only offering with issued dates. Those dates come from the handbook revision of 14 September 2026. The site does not invent a week-by-week lecture timetable.

Tutorial pages are added only when a notebook or other tutorial file exists. Until then, the tutorials page says that none are published.

## Add a semester

1. Copy `semesters/261/` to `semesters/<code>/`.
2. Replace the calendar, submission links, and course-introduction file with that term’s issued material.
3. Add a card on `semesters/index.html`.
4. Point the “Current Semester” button in `index.html` at the new page when that term starts.
5. Leave the previous semester directory in place.

Keep PDFs that students already use under `files/`. Put files that belong only to the new semester in `semesters/<code>/`.

## Add a tutorial

Create `tutorials/<topic>/index.html` with `layout: default` and `nav: tutorials` only after the material exists. Link the notebook, Colab, and source buttons only when those URLs exist. Then link the new page from `tutorials/index.html` and, if it should be featured, from the home page.
