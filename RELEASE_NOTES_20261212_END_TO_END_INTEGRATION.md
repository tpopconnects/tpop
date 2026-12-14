# KOL IDS — End-to-End Workflow Integration

## Added
- Discover, Manage KOL, and Content & Learning workspace routes.
- Supabase CRUD for creator social accounts, data provenance, discovery jobs, assignments, deliverables, events, attendance, published content, metric snapshots, affiliate tracking, costs and learning.
- Campaign completion automatically enqueues a discovery job.
- Assignment and deliverable status update controls.
- Business Impact displays separate affiliate and additional cost totals to avoid double counting.
- Tenant-link validation triggers protect relationships across organizations.

## Preserved
- Existing Campaign, Audience, Creators, Decision, Performance, Business Impact, Reports and Campaign History routes and underlying tables.
- Existing creator decisions and performance observations are not migrated, deleted or overwritten.
- No @handle search or unauthorized scraping added.

## Not yet live
- No approved creator-data provider credentials or worker are included. Jobs queue but are not executed.
- No automatic platform metric sync is claimed.
- New content metric snapshots are not silently copied into the existing prediction ledger.
- Supabase migration execution and authenticated browser/RLS tests must be completed in the target project.
