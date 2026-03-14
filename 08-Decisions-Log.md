## Decision
Use Cloudflare Pages + GitHub integration for the frontend

### Date
2026-03-14

### Reason
- Keeps deployment simple
- Works well with GitHub-based workflow
- Supports custom domain setup
- Good fit for a portfolio project
- Beginner-friendly but production-relevant

### Alternatives Considered
- Netlify
- Vercel
- Keeping old unclear setup without resetting

### Why Not Chosen
- I want a clean restart with a known deployment flow
- I already used Cloudflare earlier and want to reuse the same domain there if possible

### Impact
- GitHub becomes the source of truth
- Cloudflare Pages becomes the frontend deployment layer
- Domain setup must be verified in Cloudflare before final deployment