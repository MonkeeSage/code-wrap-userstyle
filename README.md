# Wrap code everywhere

A userstyle that wraps long lines in code on all sites, so you don't have to
scroll sideways to read them. Indentation is kept, and long URLs and other
unbroken strings are split only when they don't fit on a line.

## Install

You need Chrome 114+, Firefox 124+, Safari 17.4+ or another browser based on
one of those, and a userstyle manager such as
[Stylus](https://github.com/openstyles/stylus).

1. Install Stylus.
2. Open [code-wrap.user.css][install]. Stylus shows its install page.
3. Click **Install style**.

If the install page doesn't appear, add the style by hand:

1. In the Stylus manager, tick **as UserCSS** and click **Write new style**.
2. Replace the contents with those of [`code-wrap.user.css`](code-wrap.user.css).
3. Save.

[install]: https://raw.githubusercontent.com/MonkeeSage/code-wrap-userstyle/main/code-wrap.user.css

## What it applies to

- `pre`, `code`, `kbd`, `samp` and `tt` elements
- Wrapper classes used by common syntax highlighters, such as highlight.js,
  Shiki and Prism

CodeMirror 5 editors and Mermaid diagrams are skipped, because wrapping would
break them.

## Limitations

- If a site puts all its line numbers in a separate column, they stop lining up
  with the code once a line wraps.
- Code built from plain `div`s with unfamiliar class names, or inside shadow
  DOM, isn't wrapped.
- ASCII art and wide terminal output are wrapped too. To avoid that on a
  particular site, exclude the site in Stylus.

## License

[MIT](LICENSE)
