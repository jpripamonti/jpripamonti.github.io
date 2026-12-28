# jpripamonti.github.io

The public website, built with Jekyll. `README.md` has setup and licensing.

- **A push to `main` publishes the site.** Ask before pushing.
- Personal details, publications and software are data: edit `_data/*.yaml`, not
  the pages that list them.
- `_site/` and `.jekyll-cache/` are generated: never edit or review them.
- A new Markdown file at the root is published unless it is listed under
  `exclude` in `_config.yml`.

Check a change with a clean build outside the repository:

```bash
bundle exec jekyll build --strict_front_matter --destination /tmp/jpr_site_verify --disable-disk-cache --trace
```
