# NIGHTMARKET

Nigeria-scoped darkweb-style marketplace. PHP 8.1+, MySQL 8, Bitcoin Core RPC.

## Install
1. `mysql -u root -p -e "CREATE DATABASE nightmarket CHARACTER SET utf8mb4"`
2. Import `install/schema.sql` then `install/seed.sql`.
3. Create a MySQL user with only SELECT/INSERT/UPDATE/DELETE on that database.
4. Fill `config/config.php` (DB creds, RPC creds, `base_path`).
5. `chmod 750 storage storage/*` and make them writable by PHP.
6. Point the docroot at the project root (`.htaccess` routes to `public/`).
7. Set a fresh admin password hash in `users`.
8. Log in as admin → Settings → set your **owner BTC wallet** and NGN/BTC rate.
9. Add a `cron_token` setting and schedule:
   `*/2 * * * * php /path/cron/settle.php`

## Money flow
- Checkout quotes BTC at the admin rate and issues a fresh address.
- `settle.php` watches addresses, requires N confirmations, writes the ledger.
- Split = one `sendmany` with seller payout + your 5% wallet as outputs.
- `split_mode=on_delivery` holds funds in escrow until delivery is marked.

## Security
Prepared statements only, CSRF on every POST, `password_hash`, session
regeneration, idle timeout, CSP + HSTS, upload MIME sniffing, ID docs stored
outside the docroot, rate limiting, full audit log.

## Before going live
- TLS + `secure` cookies, disable `display_errors`.
- Separate hot wallet with a low balance; sweep to cold storage.
- Daily `mysqldump` offsite.
- Add TOTP for admin accounts.