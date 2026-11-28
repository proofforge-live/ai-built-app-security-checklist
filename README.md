# AI-built app security checklist

A plain-English checklist for apps built with Lovable, Bolt, Replit, Cursor, v0 and other AI tools. Each item is something a stranger can try against your live site. Run through it before you launch, and again after big changes.

Maintained by [ProofForge](https://proofforge.live), which offers a free outside scan of your live URL.

## 1. Secrets

- [ ] Search your deployed JavaScript for `sk_live`, `service_role`, `AKIA`, `-----BEGIN` and `Bearer `.
- [ ] Anything with a public prefix (`NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_`) is shipped to every visitor. Never put a secret there.
- [ ] Rotate any key that was ever committed or pasted into a chat.

## 2. Data access (Supabase, Firebase)

- [ ] Row Level Security is on for every table in an exposed schema, with real policies.
- [ ] Firestore and Storage rules do not say `allow read, write: if true`.
- [ ] Functions marked `SECURITY DEFINER` check who is calling.
- [ ] Realtime channels that carry private data are private, with policies on `realtime.messages`.
- [ ] Test with a second account: can user B read user A's rows?

## 3. Login and API routes

- [ ] Every API route and server action checks the session itself. Middleware alone is not enough.
- [ ] Request each API route with no cookie. It should return 401, not data.
- [ ] Admin pages check the role on the server.

## 4. Exposed files and endpoints

- [ ] `/.env`, `/.git/config`, backups and source maps are not reachable.
- [ ] Debug and admin routes are removed or protected.
- [ ] Error responses do not print stack traces or connection strings.

## 5. Webhooks and payments

- [ ] Verify the signature of every webhook with the raw body before reading the event.
- [ ] Store processed event IDs so a retry does not run twice.

## 6. Browser basics

- [ ] CORS allows only your own origins, not `*` with credentials.
- [ ] Cookies are `Secure`, `HttpOnly` and `SameSite`.
- [ ] HTTPS everywhere, with a redirect from HTTP.

## Check it from the outside

[Run the free ProofForge scan](https://proofforge.live) on your live URL. It looks at your public site the way a stranger would and reports pass, fail or inconclusive for each check, so you know what was confirmed and what it could not see. It is passive and never signs in, so it cannot test your policies or cross-user access. Use the two-account test above for that.

- Pricing (one-time reports from $9): https://proofforge.live/pricing
- MCP server, so your AI agent can check before it deploys: https://proofforge.live/mcp-server
- Guides: https://proofforge.live

## License

CC0. Copy, adapt and share.
