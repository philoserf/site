# Build the queue and the live site

Run Hugo twice and fail on a warning either time. The first pass includes drafts and future posts in memory. A mistake in next month's essay can then fail the pull request that brings it here. The second pass builds what readers can see.

The first pass can succeed where the second fails. Put tomorrow's essay in Start Here and Hugo can find it on the first pass. On the second the home page has a link to a missing essay and the build stops. That's why `task check` runs both passes too.

## Considered Options

- **Build only what's due.** The old check was quicker. An error in a queued post could wait for an unattended morning build.
- **Leave warnings to the build log.** A Hugo deprecation wouldn't hold up publication, but Hugo could leave raw HTML out of an essay and still ship it.
