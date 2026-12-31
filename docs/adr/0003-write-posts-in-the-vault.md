# Write posts in the vault

I edit a post in Obsidian. The vault sends the Markdown Hugo needs by pull request. The Obsidian Publisher plugin did that first and `publish.py` does it now. A correction made in `content/posts/` lasts only until the vault sends the post again.

We once held up deployment for a workflow here to fix Markdown headings. It could commit a second edit to strip a duplicate title. Today a change to what comes across belongs with the publisher, even when the first sign of trouble is on the site.

## Considered Options

- **Edit posts here.** The original posts lived here. Keeping a correction here now means making it in the vault too.
- **Rewrite posts on arrival.** A single workflow could fix a whole batch, but every delivery had to pass through it before deployment.
