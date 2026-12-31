# Take Coder as a submodule

We put Hugo Coder back in charge of the layouts and checked it out under `themes/` as a git submodule. That took the copies of Coder's scripts, styles and templates out of the site. A new checkout needed one more step before Hugo could build it.

The site could still replace a part of the theme. We overrode the favicon partial to stop it asking for SVGs we didn't have. Keeping such a copy right as the theme changed was up to us.

[ADR 0006](0006-own-the-layouts.md) replaced the submodule.

## Considered Options

- **Import a Hugo module.** The first Hugo build took Coder this way. Go kept track of the version and had to be available to fetch it.
- **Keep a copy here.** We could trim it down, as we did with the language and dark mode controls. Bringing back upstream changes was then a hand edit.
