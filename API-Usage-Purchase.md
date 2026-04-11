## Purpose
This page explains how third-party systems should call Purchase APIs in SimBiz 6 API V3.

## Base URL
- `https://<host>/api/v3`

## Authentication
All purchase endpoints are protected.

Required headers:
- `Authorization: Bearer <token>`

How to get token:
- [API Usage - Auth and System: 1) Get Token](API-Usage-Auth-System#1-get-token)

## Date-Time Format
- `date_from` and `date_to`: `YYYY-MM-DD`
- `updated_from` and `updated_to`: `YYYY-MM-DD HH:MM:SS`

## Endpoint Summary
### Purchase Orders
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 1 | [`/api/v3/purchase-orders`](#1-list-purchase-orders) | GET | List purchase orders | `purchase.order.read` |
| 2 | [`/api/v3/purchase-orders/{id}`](#2-get-purchase-order-by-id) | GET | Get purchase order by id | `purchase.order.read` |
| 3 | [`/api/v3/purchase-orders`](#3-create-purchase-order) | POST | Create purchase order | `purchase.order.write` |

### Purchase Invoices
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 4 | [`/api/v3/purchase-invoices`](#4-list-purchase-invoices) | GET | List purchase invoices | `purchase.invoice.read` |
| 5 | [`/api/v3/purchase-invoices/{id}`](#5-get-purchase-invoice-by-id) | GET | Get purchase invoice by id | `purchase.invoice.read` |
| 6 | [`/api/v3/purchase-invoices`](#6-create-purchase-invoice) | POST | Create purchase invoice | `purchase.invoice.write` |
| 7 | [`/api/v3/purchase-invoices/{documentNo}/void`](#7-void-purchase-invoice) | POST | Void purchase invoice | `purchase.invoice.void` |

### Creditor Debit Notes
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 8 | [`/api/v3/creditor-debit-notes`](#8-list-creditor-debit-notes) | GET | List creditor debit notes | `purchase.creditor_debit_note.read` |
| 9 | [`/api/v3/creditor-debit-notes/{id}`](#9-get-creditor-debit-note-by-id) | GET | Get creditor debit note by id | `purchase.creditor_debit_note.read` |
| 10 | [`/api/v3/creditor-debit-notes`](#10-create-creditor-debit-note) | POST | Create creditor debit note | `purchase.creditor_debit_note.write` |

### Creditor Credit Notes
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 11 | [`/api/v3/creditor-credit-notes`](#11-list-creditor-credit-notes) | GET | List creditor credit notes | `purchase.creditor_credit_note.read` |
| 12 | [`/api/v3/creditor-credit-notes/{id}`](#12-get-creditor-credit-note-by-id) | GET | Get creditor credit note by id | `purchase.creditor_credit_note.read` |
| 13 | [`/api/v3/creditor-credit-notes`](#13-create-creditor-credit-note) | POST | Create creditor credit note | `purchase.creditor_credit_note.write` |

### Payment Vouchers
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 14 | [`/api/v3/payment-vouchers`](#14-list-payment-vouchers) | GET | List payment vouchers | `purchase.payment_voucher.read` |
| 15 | [`/api/v3/payment-vouchers/{id}`](#15-get-payment-voucher-by-id) | GET | Get payment voucher by id | `purchase.payment_voucher.read` |
| 16 | [`/api/v3/payment-vouchers`](#16-create-payment-voucher) | POST | Create payment voucher | `purchase.payment_voucher.write` |
| 17 | [`/api/v3/payment-vouchers/{documentNo}/void`](#17-void-payment-voucher) | POST | Void payment voucher | `purchase.payment_voucher.void` |

## Common List Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `page` | int | No | default `1` |
| `per_page` | int | No | default `50`, max `200` |
| `all` | string | No | `1/true/yes` to return non-paginated list |
| `paginate` | string | No | alternative pagination toggle |
| `q` | string | No | search by document no/ref no/BP no/BP name |
| `document_id` | string | No | exact document id |
| `document_no` | string | No | exact document no |
| `document_refno` | string | No | exact reference no |
| `document_status` | string | No | accepted: `D` (Draft), `CO` (Completed), `V` (Voided) |
| `branch_id` | string | No | exact branch id |
| `branch_code` | string | No | exact branch code |
| `bpartner_id` | string | No | exact supplier id |
| `bpartner_no` | string | No | exact supplier no |
| `bpartner_name` | string | No | partial supplier name |
| `currency_code` | string | No | exact currency code |
| `date_from` | date | No | start document date |
| `date_to` | date | No | end document date |
| `updated_from` | datetime | No | start updated datetime |
| `updated_to` | datetime | No | end updated datetime |
| `organization_id` | string | No | exact organization id |
| `org_id` | string | No | alias of `organization_id` |
| `organization_code` | string | No | exact organization code |
| `org_code` | string | No | alias of `organization_code` |

## Common Document Response Fields (List)
| Field | Type | Notes |
|---|---|---|
| `data[]` | array | document rows |
| `data[].organization_id` | string | org id |
| `data[].organization_code` | string | org code |
| `data[].organization_name` | string | org name |
| `data[].branch_id` | string | branch id |
| `data[].branch_code` | string | branch code |
| `data[].branch_name` | string | branch name |
| `data[].document_id` | string | document id |
| `data[].document_no` | string | document no |
| `data[].document_date` | date string | `YYYY-MM-DD` |
| `data[].document_type` | string | document type code |
| `data[].document_type_name` | string | type label |
| `data[].document_status` | string | status code |
| `data[].document_status_label` | string | status label |
| `data[].workflow_status_label` | string | workflow label |
| `data[].bpartner_id` | string | supplier id |
| `data[].bpartner_no` | string | supplier no |
| `data[].bpartner_name` | string | supplier name |
| `data[].currency_code` | string | currency code |
| `data[].currency_name` | string | currency name |
| `data[].currency_rate` | string/number | currency rate |
| `data[].document_refno` | string | reference no |
| `data[].total_amount` | string/number | total amount |
| `data[].total_tax_amount` | string/number | total tax amount |
| `data[].total_nett_amount` | string/number | nett total amount |
| `data[].line_count` | int | number of document lines |
| `data[].lines[]` | array | line details |
| `data[].lines[].document_line_id` | string | line id |
| `data[].lines[].line_seq_no` | string/int | line sequence |
| `data[].lines[].item_id` | string | item id |
| `data[].lines[].item_code` | string | item code |
| `data[].lines[].item_name` | string | item name |
| `data[].lines[].quantity` | string/number | quantity |
| `data[].lines[].uom_id` | string | uom id |
| `data[].lines[].uom_code` | string | uom code |
| `data[].lines[].unit_price` | string/number | unit price |
| `data[].lines[].discount` | string/number | discount |
| `data[].lines[].subtotal` | string/number | line subtotal |
| `data[].lines[].tax_amount` | string/number | line tax amount |
| `data[].lines[].nett_total` | string/number | line nett total |
| `data[].lines[].location_id` | string | line location id |
| `data[].lines[].location_code` | string | line location code |
| `data[].lines[].location_name` | string | line location name |
| `data[].lines[].tax_id` | string | line tax id |
| `data[].lines[].tax_code` | string | line tax code |
| `data[].lines[].tax_rate` | string/number | line tax rate |
| `data[].updated` | datetime string | `YYYY-MM-DD HH:MM:SS` |
| `meta.filters` | object | applied filters only |
| `meta.pagination` | object/null | pagination info or `null` |
| `meta.execute_time_ms` | int | execution time in ms |
| `meta.request_time` | datetime string | request timestamp |
| `meta.response_time` | datetime string | response timestamp |

## Common Document Response Fields (By ID)
| Field | Type | Notes |
|---|---|---|
| `data` | object | document header + lines |
| `data.organization_id` | string | org id |
| `data.organization_code` | string | org code |
| `data.organization_name` | string | org name |
| `data.branch_id` | string | branch id |
| `data.branch_code` | string | branch code |
| `data.branch_name` | string | branch name |
| `data.document_id` | string | document id |
| `data.document_no` | string | document no |
| `data.document_date` | date string | `YYYY-MM-DD` |
| `data.document_type` | string | document type code |
| `data.document_type_name` | string | type label |
| `data.document_status` | string | status code |
| `data.document_status_label` | string | status label |
| `data.workflow_status_label` | string | workflow label |
| `data.bpartner_id` | string | supplier id |
| `data.bpartner_no` | string | supplier no |
| `data.bpartner_name` | string | supplier name |
| `data.currency_code` | string | currency code |
| `data.currency_name` | string | currency name |
| `data.currency_rate` | string/number | currency rate |
| `data.document_refno` | string | reference no |
| `data.shortremarks` | string | remarks |
| `data.total_amount` | string/number | total amount |
| `data.total_tax_amount` | string/number | total tax amount |
| `data.total_nett_amount` | string/number | nett total |
| `data.updated` | datetime string | `YYYY-MM-DD HH:MM:SS` |
| `data.lines[]` | array | line details |
| `data.lines[].document_line_id` | string | line id |
| `data.lines[].line_seq_no` | string/int | line sequence |
| `data.lines[].item_id` | string | item id |
| `data.lines[].item_code` | string | item code |
| `data.lines[].item_name` | string | item name |
| `data.lines[].quantity` | string/number | quantity |
| `data.lines[].uom_id` | string | uom id |
| `data.lines[].uom_code` | string | uom code |
| `data.lines[].unit_price` | string/number | unit price |
| `data.lines[].discount` | string/number | discount |
| `data.lines[].subtotal` | string/number | line subtotal |
| `data.lines[].tax_amount` | string/number | line tax amount |
| `data.lines[].nett_total` | string/number | line nett total |
| `data.lines[].location_id` | string | line location id |
| `data.lines[].location_code` | string | line location code |
| `data.lines[].location_name` | string | line location name |
| `data.lines[].tax_id` | string | line tax id |
| `data.lines[].tax_code` | string | line tax code |
| `data.lines[].tax_rate` | string/number | line tax rate |
| `meta.execute_time_ms` | int | execution time in ms |
| `meta.request_time` | datetime string | request timestamp |
| `meta.response_time` | datetime string | response timestamp |

## Common Create Body Parameters
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `headerarr` | Yes | object | document header |
| `headerarr.organization_id` | No | valid org id/code | |
| `headerarr.organization_code` | No | valid org id/code | |
| `headerarr.document_date` | No | `YYYY-MM-DD` | optional |
| `headerarr.document_status` | No | `D` / `CO` (based on process) | optional |
| `headerarr.bpartner_id` | No | valid id/no | |
| `headerarr.bpartner_no` | No | valid id/no | |
| `headerarr.currency_code` | No | valid currency code | optional |
| `linearr` | Yes | array | minimum 1 row recommended |
| `linearr[].item_id` | No | valid id/code | |
| `linearr[].item_code` | No | valid id/code | |
| `linearr[].quantity` | No | decimal string > 0 | |
| `linearr[].uom_code` | No | valid UOM code | optional |
| `linearr[].unitprice` | No | decimal string >= 0 | |
| `linearr[].amount_netttotal` | No | decimal string >= 0 | line nett total |

## Common Create/Void Response Fields
| Field | Type | Notes |
|---|---|---|
| `data.document_id` | string | saved/target document id |
| `data.document_no` | string | saved/target document no |
| `data.msg` | string | process result message |
| `data.updated` | datetime string | `YYYY-MM-DD HH:MM:SS` or empty |
| `meta.execute_time_ms` | int | execution time in ms |
| `meta.request_time` | datetime string | request timestamp |
| `meta.response_time` | datetime string | response timestamp |

## 1) List Purchase Orders
### Request
`GET /api/v3/purchase-orders`

### Query Parameters
Use [Common List Query Parameters](#common-list-query-parameters).

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | array | Refer to [Common Document Response Fields (List)](#common-document-response-fields-list) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -G "https://<host>/api/v3/purchase-orders" \
  -H "Authorization: Bearer <token>" \
  --data-urlencode "organization_code=BHH" \
  --data-urlencode "document_status=CO" \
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
      "document_id": "1-1-9101",
      "document_no": "PO000101",
      "document_date": "2026-04-10",
      "document_status": "CO",
      "document_status_label": "Completed",
      "workflow_status_label": "Completed",
      "organization_id": "1",
      "organization_code": "BHH",
      "organization_name": "BHH",
      "branch_id": "1-1",
      "branch_code": "HQ",
      "branch_name": "Headquarters",
      "bpartner_id": "1-1-1",
      "bpartner_no": "SUP0001",
      "bpartner_name": "Supplier One",
      "document_type": "PO",
      "document_type_name": "Purchase Order",
      "currency_code": "MYR",
      "currency_name": "Malaysian Ringgit",
      "currency_rate": "1.000000",
      "document_refno": "RFQ-2026-001",
      "total_amount": "100.00",
      "total_tax_amount": "0.00",
      "total_nett_amount": "100.00",
      "line_count": 1,
      "lines": [
        {
          "document_line_id": "1-1-9101-1",
          "line_seq_no": "10",
          "item_id": "1-1-10",
          "item_code": "ITEM001",
          "item_name": "Sample Item",
          "quantity": "1.0000",
          "uom_id": "1-1-400",
          "uom_code": "PCS",
          "unit_price": "100.0000",
          "discount": "0.00",
          "subtotal": "100.00",
          "tax_amount": "0.00",
          "nett_total": "100.00",
          "location_id": "1-1-500",
          "location_code": "MAIN",
          "location_name": "Main Store",
          "tax_id": "1-1-700",
          "tax_code": "SR",
          "tax_rate": "0.00"
        }
      ],
      "updated": "2026-04-10 10:15:00"
    }
  ],
  "meta": {
    "filters": {
      "organization_code": "BHH",
      "document_status": "CO"
    },
    "pagination": null,
    "execute_time_ms": 18,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 2) Get Purchase Order by ID
### Request
`GET /api/v3/purchase-orders/{id}`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | Refer to [Common Document Response Fields (By ID)](#common-document-response-fields-by-id) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/purchase-orders/1-1-9101" \
  -H "Authorization: Bearer <token>"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "document_id": "1-1-9101",
    "document_no": "PO000101",
    "updated": "2026-04-10 10:20:00",
    "lines": []
  },
  "meta": {
    "execute_time_ms": 11,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 3) Create Purchase Order
### Request
`POST /api/v3/purchase-orders`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | Refer to [Common Create/Void Response Fields](#common-createvoid-response-fields) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/purchase-orders" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "headerarr": {
      "organization_code": "BHH",
      "document_date": "2026-04-10",
      "document_status": "D",
      "bpartner_no": "SUP0001",
      "currency_code": "MYR"
    },
    "linearr": [
      {
        "item_code": "ITEM001",
        "quantity": "1",
        "uom_code": "PCS",
        "unitprice": "100.00",
        "amount_netttotal": "100.00"
      }
    ]
  }'
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "document_id": "1-1-9101",
    "document_no": "PO000101",
    "msg": "Document saved successfully",
    "updated": "2026-04-10 10:25:00"
  },
  "meta": {
    "execute_time_ms": 24,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 4) List Purchase Invoices
### Request
`GET /api/v3/purchase-invoices`

### Query Parameters
Use [Common List Query Parameters](#common-list-query-parameters).

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | array | Refer to [Common Document Response Fields (List)](#common-document-response-fields-list) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -G "https://<host>/api/v3/purchase-invoices" \
  -H "Authorization: Bearer <token>" \
  --data-urlencode "organization_code=BHH" \
  --data-urlencode "all=1"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": [
    {
      "document_id": "1-1-9201",
      "document_no": "PI000201",
      "updated": "2026-04-10 11:00:00"
    }
  ],
  "meta": {
    "pagination": null,
    "execute_time_ms": 16,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 5) Get Purchase Invoice by ID
### Request
`GET /api/v3/purchase-invoices/{id}`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | Refer to [Common Document Response Fields (By ID)](#common-document-response-fields-by-id) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/purchase-invoices/1-1-9201" \
  -H "Authorization: Bearer <token>"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "document_id": "1-1-9201",
    "document_no": "PI000201",
    "updated": "2026-04-10 11:05:00",
    "lines": []
  },
  "meta": {
    "execute_time_ms": 10,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 6) Create Purchase Invoice
### Request
`POST /api/v3/purchase-invoices`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | Refer to [Common Create/Void Response Fields](#common-createvoid-response-fields) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/purchase-invoices" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "headerarr": {
      "organization_code": "BHH",
      "document_date": "2026-04-10",
      "bpartner_no": "SUP0001"
    },
    "linearr": [
      {
        "item_code": "ITEM001",
        "quantity": "1"
      }
    ]
  }'
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "document_id": "1-1-9201",
    "document_no": "PI000201",
    "msg": "Document saved successfully",
    "updated": "2026-04-10 11:10:00"
  },
  "meta": {
    "execute_time_ms": 23,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 7) Void Purchase Invoice
### Request
`POST /api/v3/purchase-invoices/{documentNo}/void`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | Refer to [Common Create/Void Response Fields](#common-createvoid-response-fields) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/purchase-invoices/PI000201/void" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "organization_code": "BHH",
    "document_reason": "Supplier reversed bill"
  }'
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "document_id": "1-1-9201",
    "document_no": "PI000201",
    "msg": "Document voided successfully",
    "updated": "2026-04-10 11:15:00"
  },
  "meta": {
    "execute_time_ms": 18,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 8) List Creditor Debit Notes
### Request
`GET /api/v3/creditor-debit-notes`

### Query Parameters
Use [Common List Query Parameters](#common-list-query-parameters).

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | array | Refer to [Common Document Response Fields (List)](#common-document-response-fields-list) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -G "https://<host>/api/v3/creditor-debit-notes" \
  -H "Authorization: Bearer <token>" \
  --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": [
    {
      "document_id": "1-1-9301",
      "document_no": "CDN000101",
      "updated": "2026-04-10 11:20:00"
    }
  ],
  "meta": {
    "pagination": null,
    "execute_time_ms": 15,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 9) Get Creditor Debit Note by ID
### Request
`GET /api/v3/creditor-debit-notes/{id}`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | Refer to [Common Document Response Fields (By ID)](#common-document-response-fields-by-id) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/creditor-debit-notes/1-1-9301" \
  -H "Authorization: Bearer <token>"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "document_id": "1-1-9301",
    "document_no": "CDN000101",
    "updated": "2026-04-10 11:22:00",
    "lines": []
  },
  "meta": {
    "execute_time_ms": 10,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 10) Create Creditor Debit Note
### Request
`POST /api/v3/creditor-debit-notes`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | Refer to [Common Create/Void Response Fields](#common-createvoid-response-fields) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/creditor-debit-notes" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "headerarr": {
      "organization_code": "BHH",
      "bpartner_no": "SUP0001"
    },
    "linearr": [
      {
        "item_code": "ITEM001",
        "quantity": "1"
      }
    ]
  }'
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "document_id": "1-1-9301",
    "document_no": "CDN000101",
    "msg": "Document saved successfully",
    "updated": "2026-04-10 11:25:00"
  },
  "meta": {
    "execute_time_ms": 22,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 11) List Creditor Credit Notes
### Request
`GET /api/v3/creditor-credit-notes`

### Query Parameters
Use [Common List Query Parameters](#common-list-query-parameters).

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | array | Refer to [Common Document Response Fields (List)](#common-document-response-fields-list) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -G "https://<host>/api/v3/creditor-credit-notes" \
  -H "Authorization: Bearer <token>" \
  --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": [
    {
      "document_id": "1-1-9401",
      "document_no": "CCN000101",
      "updated": "2026-04-10 11:30:00"
    }
  ],
  "meta": {
    "pagination": null,
    "execute_time_ms": 15,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 12) Get Creditor Credit Note by ID
### Request
`GET /api/v3/creditor-credit-notes/{id}`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | Refer to [Common Document Response Fields (By ID)](#common-document-response-fields-by-id) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/creditor-credit-notes/1-1-9401" \
  -H "Authorization: Bearer <token>"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "document_id": "1-1-9401",
    "document_no": "CCN000101",
    "updated": "2026-04-10 11:35:00",
    "lines": []
  },
  "meta": {
    "execute_time_ms": 10,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 13) Create Creditor Credit Note
### Request
`POST /api/v3/creditor-credit-notes`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | Refer to [Common Create/Void Response Fields](#common-createvoid-response-fields) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/creditor-credit-notes" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "headerarr": {
      "organization_code": "BHH",
      "bpartner_no": "SUP0001"
    },
    "linearr": [
      {
        "item_code": "ITEM001",
        "quantity": "1"
      }
    ]
  }'
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "document_id": "1-1-9401",
    "document_no": "CCN000101",
    "msg": "Document saved successfully",
    "updated": "2026-04-10 11:40:00"
  },
  "meta": {
    "execute_time_ms": 22,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 14) List Payment Vouchers
### Request
`GET /api/v3/payment-vouchers`

### Query Parameters
Use [Common List Query Parameters](#common-list-query-parameters).

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | array | Refer to [Common Document Response Fields (List)](#common-document-response-fields-list) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -G "https://<host>/api/v3/payment-vouchers" \
  -H "Authorization: Bearer <token>" \
  --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": [
    {
      "document_id": "1-1-9501",
      "document_no": "PV000101",
      "updated": "2026-04-10 11:45:00"
    }
  ],
  "meta": {
    "pagination": null,
    "execute_time_ms": 16,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 15) Get Payment Voucher by ID
### Request
`GET /api/v3/payment-vouchers/{id}`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | Refer to [Common Document Response Fields (By ID)](#common-document-response-fields-by-id) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/payment-vouchers/1-1-9501" \
  -H "Authorization: Bearer <token>"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "document_id": "1-1-9501",
    "document_no": "PV000101",
    "updated": "2026-04-10 11:50:00",
    "lines": []
  },
  "meta": {
    "execute_time_ms": 10,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 16) Create Payment Voucher
### Request
`POST /api/v3/payment-vouchers`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | Refer to [Common Create/Void Response Fields](#common-createvoid-response-fields) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/payment-vouchers" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "headerarr": {
      "organization_code": "BHH",
      "bpartner_no": "SUP0001"
    },
    "linearr": [
      {
        "item_code": "ITEM001",
        "quantity": "1"
      }
    ]
  }'
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "document_id": "1-1-9501",
    "document_no": "PV000101",
    "msg": "Document saved successfully",
    "updated": "2026-04-10 11:55:00"
  },
  "meta": {
    "execute_time_ms": 22,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```

## 17) Void Payment Voucher
### Request
`POST /api/v3/payment-vouchers/{documentNo}/void`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | Refer to [Common Create/Void Response Fields](#common-createvoid-response-fields) |
| `meta` | object | Standard metadata including timing fields |

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/payment-vouchers/PV000101/void" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "organization_code": "BHH",
    "document_reason": "Void by finance"
  }'
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "document_id": "1-1-9501",
    "document_no": "PV000101",
    "msg": "Document voided successfully",
    "updated": "2026-04-10 12:00:00"
  },
  "meta": {
    "execute_time_ms": 17,
    "request_time": "2026-04-11 10:00:00",
    "response_time": "2026-04-11 10:00:00"
  }
}
```
