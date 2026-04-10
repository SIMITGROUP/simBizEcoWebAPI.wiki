## Purpose
This page explains how third-party systems should call Purchase APIs in SimBiz 6 API V3.

## Base URL
- `https://<host>/api/v3`

## Authentication
All purchase endpoints are protected.

Required headers:
- `Authorization: Bearer <token>`
- `x-uid: <uid>`

## Date-Time Format
For filter parameters such as `updated_from` and `updated_to`, use:
- `YYYY-MM-DD HH:MM:SS`

## Endpoint Summary

### Purchase Invoice
| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v3/purchase-invoices` | GET | List purchase invoices |
| `/api/v3/purchase-invoices/{id}` | GET | Get purchase invoice by id |
| `/api/v3/purchase-invoices` | POST | Create purchase invoice |

### Payment Voucher
| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v3/payment-vouchers` | GET | List payment vouchers |
| `/api/v3/payment-vouchers/{id}` | GET | Get payment voucher by id |
| `/api/v3/payment-vouchers` | POST | Create payment voucher |
| `/api/v3/payment-vouchers/{documentNo}/void` | POST | Void payment voucher by document no |

### Purchase Document Lookup
| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v3/purchase-documents/{type}/{documentNo}` | GET | Get purchase document by type + document no |

## Response Pattern
- List endpoints return `data` as an array and `meta.pagination`.
- Detail endpoints return `data` as one object and `meta` as an empty object.

## 1) List Purchase Documents
### Request
`GET /api/v3/purchase-invoices` (same filter pattern for `/payment-vouchers`)

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `page` | int | No | default `1` |
| `per_page` | int | No | default `50`, max `200` |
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
curl -G "https://<host>/api/v3/purchase-invoices" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "organization_code=BHH" \
  --data-urlencode "updated_from=2026-01-01 00:00:00" \
  --data-urlencode "updated_to=2026-12-31 23:59:59" \
  --data-urlencode "page=1" \
  --data-urlencode "per_page=20"
```

## 2) Get Purchase Invoice by ID
### Request
`GET /api/v3/purchase-invoices/{id}`

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/purchase-invoices/1-1-9001" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support"
```

## 3) Get Purchase Document by Type + Number
### Request
`GET /api/v3/purchase-documents/{type}/{documentNo}`

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/purchase-documents/invoice/PI000123" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support"
```

## 4) Create Payment Voucher
### Request
`POST /api/v3/payment-vouchers`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/payment-vouchers" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -H "Content-Type: application/json" \
  -d '{
    "headerarr": {
      "organization_code": "BHH",
      "document_date": "2026-04-09",
      "document_status": "D",
      "bpartner_no": "BP0001",
      "currency_code": "MYR"
    },
    "linearr": [
      {
        "item_code": "ITEM001",
        "quantity": "1",
        "uom_code": "Unit",
        "unitprice": "100.00",
        "amount_netttotal": "100.00"
      }
    ]
  }'
```

## 5) Void Payment Voucher
### Request
`POST /api/v3/payment-vouchers/{documentNo}/void`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/payment-vouchers/PV000123/void" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -H "Content-Type: application/json" \
  -d '{
    "organization_code": "BHH",
    "document_reason": "Void by finance review"
  }'
```
