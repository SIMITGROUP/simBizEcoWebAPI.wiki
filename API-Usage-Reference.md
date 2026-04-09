# API Usage Reference

This section is for third-party integrators.

## Base URL
- Production example: `https://herbal-simbiz-ben.happydev.simitgroup.com/api_v3.php`

## Usage Pages by Module/Topic
- [Auth and System Usage](API-Usage-Auth-System)
- [Business Partner Usage](API-Usage-Business-Partner)
- [Customer Service Usage](API-Usage-Customer-Service)
- [Sales Usage](API-Usage-Sales)
- [Purchase Usage](API-Usage-Purchase)
- [Inventory Usage](API-Usage-Inventory)

## Common Conventions
- All protected endpoints require:
  - `Authorization: Bearer <token>`
  - `x-uid: <uid>` (or `uid` as request input)
- Standard pagination:
  - `page`, `per_page`
- Date-time range for list/document endpoints:
  - `updated_from`, `updated_to`
- Organization filters supported on related list APIs:
  - `organization_id` / `org_id`
  - `organization_code` / `org_code`
- Detail by ID endpoints do not require updated range filters.
