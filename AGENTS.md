# Site conventions

- Use GitHub Pages branch publishing from `gh-pages` and its built-in Jekyll build. Keep `theme: null` and use Jekyll for Markdown, Liquid layouts, and static generation. Change the publishing setup only when requested.
- Keep the site black with white text, Lilex typography, and a centered content column. Let the Main and Feed navigation scroll with the page. Preserve the space above the header and its borderless appearance.
- Keep shared markup in `_layouts/default.html` and site styles in `assets/site.css`. Load Lilex once through the shared layout. Prefer plain CSS and native HTML for Markdown elements. Use the Srcery palette for Rouge syntax highlighting inside code blocks.
- Put dated Markdown posts in `_posts/`. The Feed page lists them automatically.
- Verify changes with `bundle exec jekyll build --safe`. Use `bundle exec jekyll serve` for a local preview. Keep generated output and local Bundler files out of Git.
