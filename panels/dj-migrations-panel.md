---
label: Migrations
tagline: Inspect migrations and preview their SQL
categories:
  - Database
  - Developer tooling
repository: https://github.com/taufanbudiman/dj-migrations-panel
maintainer: Taufan Budiman
first_release: 2026-12-04
screenshot:
  file: dj-migrations-panel.png
  alt: A migration detail page listing each operation with its summary and flags
highlights:
  - Applied, unapplied and missing migration counts per app
  - Every migration in apply order with status badges
  - Operation-level detail with irreversible and elidable flags
  - Read-only apply and unapply SQL preview
  - Detects migrations recorded in the database but missing on disk
---

See which apps have pending migrations and what each one will change, straight from the Django admin. The panel is strictly read-only: it shows migration status, every operation, and the SQL Django would run, but it never applies anything.

Use it to answer "is my deployment ready?" before you run `migrate`. SQL previews are generated the same way `manage.py sqlmigrate` does and are truncated at a configurable limit.
