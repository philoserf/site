# Let a post link straight to a PDF

A post can have a PDF beside its page or in place of it. In the second case Hugo lists the post without rendering it. The archive, home page, feed and `llms.txt` all ask `href.html` for the address. It returns the page when there is one and the file otherwise.

I can share the file before the post comes due. The publisher puts it under `static/pdf/`, so anyone with the address can read it as soon as the merge deploys. Only the listing waits for the post's date.

## Considered Options

- **Link the page everywhere.** That used to work. A listed post without a page has an empty permalink, easy to miss even in Start Here.
- **Offer the PDF only as a download from the page.** That works for an essay in both forms but requires an HTML page for every file.
