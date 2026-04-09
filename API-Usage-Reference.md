# API Usage Reference

This page is for third-party integrators and frontend teams.

## Base URL
- Production example: `https://herbal-simbiz-ben.happydev.simitgroup.com/api_v3.php`

## Authentication

### 1. Get Token
- Endpoint: `POST /api/v3/token`
- Full URL: `https://<host>/api_v3.php/api/v3/token`

Request body:
```json
{
  "uid": "support",
  "secret": "<api-secret>",
  "organization_code": "BHH"
}
```

Success response example:
```json
{
  "status": "OK",
  "data": {
    "uid": "support",
    "organization_id": "1",
    "organization_code": "BHH",
    "token": "<token-value>",
    "expires_at": "2026-04-09 15:55:00"
  },
  "meta": {}
}
```

### 2. Use Token on Protected APIs
- Header: `Authorization: Bearer <token>`
- Header or query/body: `uid`

Example:
```bash
curl -X GET "https://<host>/api_v3.php/api/v3/business-partners?page=1&per_page=20" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support"
```

## Common Query Parameters

Collection/list endpoints commonly support:

| Parameter | Type | Description |
|---|---|---|
| `page` | integer | Page number, default `1` |
| `per_page` | integer | Page size, default `50`, max `200` |
| `updated_from` | datetime string | Include records with `updated >= updated_from` |
| `updated_to` | datetime string | Include records with `updated <= updated_to` |
| `organization_id` / `org_id` | string | Filter by organization id |
| `organization_code` / `org_code` | string | Filter by organization code |

If both org filters are omitted, API uses token organization context by default.

## Business Partner APIs

### GET `/api/v3/business-partners`

Supported filters:

| Parameter | Type |
|---|---|
| `q` | string |
| `bpartner_id` | string |
| `bpartner_no` | string |
| `bpartner_name` | string |
| `alternate_name` / `alternatename` | string |
| `company_no` / `companyno` | string |
| `currency_code` | string |
| `is_active` | `1/0/true/false/yes/no` |
| `is_debtor` | `1/0/true/false/yes/no` |
| `is_creditor` | `1/0/true/false/yes/no` |
| `updated_from` | datetime string |
| `updated_to` | datetime string |
| `organization_id` / `org_id` | string |
| `organization_code` / `org_code` | string |

Response shape:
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
    },
    "filters": {}
  }
}
```

### GET `/api/v3/business-partners/{id}`
- Path param: `id` (required)
- No `updated_from` / `updated_to` needed for get-by-id.

## Sales APIs

### GET `/api/v3/sales-orders`
Filters:
- `document_no`
- `document_status`
- `date_from`
- `date_to`
- `updated_from`
- `updated_to`
- `organization_id` / `org_id`
- `organization_code` / `org_code`
- `page`, `per_page`

### GET `/api/v3/sales-invoices`
Filters are same as sales-orders.

### POST `/api/v3/sales-orders`
### POST `/api/v3/sales-invoices`
- Body requires:
  - `headerarr` (object)
  - `linearr` (array, at least 1 line)

### POST `/api/v3/sales-orders/{documentNo}/void`
### POST `/api/v3/sales-invoices/{documentNo}/void`
- Path param: `documentNo`
- Optional body: `document_reason`, organization fields.

## Purchase APIs

### GET `/api/v3/purchase-invoices`
### GET `/api/v3/payment-vouchers`
Filters:
- `document_no`
- `document_status`
- `date_from`
- `date_to`
- `updated_from`
- `updated_to`
- `organization_id` / `org_id`
- `organization_code` / `org_code`
- `page`, `per_page`

### POST `/api/v3/purchase-invoices`
### POST `/api/v3/payment-vouchers`
- Body requires:
  - `headerarr` (object)
  - `linearr` (array, at least 1 line)

### POST `/api/v3/payment-vouchers/{documentNo}/void`
- Path param: `documentNo`
- Optional body: `document_reason`, organization fields.

## Inventory APIs

### GET `/api/v3/inventory/items`
Filters:
- `q`
- `updated_from`
- `updated_to`
- `organization_id` / `org_id`
- `organization_code` / `org_code`
- `page`, `per_page`

### GET `/api/v3/inventory/stocks/by-location`
Filters:
- `branch_id`
- `item_codes` (comma-separated)
- `separate_location` (`1` or `0`)
- `updated_from`
- `updated_to`
- `organization_id` / `org_id`
- `organization_code` / `org_code`

### GET `/api/v3/inventory/items/{id}`
### GET `/api/v3/inventory/items/by-barcode/{barcode}`
- No datetime range filter required for get-by-id/get-by-barcode.

## Standard Error Response

```json
{
  "status": "FAILED",
  "errors": [
    {
      "code": "V3_AUTH_INVALID_TOKEN",
      "message": "Invalid or expired token"
    }
  ],
  "meta": {}
}
```

