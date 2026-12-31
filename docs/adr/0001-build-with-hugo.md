# Build the site with Hugo

Hugo turns the Markdown and layouts into a directory of files. The move from Jekyll took out the Ruby build and moved the posts from `_posts/` to `content/posts/`. The names of the files no longer had to begin with a date.

That leaves the name free to say where an essay lives and the date free to say when it appears. Moving an essay to next Wednesday takes a change to its front matter. Its address stays the same. Changing generators again would mean accounting for the addresses and heading links the vault already writes.

## Considered Options

- **Keep Jekyll.** The old layouts and dated filenames would still work, along with the bundle needed to build them.
