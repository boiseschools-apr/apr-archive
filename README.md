# AP Research Archive (Boise Senior High School)

The public website for the Boise High AP Research archive, served by GitHub Pages at apr.boiseschools.org.

## How it works

- `index.html` is the whole site: one static page with no build step.
- The page reads its papers from a public Google Sheet ("AP Research Archive – Public Site Data").
- That sheet is written by **AP Research Archive → Publish changes** in the private database Sheet, and again by the nightly auto-publish.
- It only ever contains approved papers and public columns: ID, title, discipline, topic, keywords, research question, category, method, summary, school year, pages and PDF link. Author names and notes never leave the private Sheet.
- To change what's on the site, edit the private Sheet and run Publish. Nothing in this repo needs to change.

## Custom domain

1. District IT adds a CNAME record for `apr.boiseschools.org` that points to `spasecases.github.io`.
2. In this repo, go to Settings → Pages → Custom domain and enter `apr.boiseschools.org`.
3. Once the DNS check passes, tick "Enforce HTTPS".
