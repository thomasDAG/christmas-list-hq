# Christmas List HQ

A shared Christmas gift planner for families: wish lists, who each gift is from (Santa, parents, siblings, stockings), what's bought, budgets and reimbursements. Each household has its own private list; spouses sign in with their own email and share it live.

- **App:** a single static page (`index.html`), no build step
- **Data and sign-in:** Supabase (email sign-in links, Postgres with row-level security per household, realtime sync)
- **Hosting:** Vercel, deployed from this repo
