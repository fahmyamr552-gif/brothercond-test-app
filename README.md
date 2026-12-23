# BrotherCond – TEST application (not production)

This repository publishes the BrotherCond **TEST** frontend on GitHub Pages.

- Connects only to the Supabase TEST project `wkjhnsbyielaqrygcumo` (with its public anon key, which is designed to be public).
- Contains no database scripts, passwords, service keys, backups or business data. All data lives in the TEST database behind the app's own login.
- Accounting rules K1–K3 shown in the app are provisional, pending the accountant's approval.
- This is not the live system. The live system is unaffected by anything here.

## Versions
- `/` — redesigned interface («هواء نقي»), same database functions, roles and accounting rules.
- `/classic/` — the previous working TEST interface, kept unchanged as a backup (commit 755e568).

Both connect only to the TEST project `wkjhnsbyielaqrygcumo`. Neither is approved for production.
