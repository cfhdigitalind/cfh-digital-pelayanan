# CFH DIGITAL IND — Portal Pelayanan Publik

Cloudflare Workers + D1, repository terpisah dari reserv-sawah.

Features: public reservation form, unique reservation code, status lookup, admin login, reservation list and status updates.

## Cloudflare setup
1. Import this GitHub repository into Workers & Pages.
2. Create D1 database `cfh-digital-pelayanan-db`, replace `PASTE_DATABASE_ID_HERE` in wrangler.toml with its ID.
3. Execute schema.sql in D1 Console.
4. Add Worker secrets `ADMIN_PASSWORD` and `SESSION_SECRET` (random 32+ characters).
5. Deploy. Configure D1 binding name DB; assets binding ASSETS is configured in wrangler.toml.
6. Visit the assigned workers.dev URL.

Never commit credentials.