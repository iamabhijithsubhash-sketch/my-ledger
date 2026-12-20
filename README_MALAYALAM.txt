MY LEDGER V8 — SETUP NOTES

1. Upload the contents of this folder to a GitHub repository.
2. Enable GitHub Pages using the main/root folder. The site must use HTTPS.
3. Open the hosted site. Enter your Supabase Project URL and Publishable key.
4. Save connection, create an account, confirm your email, then login.
5. Never enter or upload the Supabase Secret key.

IMPORTANT
- The app uses Supabase Auth and the ledger_transactions / ledger_settings tables.
- The SQL migration must have completed successfully first.
- Cloud sync runs when the app is open and online; closed-app background sync is not guaranteed.
- Export backups regularly. Test with sample data before using real ledger entries.
- Set Supabase Authentication URL Configuration Site URL to the final HTTPS GitHub Pages URL before email confirmation testing.
