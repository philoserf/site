# Build the contact card with the home page

Hugo makes the vCard, web manifest and `llms.txt` as other forms of the home page. My name and contact details live in `hugo.yaml`. The motto on the card comes from the same partial as the one on the page.

We once had to go back and fix stale dates in the vCard and `humans.txt`. The card now takes its revision time from the build. It catches a change to the configuration even when no page changed, at the cost of a new revision every morning even when nothing changed.

## Considered Options

- **Keep static files.** Easy to read and copy, but each carried its own copy of facts already on the site.
- **Date the card by the last page edit.** A quiet day would leave the card alone. A change of phone number alone would do the same.
