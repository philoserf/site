# Own the layouts

The site supplies all its layouts. We brought them over from the staging repository with their styles and archetypes, leaving the essays in place. This replaced [ADR 0004](0004-use-coder-as-a-submodule.md).

The home page, the archive and an essay share one page shell. I can change what goes into every page by reading and editing that one file. If Hugo changes what a template can say, as it did with the move from `languageCode` to `locale`, the repair is mine too.

## Considered Options

- **Stay with Coder.** Upstream maintained the common parts, but each local override depended on how Coder divided them up.
- **Copy the theme again.** That gave us control once before, along with all the parts we then had to cut out.
