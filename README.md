# Big Kahuna

Weekly fake-money sports betting league for the crew. Single-file PWA on GitHub Pages, Supabase backend.

- Everyone gets 1,000 bucks every Monday; most profit by Sunday night (5+ bets, 500+ wagered) takes the $20/week pot.
- Odds and scores come from The Odds API via the `sync` Supabase Edge Function on a pg_cron schedule.
