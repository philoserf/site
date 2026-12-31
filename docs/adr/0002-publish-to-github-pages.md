# Publish to GitHub Pages

GitHub Actions built the site and handed the contents of `public/` to GitHub Pages. A push to main supplied new writing. A daily run of the same workflow could publish an essay already there when its date came round.

That put the schedule, the build and the handoff to Pages in one file. Running Hugo at home gave me the files. It took a run on GitHub to publish them.

[ADR 0012](0012-deploy-with-workers-builds.md) replaced the Pages workflow.

## Considered Options

- **Build on push alone.** This was how the workflow started. An essay committed a week early could wait past its date for the next push.
