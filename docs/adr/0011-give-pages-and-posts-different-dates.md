# Give pages and posts different dates

I give a post a publication date and a standing page a last edit. When the two reading lists moved out of posts, each kept its date as `lastmod` and its old address as an alias. Editing a list doesn't make it a new essay. Only posts go into the home feed.

A hand-set `lastmod` wins. For posts the vault leaves it out and Hugo takes the last commit that changed the file. A batch can give a hundred essays the same edit time. A queued essay can even arrive before its publication date. We report a modification only if it came later, and the sitemap takes the later date.

## Considered Options

- **Let Hugo infer which pages have dates.** Hugo fills in a missing date from the last edit. Updating Now could put it at the top of the feed.
- **Take git's word for every edit.** That saves me dating the reading lists, but reformatting a file can make an unchanged list look current.
