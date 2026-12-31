# Fetch the plan at build time

Hugo fetches my .plan from plan.cat when it builds the site. I write it once with `plan-push`. The copy here can lag until the next morning's build.

If the fetch fails or returns something other than text, the page links to plan.cat instead. A problem there can cost me the copy here for a day. It can't hold up an essay due that morning.

## Considered Options

- **Require a successful fetch.** Every published copy would have text, at the cost of making the whole site's release depend on plan.cat.
