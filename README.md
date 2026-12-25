# FPVTrace support site

This is a static GitHub Pages site. Open `index.html` directly or serve the repository root for a local preview.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

The preview URL is `http://127.0.0.1:8000/`.

## Publish on GitHub Pages

The hero previews Apple’s download badge. Link it to the FPVTrace App Store product page before publishing. [App Store badge guidelines](https://developer.apple.com/app-store/marketing/guidelines/#app-store-badges)

1. Push the site to the default branch of `jettify/fpvtrace-web`, or to the repository selected for hosting.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then choose the default branch and the **`/ (root)`** folder.
3. Wait for Pages to publish and open the URL listed in **Settings → Pages**. With the repository above, it will be `https://jettify.github.io/fpvtrace-web/`.

The `.nojekyll` file enables static serving, and internal asset paths are relative to the project URL. [GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

See [the site plan](PLAN.md) for hardware and external links that need verification before launch.
