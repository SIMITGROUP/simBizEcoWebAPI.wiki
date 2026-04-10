## Purpose
This page explains how third-party systems should call Business Partner APIs in SimBiz 6 API V3.

## Base URL
- `https://<host>/api/v3`

## Authentication
All Business Partner endpoints are protected.

Required headers:
- `Authorization: Bearer <token>`
- `x-uid: <uid>`

How to get token:
- [API Usage - Auth and System: 1) Get Token](API-Usage-Auth-System#1-get-token)

## Date-Time Format
For filter parameters such as `updated_from` and `updated_to`, use:
- `YYYY-MM-DD HH:MM:SS`

## Pagination and All-Records Mode
- Standard list mode: use `page` + `per_page`.
- Optional all-records mode: `all=1` or `paginate=0`.
- In all-records mode, `meta.pagination` can be `null`.

## Endpoint Summary
| No. | Endpoint | Method | Purpose |
|---:|---|---|---|
| 1 | [`/api/v3/business-partners`](#1-list-business-partners) | GET | List business partners |
| 2 | [`/api/v3/business-partners/{id}`](#2-get-business-partner-by-id) | GET | Get business partner by id |
| 3 | [`/api/v3/business-partners/by-no/{bpartnerNo}`](#3-get-business-partner-by-no) | GET | Get business partner by business partner no |
| 4 | [`/api/v3/business-partners/groups`](#4-reference-lists-groups--industries) | GET | List business partner groups (`id/code/name`) |
| 5 | [`/api/v3/business-partners/industries`](#4-reference-lists-groups--industries) | GET | List business partner industries (`id/code/name`) |
| 6 | [`/api/v3/business-partners`](#5-create-business-partner) | POST | Create business partner |
| 7 | [`/api/v3/business-partners/{id}`](#6-update-business-partner) | PATCH | Update business partner |

## 1) List Business Partners
### Request
`GET /api/v3/business-partners`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `page` | int | No | default `1` |
| `per_page` | int | No | default `50`, max `200` |
| `all` / `paginate` | string | No | `all=1` or `paginate=0` for non-paginated |
| `q` | string | No | broad search by no/name/alternate/company |
| `bpartner_id` | string | No | exact id |
| `bpartner_no` | string | No | exact no |
| `bpartner_name` | string | No | partial name |
| `group_id` | string | No | exact group id |
| `group_code` | string | No | exact group code |
| `industry_id` | string | No | exact industry id |
| `industry_code` | string | No | exact industry code |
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

### Response Fields (Item)
| Field | Notes |
|---|---|
| `bpartner_id`, `bpartner_no`, `bpartner_name` | identity |
| `alternatename`, `isactive`, `updated` | profile/status |
| `group_id`, `group_code`, `group_name` | group summary |
| `industry_id`, `industry_code`, `industry_name` | industry summary |
| `organization_id`, `organization_code`, `organization_name` | org summary |
| `currency_code`, `isdebtor`, `iscreditor` | finance flags |

### Example cURL
```bash
curl -G "https://<host>/api/v3/business-partners" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "organization_code=BHH" \
  --data-urlencode "is_debtor=1" \
  --data-urlencode "updated_from=2026-01-01 00:00:00" \
  --data-urlencode "updated_to=2026-12-31 23:59:59" \
  --data-urlencode "all=1"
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
      "group_id": "1-1-10",
      "group_code": "CUST",
      "group_name": "Customer",
      "industry_id": "1-1-20",
      "industry_code": "TRD",
      "industry_name": "Trading",
      "organization_id": "1",
      "organization_code": "BHH",
      "organization_name": "BHH Main",
      "currency_code": "MYR",
      "updated": "2026-04-09 10:15:00"
    }
  ],
  "meta": {
    "filters": {
      "organization_code": "BHH",
      "is_debtor": "1",
      "all": "1"
    },
    "execute_time_ms": 14,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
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

### Success Response Fields
- Includes master identity and profile summary:
  - `bpartner_id`, `bpartner_no`, `bpartner_name`
  - `group_id`, `group_code`, `group_name`
  - `industry_id`, `industry_code`, `industry_name`
  - `organization_id`, `organization_code`, `organization_name`
  - `currency_code`, `isdebtor`, `iscreditor`

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/business-partners/1-1-1" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support"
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

## 4) Reference Lists (Groups / Industries)
### Endpoints
- `GET /api/v3/business-partners/groups`
- `GET /api/v3/business-partners/industries`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `organization_id` / `org_id` | string | No | org filter by id |
| `organization_code` / `org_code` | string | No | org filter by code |

### Response Pattern
Each endpoint returns array of:
- `id`
- `code`
- `name`

For Chart of Accounts, use Accounting endpoint:
- `GET /api/v3/accounts`

### Example cURL
```bash
curl -G "https://<host>/api/v3/business-partners/groups" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "org_code=BHH"
```

## 5) Create Business Partner
### Request
`POST /api/v3/business-partners`

### JSON Body
| Field | Required | Notes |
|---|---|---|
| `header` | Yes | header fields |
| `line` | Yes | line fields |
| `address` | No | address list |
| `contact` | No | contact list |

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

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "status": "OK",
    "document_id": "1-1-1",
    "updated": ""
  },
  "meta": {
    "execute_time_ms": 22,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 6) Update Business Partner
### Request
`PATCH /api/v3/business-partners/{id}`

### Notes
- `id` path parameter is used as target id.
- Partial updates are allowed.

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
