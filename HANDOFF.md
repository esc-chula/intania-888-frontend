# 888 web: shutdown (Dec 2026) and handoff

Overview for the whole system: `esc-chula/intania-888-backend` → `HANDOFF.md`.

## Current state

- `888.intania.org` shows a static "see you next year" page from the Vercel
  project `tech-esc-68/intania-see-you-next-year`. Its source is the orphan
  branch `see-you-next-year` in this repo (no shared history with `main`);
  that branch's README has the deploy and domain steps.
- Cloud Run service `intania888-web` still exists with ingress=internal.
- The **Deploy to Cloud Run** workflow is disabled; **CI** still runs.

## Bringing it back

The 888 API must be live first (`https://888-api.intania.org/readyz`).

**Planned for next year: host this frontend on Vercel instead of Cloud Run.**
Build settings to carry over: `NEXT_PUBLIC_API_BASE_URL=https://888-api.intania.org/api/v1`,
`NEXT_PUBLIC_AUTH_CLIENT_ID=intania-888-web`, and
`NEXT_PUBLIC_INTANIA_GAMES_URL=https://groupwar.intania.org` (today a GitHub
Actions variable; set it as a Vercel environment variable instead). The repo
root is the Next.js app. The 888 API's auth registry and CORS settings must allow the
final web origin. Then point `888.intania.org` at the new project (see the
Vercel note in the overview) and delete `intania888-web` and its deploy setup.

To use Cloud Run again instead:

```sh
gh workflow enable deploy.yml -R esc-chula/intania-888-frontend
# merge to main or run "Deploy to Cloud Run" manually; the deploy sets --ingress=all itself, then:
gcloud beta run domain-mappings create --service=intania888-web \
  --domain=888.intania.org --region=asia-southeast1 --project=intania-888
```

The mapping needs `intania.org` verified in Search Console for your Google
account (see the overview). In Cloudflare, change CNAME `888` to
`ghs.googlehosted.com` (DNS only) and remove the domain from the Vercel
shutdown project. The certificate takes about 15–60 minutes.
