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

## Endpoint Summary
| No. | Endpoint | Method | Purpose |
|---:|---|---|---|
| 1 | `/api/v3/business-partners` | GET | List business partners |
| 2 | `/api/v3/business-partners/{id}` | GET | Get business partner by id |
| 3 | `/api/v3/business-partners/by-no/{bpartnerNo}` | GET | Get business partner by no |
| 4 | `/api/v3/business-partners/groups` | GET | List business partner groups |
| 5 | `/api/v3/business-partners/industries` | GET | List business partner industries |
| 6 | `/api/v3/business-partners` | POST | Create business partner |
| 7 | `/api/v3/business-partners/{id}` | PATCH | Update business partner |

## 1) List Business Partners
### Request
`GET /api/v3/business-partners`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `page` | int | No | default `1` |
| `per_page` | int | No | default `50`, max `200` |
| `all` / `paginate` | string | No | `all=1` or `paginate=0` |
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

### Response Fields
- `bpartner_id`, `bpartner_no`, `bpartner_name`
- `group_id`, `group_code`, `group_name`
- `industry_id`, `industry_code`, `industry_name`
- `organization_id`, `organization_code`, `organization_name`
- `currency_code`, `isdebtor`, `iscreditor`, `isactive`, `updated`

### Example cURL
```bash
curl -G "https://<host>/api/v3/business-partners" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "organization_code=BHH" \
  --data-urlencode "is_debtor=1" \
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
      "isdebtor": "1",
      "iscreditor": "0",
      "isactive": "1",
      "updated": "2026-04-09 10:15:00"
    }
  ],
  "meta": {
    "pagination": null,
    "execute_time_ms": 14,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 2) Get Business Partner by ID
### Request
`GET /api/v3/business-partners/{id}`

### Query Parameters
None.

### Response Fields
- Same business partner fields as list item, returned as single object.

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
    "isdebtor": "1",
    "iscreditor": "0",
    "updated": "2026-04-09 10:15:00"
  },
  "meta": {
    "execute_time_ms": 8,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 3) Get Business Partner by No
### Request
`GET /api/v3/business-partners/by-no/{bpartnerNo}`

### Query Parameters
None.

### Response Fields
- Same business partner fields as get-by-id.

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/business-partners/by-no/BP0001" \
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
    "isdebtor": "1",
    "iscreditor": "0",
    "updated": "2026-04-09 10:15:00"
  },
  "meta": {
    "execute_time_ms": 8,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 4) List Business Partner Groups
### Request
`GET /api/v3/business-partners/groups`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `organization_id` / `org_id` | string | No | org filter by id |
| `organization_code` / `org_code` | string | No | org filter by code |

### Response Fields
- `id`, `code`, `name`, `updated`

### Example cURL
```bash
curl -G "https://<host>/api/v3/business-partners/groups" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "org_code=BHH"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": [
    { "id": "1-1-10", "code": "CUST", "name": "Customer", "updated": "" }
  ],
  "meta": {
    "execute_time_ms": 5,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 5) List Business Partner Industries
### Request
`GET /api/v3/business-partners/industries`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `organization_id` / `org_id` | string | No | org filter by id |
| `organization_code` / `org_code` | string | No | org filter by code |

### Response Fields
- `id`, `code`, `name`, `updated`

### Example cURL
```bash
curl -G "https://<host>/api/v3/business-partners/industries" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "org_code=BHH"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": [
    { "id": "1-1-20", "code": "TRD", "name": "Trading", "updated": "" }
  ],
  "meta": {
    "execute_time_ms": 5,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 6) Create Business Partner
### Request
`POST /api/v3/business-partners`

### Query Parameters
None.

### Response Fields
- `status`, `document_id`, `updated`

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

## 7) Update Business Partner
### Request
`PATCH /api/v3/business-partners/{id}`

### Query Parameters
None.

### Response Fields
- `status`, `document_id`, `updated`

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
    "execute_time_ms": 21,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```
