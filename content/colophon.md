---
title: Colophon
eyebrow: "How it's made"
description: "How this site is designed, set, written, and built."
lastmod: 2026-12-16
---

## Design

The palette is alpine: snow, slate, and denim. The site follows your device between light and dark, and the dark scheme keeps the same blues against night slate. Pages are plain HTML and CSS with no theme underneath, and no script runs on a page unless it needs one.

## Typefaces

Text and headings are set in your device's own serif: New York on Apple devices, then Iowan Old Style, Charter, Georgia, or Cambria. Navigation and small labels use the system sans-serif, and code the system monospace. No webfonts are served, with one exception: a page with mathematics loads [KaTeX](https://katex.org/), which brings its own fonts to set the equations.

## Writing

Every essay begins as a note in my [Obsidian](https://obsidian.md/) vault. A script turns a finished note into a page for this site and opens a pull request; the essay goes live when that request merges.

## Tools

The pages are built with [Hugo](https://gohugo.io/), with [Task](https://taskfile.dev/) running the build and checks and [Bun](https://bun.com/)’s formatter tidying the source. Diagrams are drawn by [Mermaid](https://mermaid.js.org/) on the pages that have them. A [Cloudflare Worker](https://workers.cloudflare.com/) serves the built site and rebuilds it each morning, so a post dated ahead appears on its day. The source is on [GitHub](https://github.com/philoserf/site).

## License

The writing is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), and the source code under the MIT License. The [tools I use]({{< relref "uses" >}}) day to day have their own page.
