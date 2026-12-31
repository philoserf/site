# Load only what a page uses

An ordinary essay needs no script. A page with `math: true` gets KaTeX. Hugo can tell for itself when a page uses the Mermaid or callout shortcode, so it includes the diagram script or the callout stylesheet just there.

The shortcodes came from the publisher. The site kept its own loader for Mermaid. We give the browser a version and a hash to check, so changing versions takes a new hash too.

## Considered Options

- **A site-wide math switch.** One setting covered every formula, but turning it on sent KaTeX to every reader.
- **Always include the callout styles.** That saved a check in the template and sent the styles to pages without callouts.
- **Import Mermaid directly.** The old module import was shorter. It gave the browser no integrity hash to check.
