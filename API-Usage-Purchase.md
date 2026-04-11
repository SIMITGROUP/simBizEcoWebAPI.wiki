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

## Common Query Parameters For List Endpoints
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `page` | int | No | default `1` |
| `per_page` | int | No | default `50`, max `200` |
| `all` | string | No |
| `paginate` | string | No |
| `q` | string | No | search by document no/ref no/BP no/BP name (purchase-orders only) |
| `document_id` | string | No | exact document id (purchase-orders only) |
| `document_no` | string | No | exact document no |
| `document_refno` | string | No | exact reference no |
| `document_status` | string | No | accepted: `D` (Draft), `CO` (Completed), `V` (Voided) |
| `branch_id` | string | No | purchase-orders only |
| `branch_code` | string | No | purchase-orders only |
| `bpartner_id` | string | No |
| `bpartner_no` | string | No |
| `bpartner_name` | string | No | partial BP name (purchase-orders only) |
| `currency_code` | string | No | purchase-orders only |
| `date_from` | date | No |
| `date_to` | date | No |
| `updated_from` | datetime | No |
| `updated_to` | datetime | No |
| `organization_id/org_id` or `organization_code/org_code` | string | No | org filter |

## 1) List Purchase Orders
### Request
`GET /api/v3/purchase-orders`

### Required Permission Scope
- `purchase.order.read`

## 2) Get Purchase Order by ID
### Request
`GET /api/v3/purchase-orders/{id}`

### Required Permission Scope
- `purchase.order.read`

## 3) Create Purchase Order
### Request
`POST /api/v3/purchase-orders`

### Required Permission Scope
- `purchase.order.write`

Body is required (JSON).

## 4) List Purchase Invoices
### Request
`GET /api/v3/purchase-invoices`

### Required Permission Scope
- `purchase.invoice.read`

## 5) Get Purchase Invoice by ID
### Request
`GET /api/v3/purchase-invoices/{id}`

### Required Permission Scope
- `purchase.invoice.read`

## 6) Create Purchase Invoice
### Request
`POST /api/v3/purchase-invoices`

### Required Permission Scope
- `purchase.invoice.write`

Body is required (JSON).

## 7) Void Purchase Invoice
### Request
`POST /api/v3/purchase-invoices/{documentNo}/void`

### Required Permission Scope
- `purchase.invoice.void`

Body is supported (JSON).

## 8) List Creditor Debit Notes
### Request
`GET /api/v3/creditor-debit-notes`

### Required Permission Scope
- `purchase.creditor_debit_note.read`

## 9) Get Creditor Debit Note by ID
### Request
`GET /api/v3/creditor-debit-notes/{id}`

### Required Permission Scope
- `purchase.creditor_debit_note.read`

## 10) Create Creditor Debit Note
### Request
`POST /api/v3/creditor-debit-notes`

### Required Permission Scope
- `purchase.creditor_debit_note.write`

Body is required (JSON).

## 11) List Creditor Credit Notes
### Request
`GET /api/v3/creditor-credit-notes`

### Required Permission Scope
- `purchase.creditor_credit_note.read`

## 12) Get Creditor Credit Note by ID
### Request
`GET /api/v3/creditor-credit-notes/{id}`

### Required Permission Scope
- `purchase.creditor_credit_note.read`

## 13) Create Creditor Credit Note
### Request
`POST /api/v3/creditor-credit-notes`

### Required Permission Scope
- `purchase.creditor_credit_note.write`

Body is required (JSON).

## 14) List Payment Vouchers
### Request
`GET /api/v3/payment-vouchers`

### Required Permission Scope
- `purchase.payment_voucher.read`

## 15) Get Payment Voucher by ID
### Request
`GET /api/v3/payment-vouchers/{id}`

### Required Permission Scope
- `purchase.payment_voucher.read`

## 16) Create Payment Voucher
### Request
`POST /api/v3/payment-vouchers`

### Required Permission Scope
- `purchase.payment_voucher.write`

Body is required (JSON).

## 17) Void Payment Voucher
### Request
`POST /api/v3/payment-vouchers/{documentNo}/void`

### Required Permission Scope
- `purchase.payment_voucher.void`

Body is supported (JSON).

## Generic Create Body Parameters
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `headerarr` | Yes | object | document header |
| `headerarr.organization_id` | No | valid org id/code |
| `headerarr.organization_code` | No | valid org id/code |
| `headerarr.document_date` | No | `YYYY-MM-DD` | optional |
| `headerarr.document_status` | No | valid status code (`D`, `CO`, etc.) | optional |
| `headerarr.bpartner_id` | No | valid id/no |
| `headerarr.bpartner_no` | No | valid id/no |
| `headerarr.currency_code` | No | valid currency code | optional |
| `linearr` | Yes | array | minimum 1 row recommended |
| `linearr[].item_id` | No | valid id/code |
| `linearr[].item_code` | No | valid id/code |
| `linearr[].quantity` | No | decimal string > 0 | quantity |
| `linearr[].uom_code` | No | valid UOM code | optional |
| `linearr[].unitprice` | No | decimal string >= 0 | unit price |
| `linearr[].amount_netttotal` | No | decimal string >= 0 | line nett total |

## Generic Success Shape
```json
{
  "status": "OK",
  "data": {},
  "meta": {
    "execute_time_ms": 0,
    "request_time": "YYYY-MM-DD HH:MM:SS",
    "response_time": "YYYY-MM-DD HH:MM:SS"
  }
}
```
