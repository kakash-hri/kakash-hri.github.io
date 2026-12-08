# Kumar Akash: Research Website

Personal research website for Kumar Akash, PhD, focused on human-aware AI,
Human-AI teaming, trust, cognitive modeling, and adaptive intelligent systems.

The site is built as standalone HTML, CSS, and JavaScript and is published
directly with GitHub Pages. Jekyll is not used.

## Local preview

From the repository directory, run:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Updating publications

1. Add the entry to `assets/data/publications-data.js` (`year`, `title`, and
   optionally `url` and `note`).
2. Regenerate the crawlable list in `publications.html`:

   ```powershell
   node scripts/prerender-publications.mjs
   ```

3. Update the publication counts on `index.html`, `publications.html`, and
   `resume.html`, and the `lastmod` dates in `sitemap.xml`.

Patents are edited directly in `patents.html`.
