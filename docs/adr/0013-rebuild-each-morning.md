# Have the Worker ask for a build each morning

The Worker calls its own deploy hook every morning. Hugo reads a post's date at midnight in Detroit. Any build after that can publish it. The morning run takes care of days when I push nothing.

The schedule now lives beside the build it starts. The hook's address is a secret, and a successful call means only that Cloudflare took the request. If the build fails, yesterday's site stays up and today's essay waits.

## Considered Options

- **Call the hook from almanac.** That kept the Worker free of code but put the site's schedule in another project.
- **Read dates at UTC midnight.** That was Hugo's default here. An evening push in Michigan could publish tomorrow's essay.
