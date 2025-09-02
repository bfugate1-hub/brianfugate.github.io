# brianfugate.github.io

A lightweight personal site for Brian S. Fugate. Fast to edit, easy to index.

## Files
- index.html: edit bio, roles, accomplishments, sections
- publications.json: add or edit publications
- robots.txt and sitemap.xml: help search engines crawl
- .github/workflows/orcid_sync.yml: optional ORCID sync

## Publish
1. Create a public repo named **brianfugate.github.io**.
2. Upload these files and commit.
3. Settings → Pages → Build from branch → `main` and `/root`.
4. Visit https://brianfugate.github.io

## Search Console
- Add property `https://brianfugate.github.io`
- Verify with HTML tag
- Use URL Inspection to request indexing

## Optional: auto-sync publications from ORCID
- Repo Settings → Secrets and variables → Actions → New secret
- Name: `ORCID_ID`, Value: your ORCID iD like `0000-0000-0000-0000`
- Enable GitHub Actions. The workflow writes to publications.json weekly.
