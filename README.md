# "See you next year" page

Static page shown on `888.intania.org` and `groupwar.intania.org` while
Intania 888 and Group War are shut down between events (first used Dec 2026).
On `groupwar.*` hosts it also shows "Intania Games · Group War".

This branch is an orphan: it shares no history with `main` and holds only the
page. For the shutdown and how to bring the services back, see `HANDOFF.md` in
`esc-chula/intania-888-backend`.

## Files

- `index.html`: the page (inline CSS and a small hostname script)
- `logo.svg`: Intania 888 logo
- `fonts/`: self-hosted IBM Plex Sans Thai, SIL OFL 1.1 (`fonts/OFL.txt`)
- `vercel.json`: every path serves `index.html`, so old links land here
- `.vercelignore`: keeps this README and local files off the site

## Deploy

Vercel project `tech-esc-68/intania-see-you-next-year` (TECH ESC team). It is
not connected to GitHub; deploy with the CLI from a checkout of this branch:

```sh
git switch see-you-next-year   # or: git worktree add ../syny see-you-next-year
vercel link --yes --project intania-see-you-next-year --scope tech-esc-68
vercel deploy --prod --scope tech-esc-68
```

## Domains

`888.intania.org` and `groupwar.intania.org` are CNAMEs to
`cname.vercel-dns.com` (DNS only) in Cloudflare.

`intania.org` is verified under a different Vercel team, so `vercel domains add`
fails with `domain_not_owned`. Add a domain through the project's
**Settings → Domains** (or `vercel api /v10/projects/<id>/domains -X POST -F name=<domain>`),
then add the `_vercel` TXT record it asks for **next to** the existing `_vercel`
records in Cloudflare. Never replace those.

To bring a service back, point its CNAME back to Cloud Run or its new host,
then remove the domain from this project.
