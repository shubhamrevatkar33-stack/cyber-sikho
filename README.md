# NOVATRIX DIGITAL — GitHub Upgrade

This package is a visual/content upgrade for the existing `cyber-sikho` repository.

## Files
- `index.html` — NOVATRIX DIGITAL responsive public website.
- `admin.html` — rethemed Supabase project manager, retaining the repository's existing auth flow and `is_cyber_sikho_admin` RPC.
- `NOVATRIX_DIGITAL_Portfolio.pdf` — company portfolio PDF.

## Existing backend dependency
The admin panel and dynamic project list expect the existing Supabase project and table:
- `projects` with columns used by the existing site: `id`, `title`, `description`, `github_url`, `image_url`, `is_published`, `created_at`, `updated_at`.
- Supabase Auth enabled.
- RPC function `is_cyber_sikho_admin()` returns boolean true only for approved admin users.
- Row Level Security policies permit public read of published projects and admin-only create/update/delete.

The existing publishable/anon key is public by design and is present in the current repository. Never add a Supabase service-role key to frontend files.

## Apply safely
1. Create/use a separate branch named `novatrix-digital`.
2. Keep the old `main` branch unchanged as rollback.
3. Replace the root `index.html` and `admin.html` with these versions on the new branch.
4. Confirm GitHub Pages is configured to deploy the intended branch/root folder.
5. Test the public site and admin login, then test create/edit/delete with a non-critical test project.

## Important
- The previous website's admin backend uses the legacy function name `is_cyber_sikho_admin`; this package intentionally retains it so the existing Supabase setup can continue working.
- Leadership photos were not embedded in this package; the page currently uses initials placeholders. Add the approved portrait files and update the `.portrait` blocks before public launch.
- The listed phone numbers were supplied by the site owner. Confirm consent before publishing personal contact details publicly.
- No software can be guaranteed crash-proof. This is a static frontend starter with defensive error handling, not a formal security audit. Verify RLS policies, admin authorization, HTTPS, backups and deployment settings before production.
