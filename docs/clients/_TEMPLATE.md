# Client spec: <client name>

> One file per client. Agents read this BEFORE touching anything client-specific.
> Unknown = write `TBD (ask Kobi)`. Never guess.

## Identity
- **Module:** `leads` | `ad_agency` | other (see `COMPANY_MODULES` in `src/lib/branding.ts`)
- **Language / direction:** he (RTL) | en
- **Environment:** shared demo project (`fbtnhhurjwizcrmcisci`) or own Supabase project (ref: …)
- **Users and roles:** who signs in, which module role (never the deprecated `role`)
- **Status:** demo | pilot | live. Real client data? yes/no

## What is customised (and where it lives)
| Customisation | Mechanism | Flag key | Code location |
|---|---|---|---|
| e.g. budget approval step | feature flag | `budget_approval` | `src/components/<module>/client/<client>/` |

Mechanisms, in order of preference: branding in `company_settings` → feature flag in `company_settings.features` → client folder behind a flag. Shared components stay untouched.

## Not customised (do not "improve" for this client)
- …

## Open requests from the client
- [ ] request, date, who asked

## Decisions
| Date | Decision | Why |
|---|---|---|
