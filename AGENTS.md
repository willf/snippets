# AGENTS.md

## One-page snippets

Follow the repository's [README](README.md) and existing [implementation conventions](.github/copilot-instructions.md). Put new standalone HTML snippets in the repository root, include a meaningful title and meta description, link back to `index.html`, and regenerate the index with `uv run python generate.py`.

For each new public-facing snippet, **include a favicon and a social-sharing preview by default**; do not leave these as follow-up work.

- Create a page-specific `<slug>-favicon.png` (64 × 64 pixels), `<slug>-touch-icon.png` (180 × 180 pixels), and `<slug>-preview.png` (1200 × 630 pixels). Keep the preview legible when shown as a small card and use original or appropriately licensed imagery.
- In the HTML head, include relative `rel="icon"` and `rel="apple-touch-icon"` links with accurate sizes, and an absolute canonical URL under `https://willf.github.io/snippets/`.
- Add Open Graph metadata: type, site name, URL, title, description, image URL, image type, dimensions, and descriptive image alt text. Also add a Twitter/X `summary_large_image` card with title, description, image URL, and alt text. Social image URLs must be absolute HTTPS URLs to the checked-in assets.
- Use `venn.html` or `love-actually.html` as an example. Verify that the assets have the declared dimensions, the metadata references the correct files, and the new page and assets are reachable on GitHub Pages after deployment.
