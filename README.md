# Dukan Khata Help

Customer documentation for Dukan Khata POS, published at **https://dukankhatapos.github.io/docs/**

Every push to `main` rebuilds and publishes the site automatically (see `.github/workflows/deploy.yml`).

## Writing a page

1. Copy `docs/_template.md` to the right folder and rename it.
2. Add it to the `nav:` list in `mkdocs.yml`.
3. Push. The site updates in about a minute.

You can also edit any page directly on GitHub: open the file, click the pencil icon, and commit.

## Images

Pages have dashed **Screenshot** boxes where a picture is still missing. Each box says what to capture and the file name to save it as.

1. Take the screenshot and save it with that exact name under `docs/`, e.g. `docs/assets/images/daily-work/sale-1.png`.
2. Replace the whole `<div class="shot" ...>...</div>` line with a normal image, keeping the `../` prefix for pages in a subfolder:
   `![Sale screen](../assets/images/daily-work/sale-1.png)`

To list every missing screenshot: search the repo for `class="shot"`.

Tips:

- Put screenshots in `docs/assets/images/<section>/`, e.g. `docs/assets/images/daily-work/sale-1.png`.
- Use PNG, about 1200px wide. Crop to the part of the screen that matters.
- Link from a page in a subfolder: `![Sale screen](../assets/images/daily-work/sale-1.png)`

The build runs with `--strict`, so a wrong image path fails the build instead of showing a broken image.

## Videos

Upload to YouTube (public or unlisted), then embed with the video ID:

```html
<div class="video">
  <iframe src="https://www.youtube.com/embed/VIDEO_ID" title="Title" allowfullscreen></iframe>
</div>
```

Never commit video files to this repo.

## Preview locally (optional)

```
pip install -r requirements.txt
mkdocs serve
```

Then open http://127.0.0.1:8000
