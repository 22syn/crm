# Client spec: הר סיני הפקות (Har Sinai Productions)

> Read this before changing anything specific to this client. `TBD` = not known, ask Kobi.

## Identity
- **Module:** `ad_agency`
- **Language / direction:** he (RTL); header and breadcrumb are Hebrew in Hebrew areas
- **Environment:** shared Xsheva demo Supabase project (`fbtnhhurjwizcrmcisci`). Demo data only, no real client data (memory 2026-11-03).
- **Users and roles:** `ori@harsinai.co.il` — ad_agency user only. `kobi@xsheva.com` — ad_agency admin only (since 2026-11-09), used to demo Har Sinai's own view. Super admin is a separate account.
- **Status:** demo, meeting not yet scheduled.

## What is customised (and where it lives)
| Customisation | Mechanism | Flag key | Code location |
|---|---|---|---|
| Name, logo, colour, sender email | `company_settings` row for module `ad_agency` | n/a | `src/lib/branding.ts`, `useCompanySettings` |
| Hebrew UI | `company_settings.language = 'he'` | n/a | `src/lib/locale.ts` |
| Feature flags | `company_settings.features` | TBD (read the row; not checked, Supabase was paused 2026-12-02) | `src/lib/featureFlags.ts` |
| Ad agency pages (clients, projects, tasks, items) | module | n/a | `src/pages/ad-agency/`, `src/components/ad-agency/` |

## Not customised (do not "improve" for this client)
- Shared shells: `EntityPageShell`, `EntityKanban`, `EntityToolbar`. A change there also changes the leads module.
- Leads/CRM data and pages must stay invisible to this client (module isolation).

## Open requests from the client
- None recorded. TBD (ask Kobi) before the meeting.

## Decisions
| Date | Decision | Why |
|---|---|---|
| 2026-12-04 | Removed the kanban column ⋯ menu (PR #22) | Its two items did nothing; looked broken in a demo. Rebuild only if the client asks. |
