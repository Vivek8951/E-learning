
# E-learning

## Configuration

Copy `.env.example` to `.env` and set `VITE_SUPABASE_URL` and
`VITE_SUPABASE_PUBLISHABLE_KEY` for the Supabase project used by the app.
The publishable key is intended for browser use; protect data with Supabase
Row Level Security policies and never put a service-role key in frontend
configuration.

Copy `supabase/.env.example` to `supabase/.env.local`, fill in the provider
credentials, and load them as Supabase secrets:

```sh
supabase secrets set --env-file supabase/.env.local
```

For local Edge Function development, use
`supabase functions serve --env-file supabase/.env.local`.

Rotate any credentials that were previously committed. Removing a key from the
current source does not remove it from Git history or revoke it with its
provider.
