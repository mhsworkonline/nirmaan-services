# Nirmaan Services website: project memory

- Company site for **Nirmaan Services** (owner's software company) at **nirmaanservices.com**. Placeholder one-pager for now; a full website may be built later.
- **Completely separate** from CommunityCricketHub (`c:\claude-folder\community-cricket-hub`): no shared code, servers, database or Vercel/Supabase accounts. Never touch that project from here.
- Flagship product shown: **CommunityCricketHub** (its own domain communitycrickethub.com; product page there only after the league ends 27 Dec 2026). Featured work: Lanedar Premier League 2026 (spelling **Lanedar**).
- Plain static site in `public/` (Cloudflare build output directory = `public`; nothing else is served): `index.html` (all CSS/JS inline, Google Fonts only) + `favicon.svg`. No build step, no framework.
- Hosting: **Cloudflare Pages** (free, commercial use allowed), connected to github.com/mhsworkonline/nirmaan-services, branch `main`; every push publishes. Domain registered at **GoDaddy**, nameservers moved to Cloudflare. Not Vercel Hobby (non-commercial only).
- Contact: **contact@nirmaanservices.com** only (Cloudflare Email Routing → owner's Gmail). No phone number on the site.
- Design (owner-approved 27 Nov 2026): teal + gold + coral, **no blue/purple**; light + dark themes with a toggle; wordmark "Nirmaan Services" with capital N; app screens drawn in HTML with sample Jain names, never real player data or photos.
- Rules: commit locally; **never push without the owner's yes**. Keep it lean; no unrequested features. Commits end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
