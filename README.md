# SKY VPN

SKY VPN is an independent SKY APPS product. Initial rollout planning focuses on Kalabo and Western Province, Zambia, with Airtel and MTN testing.

## Current verified status
- GitHub repository: initialized
- Cloudflare Pages project: created
- Supabase backend: existing project identified; database security audit started
- VPN gateway: **not configured**
- WireGuard tunnel: **not operational**
- Android app: **not built**
- Payments: **disabled**

The application must never show a connected state until a real WireGuard tunnel has been established and verified.

## Architecture
- Web hosting: Cloudflare Pages
- Backend: Supabase Auth and PostgreSQL
- VPN gateway: Linux host running WireGuard (not provisioned)
- Android client: Kotlin (planned)

Cloudflare Pages is web hosting, not a VPN gateway.

## Cost and security rules
- Prefer free tiers.
- Do not purchase servers, domains, or subscriptions without explicit approval.
- Never commit service-role keys, API tokens, WireGuard private keys, or credentials.
- Do not promise free/unlimited internet or bypass carrier billing.
- Test real tunnel operation on Airtel and MTN in Kalabo before launch.

## Roadmap
1. Review database schema and row-level security policies.
2. Deploy the web foundation to Cloudflare Pages.
3. Implement Supabase authentication and secure APIs.
4. Agree on a real gateway host and its cost before provisioning.
5. Configure WireGuard, routing, DNS, reconnects, and usage accounting.
6. Build and test the Android Kotlin client.
