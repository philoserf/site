# Redirect retired posts by hand

When a piece has a successor I can send its old address there with a permanent redirect in `static/_redirects`. Two old addresses now lead to the same piece. The Cayman Ball post leads off site. A piece withdrawn without a replacement can return 404.

A rename in the vault doesn't arrange any of this. One cleanup removed 167 duplicate posts left by renames. Even a rule written by hand needs looking after. When I took down the poems I took out a redirect to one of them too.

## Considered Options

- **Pass note aliases to Hugo.** We tried this. Hugo took “Adulthood as Latent Capacity” literally as a path, spaces and all. A page alias works when we give it the actual old path.
- **Leave the old file.** The link still works, but the archive can list the same essay twice and only one copy gets the next correction.
