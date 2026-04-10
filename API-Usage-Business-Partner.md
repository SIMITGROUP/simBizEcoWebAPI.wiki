# API Usage - Business Partner

## Purpose
This page explains how third-party systems should call Business Partner APIs in SimBiz 6 API V3.

## Base URL
- `https://<host>/api/v3`

## Authentication
All Business Partner endpoints are protected.

Required headers:
- `Authorization: Bearer <token>`
- `x-uid: <uid>`

Token endpoint:
- `POST /api/v3/token` (see `API-Usage-Auth-System.md`)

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
| `/api/v3/business-partners` | GET | List business partners |
| `/api/v3/business-partners/{id}` | GET | Get business partner by id |
| `/api/v3/business-partners/by-no/{bpartnerNo}` | GET | Get business partner by business partner no |
| `/api/v3/business-partners` | POST | Create business partner |
| `/api/v3/business-partners/{id}` | PATCH | Update business partner |

## Response Pattern
- List endpoints return `data` as an array and `meta.pagination`.
- Detail endpoints return `data` as one object and `meta` as an empty object.
- Use `/{id}` when you already have internal `bpartner_id`.
- Use `/by-no/{bpartnerNo}` when integration only has business partner number.

## 1) List Business Partners
### Request
`GET /api/v3/business-partners`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `page` | int | No | default `1` |
| `per_page` | int | No | default `50`, max `200` |
| `all` / `paginate` | string | No | `all=1` or `paginate=0` to request non-paginated response |
| `q` | string | No | search by no/name/alternate/company |
| `bpartner_id` | string | No | exact id |
| `bpartner_no` | string | No | exact no |
| `bpartner_name` | string | No | partial name |
| `alternate_name` / `alternatename` | string | No | partial alternate name |
| `company_no` / `companyno` | string | No | partial company no |
| `currency_code` | string | No | exact currency |
| `is_active` | string | No | `1/0/true/false/yes/no` |
| `is_debtor` | string | No | `1/0/true/false/yes/no` |
| `is_creditor` | string | No | `1/0/true/false/yes/no` |
| `updated_from` | datetime | No | updated range start |
| `updated_to` | datetime | No | updated range end |
| `organization_id` / `org_id` | string | No | org filter by id |
| `organization_code` / `org_code` | string | No | org filter by code |

If no organization filter is provided, API uses token org context.

### Example cURL
```bash
curl -G "https://<host>/api/v3/business-partners" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "organization_code=BHH" \
  --data-urlencode "is_debtor=1" \
  --data-urlencode "updated_from=2026-01-01 00:00:00" \
  --data-urlencode "updated_to=2026-12-31 23:59:59" \
  --data-urlencode "page=1" \
  --data-urlencode "per_page=20"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": [
    {
      "bpartner_id": "1-1-1",
      "bpartner_no": "BP0001",
      "bpartner_name": "ABC Trading",
      "alternatename": "ABC",
      "isactive": "1",
      "updated": "2026-04-08 12:30:00",
      "organization_id": "1",
      "organization_code": "BHH",
      "currency_code": "MYR",
      "isdebtor": "1",
      "iscreditor": "0"
    }
  ],
  "meta": {
    "pagination": {
      "page": 1,
      "per_page": 20,
      "total": 1,
      "total_pages": 1
    }
  }
}
```

## 2) Get Business Partner by ID
### Request
`GET /api/v3/business-partners/{id}`

### Path Parameters
| Parameter | Required | Notes |
|---|---|---|
| `id` | Yes | business partner id |

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/business-partners/1-1-1" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "bpartner_id": "1-1-1",
    "bpartner_no": "BP0001",
    "bpartner_name": "ABC Trading",
    "organization_id": "1",
    "organization_code": "BHH"
  },
  "meta": {}
}
```

## 3) Get Business Partner by No
### Request
`GET /api/v3/business-partners/by-no/{bpartnerNo}`

### Path Parameters
| Parameter | Required | Notes |
|---|---|---|
| `bpartnerNo` | Yes | business partner number |

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/business-partners/by-no/BP0001" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support"
```

## 4) Create Business Partner
### Request
`POST /api/v3/business-partners`

### JSON Body
- `header` (required)
- `line` (optional)
- `address` (optional array)
- `contact` (optional array)

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/business-partners" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -H "Content-Type: application/json" \
  -d '{
    "header": {
      "organization_code": "BHH",
      "bpartner_no": "BPNEW001",
      "bpartner_name": "New Partner",
      "isactive": "1"
    },
    "line": {
      "currency_code": "MYR",
      "isdebtor": "1",
      "iscreditor": "0"
    },
    "address": [],
    "contact": []
  }'
```

## 5) Update Business Partner
### Request
`PATCH /api/v3/business-partners/{id}`

### Notes
- Use partial fields for update.
- `id` path parameter identifies target business partner.

### Example cURL
```bash
curl -X PATCH "https://<host>/api/v3/business-partners/1-1-1" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -H "Content-Type: application/json" \
  -d '{
    "header": {
      "bpartner_name": "Updated Partner Name"
    },
    "line": {
      "currency_code": "MYR"
    }
  }'
```
