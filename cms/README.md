# Curated live CMS snapshot

`live-content.json` is a content-only snapshot from the Cloudflare D1 database `statistics-learning-preview`, captured on 2026-12-03 at 23:35:15 UTC. The owner approved keeping this repository public for this update, so this file contains only content that was already published on the public learning site.

It includes:

- The EmDash `modules` collection definition and its 15 field definitions.
- All 16 module records that were published at capture time.
- The 16 corresponding CMS revisions.
- The primary English navigation menu and its three links.

It deliberately excludes administrator and author identities, user accounts, credentials, passkeys, API tokens, sessions, comments, audit logs, rate limits, AI-usage records, Cloudflare Access settings, and R2 binary objects. The snapshot contains no unpublished drafts. A scan for email addresses and common credential markers found none in the included content.

This is not a complete D1 backup and is not an import or restore file. Do not use it to overwrite production data. For disaster recovery, use Cloudflare's supported D1 backup/time-travel process and the site's documented release procedure.

## Refreshing the snapshot

1. Confirm the repository's visibility and that every record to be included is already public.
2. Export only the CMS tables needed for the public curriculum, then transform them through an explicit field allowlist. Never commit an unfiltered D1 export or its temporary signed download URL.
3. Include only records with `status: published`; omit user, author, authentication, session, analytics, and operational fields.
4. Check that module content and revision data parse correctly, inspect the diff, and scan for personal contact information and credentials before committing.
5. Update the capture timestamp in `live-content.json` and this README only after checking the resulting file.

The bundled `seed/seed.json` is the generated 42-module initial seed. This live snapshot has 16 CMS-managed published records; it complements the seed rather than replacing it.
