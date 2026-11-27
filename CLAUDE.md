# Nirmaan Services website: project memory

- Company site for **Nirmaan Services** (owner's software company) at **nirmaanservices.com**. Placeholder one-pager for now; a full website may be built later.
- **Completely separate** from CommunityCricketHub (`c:\claude-folder\community-cricket-hub`): no shared code, servers, database or Vercel/Supabase accounts. Never touch that project from here.
- Flagship product shown: **CommunityCricketHub** (its own domain communitycrickethub.com; product page there only after the league ends 27 Dec 2026). Featured work: Lanedar Premier League 2026 (spelling **Lanedar**).
- Plain static site in `public/` (Cloudflare build output directory = `public`; nothing else is served): `index.html` (all CSS/JS inline, Google Fonts only) + `favicon.svg`. No build step, no framework.
- Hosting: **Cloudflare Worker with static assets** (`wrangler.jsonc` → serves only `public/`; free, commercial use allowed; dashboard: Workers & Pages → nirmaan-services), connected to github.com/mhsworkonline/nirmaan-services, branch `main`; every push publishes. Domain registered at **GoDaddy**, nameservers moved to Cloudflare. Not Vercel Hobby (non-commercial only).
- Contact: **contact@nirmaanservices.com** only (Cloudflare Email Routing → owner's Gmail). No phone number on the site.
- Design (owner-approved 27 Nov 2026): teal + gold + coral, **no blue/purple**; light + dark themes with a toggle; wordmark "Nirmaan Services" with capital N; app screens drawn in HTML with sample Jain names, never real player data or photos.
- Rules: commit locally; **never push without the owner's yes**. Keep it lean; no unrequested features. Commits end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

## Setup status (27 Nov 2026)
- Done: page built and approved; pushed to GitHub `main`.
- Owner to do, in order (help with screenshots if a screen looks different):
  1. Cloudflare (free): Add a domain → nirmaanservices.com → Free plan → copy the 2 nameservers.
  2. GoDaddy: My Products → nirmaanservices.com → DNS → Nameservers → Change → "I'll use my own nameservers" → paste both → save (minutes to hours).
  3. Cloudflare → Workers & Pages → Create → Pages → Connect to Git → GitHub (allow only this repo). Framework None, build command empty, build output directory `public` → Save and Deploy.
  4. Pages project → Custom domains → nirmaanservices.com and www.nirmaanservices.com.
  5. Email → Email Routing → enable → contact@nirmaanservices.com → owner's Gmail → verify via the email Cloudflare sends.
- After that: check the live site on the phone (both themes); later a share picture (og image) for WhatsApp previews; after 29 Nov, maybe real (mock-data) screenshots.
