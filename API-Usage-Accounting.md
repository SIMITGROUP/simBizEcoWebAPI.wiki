## Purpose
This page explains how third-party systems should call Accounting APIs in SimBiz 6 API V3.

## Base URL
- `https://<host>/api/v3`

## Authentication
All accounting endpoints are protected.

Required headers:
- `Authorization: Bearer <token>`
- `x-uid: <uid>`

## Date-Time Format
For filter parameters such as `updated_from` and `updated_to`, use:
- `YYYY-MM-DD HH:MM:SS`

## Pagination and All-Records Mode
- Standard list mode: use `page` + `per_page`.
- Optional all-records mode: `all=1` or `paginate=0`.
- For all-records mode, still pass `organization_id/org_code` and preferably `updated_from/updated_to`.
- Server may enforce a hard cap (recommended `5000` rows).

## Endpoint Summary
| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v3/accounting/reference/currencies` | GET | List currencies |
| `/api/v3/accounting/reference/countries` | GET | List countries |
| `/api/v3/accounting/reference/accounts` | GET | List chart of accounts |
| `/api/v3/accounting/credit-control/bypass/check` | POST | Validate bypass code |
| `/api/v3/accounting/credit-control/bypass-codes` | GET | List bypass code options |
| `/api/v3/accounting/journal-entries` | GET | List journal entries |
| `/api/v3/accounting/journal-entries` | POST | Create journal entry |
| `/api/v3/accounting/journal-entries/{id}` | GET | Get journal entry by id |
| `/api/v3/accounting/journal-entries/{id}/validate` | POST | Validate action before void/delete |
| `/api/v3/accounting/journal-entries/{id}/confirm` | POST | Confirm journal entry |
| `/api/v3/accounting/journal-entries/{id}/void` | POST | Void journal entry |
| `/api/v3/accounting/journal-entries/{id}` | DELETE | Delete journal entry |
| `/api/v3/accounting/official-receipts` | GET | List official receipts |
| `/api/v3/accounting/official-receipts` | POST | Create official receipt |
| `/api/v3/accounting/official-receipts/{id}` | GET | Get official receipt by id |
| `/api/v3/accounting/official-receipts/multi` | POST | Create official receipts in batch |
| `/api/v3/accounting/official-receipts/{id}/void` | POST | Void official receipt |
| `/api/v3/accounting/official-receipts/void-multi` | POST | Void official receipts in batch |
| `/api/v3/accounting/payment-vouchers` | GET | List payment vouchers |
| `/api/v3/accounting/payment-vouchers/{id}` | GET | Get payment voucher by id |
| `/api/v3/accounting/reports/debtors-aging` | GET | Debtors aging report |
| `/api/v3/accounting/reports/creditors-aging` | GET | Creditors aging report |
| `/api/v3/accounting/recurring-invoices/generate` | POST | Generate recurring invoices |

## Response Pattern
- List endpoints return `data` as an array and `meta.pagination`.
- Detail endpoints return `data` as one object and `meta` as an empty object.

## 1) List Journal Entries
### Request
`GET /api/v3/accounting/journal-entries`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `page` | int | No | default `1` |
| `per_page` | int | No | default `50`, max `200` |
| `all` / `paginate` | string | No | `all=1` or `paginate=0` to request non-paginated response |
| `document_no` | string | No | exact document no |
| `document_status` | string | No | exact status |
| `date_from` | date | No | document date start |
| `date_to` | date | No | document date end |
| `updated_from` | datetime | No | updated range start |
| `updated_to` | datetime | No | updated range end |
| `organization_id` / `org_id` | string | No | org filter by id |
| `organization_code` / `org_code` | string | No | org filter by code |

### Example cURL
```bash
curl -G "https://<host>/api/v3/accounting/journal-entries" \
  --data-urlencode "page=1" \
  --data-urlencode "per_page=20" \
  --data-urlencode "updated_from=2026-01-01 00:00:00" \
  --data-urlencode "updated_to=2026-12-31 23:59:59" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support"
```

## 2) Create Journal Entry
### Request
`POST /api/v3/accounting/journal-entries`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/accounting/journal-entries" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -d '{
    "organization_code": "BHH",
    "branch_code": "HQ",
    "country_code": "MY",
    "headerarr": {
      "document_date": "2026-04-10",
      "document_status": "CO",
      "document_title": "V3 JE Test"
    },
    "linearr": [
      {
        "accounts_code": "1100-000",
        "debitamt": 100,
        "debitamt_local": 100,
        "currency_code": "MYR",
        "currency_rate": 1
      },
      {
        "accounts_code": "4100-000",
        "creditamt": 100,
        "creditamt_local": 100,
        "currency_code": "MYR",
        "currency_rate": 1
      }
    ]
  }'
```

## 3) Validate / Confirm / Void / Delete Journal Entry
### Validate
```bash
curl -X POST "https://<host>/api/v3/accounting/journal-entries/<id>/validate" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -d '{"action":"void"}'
```

### Confirm
```bash
curl -X POST "https://<host>/api/v3/accounting/journal-entries/<id>/confirm" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -d '{}'
```

### Void
```bash
curl -X POST "https://<host>/api/v3/accounting/journal-entries/<id>/void" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -d '{"document_reason":"Void from API V3"}'
```

### Delete
```bash
curl -X DELETE "https://<host>/api/v3/accounting/journal-entries/<id>" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -d '{}'
```

## 4) Official Receipts (Single and Multi)
### List Official Receipts
```bash
curl -G "https://<host>/api/v3/accounting/official-receipts" \
  --data-urlencode "updated_from=2026-01-01 00:00:00" \
  --data-urlencode "updated_to=2026-12-31 23:59:59" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support"
```

### Create Single Official Receipt
```bash
curl -X POST "https://<host>/api/v3/accounting/official-receipts" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -d '{
    "organization_code": "BHH",
    "branch_code": "HQ",
    "country_code": "MY",
    "headerarr": {"payment_method":"CASH","payment_account":"1100-000"},
    "linearr": []
  }'
```

### Create Multi Official Receipts
```bash
curl -X POST "https://<host>/api/v3/accounting/official-receipts/multi" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -d '{"data":[{...},{...}]}'
```

### Void Multi Official Receipts
```bash
curl -X POST "https://<host>/api/v3/accounting/official-receipts/void-multi" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -d '{"document_ids":["<id1>","<id2>"],"document_reason":"Batch void"}'
```

## 5) Aging Reports
### Debtors Aging
```bash
curl -G "https://<host>/api/v3/accounting/reports/debtors-aging" \
  --data-urlencode "till_date=2026-04-10" \
  --data-urlencode "currency_code=MYR" \
  --data-urlencode "document_type=SI" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support"
```

### Creditors Aging
```bash
curl -G "https://<host>/api/v3/accounting/reports/creditors-aging" \
  --data-urlencode "till_date=2026-04-10" \
  --data-urlencode "currency_code=MYR" \
  --data-urlencode "document_type=PI" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support"
```
