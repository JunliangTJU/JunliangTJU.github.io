# Junliang Zhang — Academic Homepage

A single-page static site for my academic homepage, live at
<https://junliangtju.github.io/>. Open `index.html` in a browser to preview it
locally; there is no build step and no dependency to install.

Hosting: GitHub Pages serves the `main` branch root, so any push to `main`
publishes within a minute or two. `.nojekyll` disables Jekyll processing.

## Structure

```
index.html                    All page content, organised in anchored sections
assets/css/main.css           Academic Pages stylesheet (do not hand-edit)
assets/css/fontawesome.css    Icon font stylesheet
assets/css/site.css           Local overrides: palette, full-width paper entries,
                              mobile navigation
assets/webfonts/              Font Awesome webfonts used by the icon classes
assets/portrait.jpg           Original portrait, 600x800
images/profile.jpg            Square crop used as the sidebar avatar
images/logos/                 University emblems (256x256 PNG, white background)
```

## Editing content

Everything lives in `index.html`, split by section: `About`, `News`,
`Publications`, `Projects`, `Experience`, `Education`, `Awards`. Add an entry by
copying the block above or below it.

Typical building blocks:

- Publication — `<div class="paper no-media">`. Drop `no-media` and add a
  `<div class="paper-media">` if you have a thumbnail, which restores the
  two-column layout.
- Project — `<div class="project">`. Add `has-media` to the class if you include
  a figure or video.
- Timeline item — `<div class="entry">` with a `.entry-logo` and `.entry-body`.

## Bilingual text and light/dark theme

Two switches sit at the end of the navigation bar:

- **中文 / EN** toggles the language. Every text node is written twice,
  `<span lang="en">…</span><span lang="zh-CN">…</span>`; the theme stylesheet
  shows only the spans matching `html[lang]`, so no text is duplicated in the
  markup flow. The default follows the browser language.
- The **sun / moon** icon toggles the colour scheme via `data-theme="dark"` on
  `<html>`. The default follows `prefers-color-scheme`.

Both choices are remembered in `localStorage` (`site-language`, `site-theme`)
and applied by an inline script in `<head>` before first paint, so the page does
not flash the wrong state on reload.

When adding content, keep the pattern: one `<span lang="en">` followed by one
`<span lang="zh-CN">`. Text that should appear in both languages only once — a
personal name, a paper title — stays outside the spans.

## Theme

Based on [Academic Pages](https://github.com/academicpages/academicpages.github.io),
a Jekyll fork of [Minimal Mistakes](https://mademistakes.com/work/minimal-mistakes-jekyll-theme/),
used under the MIT License — see `LICENSE`.

The site is plain HTML/CSS rather than Jekyll, so the theme is applied directly
through the compiled stylesheet and no Ruby toolchain is needed. Heading colour
and institution wordmarks are set to Tianjin University's Peiyang Blue in
`assets/css/site.css`; delete the `:root` block there to return to the theme's
original palette.

The source is stored in a private GitHub repository. GitHub Pages is disabled.