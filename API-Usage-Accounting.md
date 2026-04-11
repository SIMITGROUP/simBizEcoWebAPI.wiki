## Purpose
This page explains how third-party systems should call Accounting APIs in SimBiz 6 API V3.

## Base URL
- `https://<host>/api/v3`

## Authentication
All accounting endpoints are protected.

Required headers:
- `Authorization: Bearer <token>`
- `x-uid: <uid>`

How to get token:
- [API Usage - Auth and System: 1) Get Token](API-Usage-Auth-System#1-get-token)

## Date-Time Format
- `date_from` and `date_to`: `YYYY-MM-DD`
- `updated_from` and `updated_to`: `YYYY-MM-DD HH:MM:SS`

## Endpoint Summary
### Account Master and Reference
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 1 | [`/api/v3/accounts`](#1-list-chart-of-accounts) | GET | List chart of accounts | `accounting.accounts.read` |
| 2 | [`/api/v3/accounting/reference/currencies`](#2-list-currencies) | GET | List currencies | `accounting.reference.read` |
| 3 | [`/api/v3/accounting/reference/countries`](#3-list-countries) | GET | List countries | `accounting.reference.read` |
| 4 | [`/api/v3/accounting/reference/accounts`](#4-list-chart-of-accounts-alias) | GET | List chart of accounts (alias) | `accounting.accounts.read` |

### Journal Entries
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 1 | [`/api/v3/accounting/journal-entries`](#5-list-journal-entries) | GET | List journal entries | `accounting.journal-entries.read` |
| 2 | [`/api/v3/accounting/journal-entries/{id}`](#6-get-journal-entry-by-id) | GET | Get journal entry by id | `accounting.journal-entries.read` |
| 3 | [`/api/v3/accounting/journal-entries`](#7-create-journal-entry) | POST | Create journal entry | `accounting.journal-entries.create` |
| 4 | [`/api/v3/accounting/journal-entries/{id}/validate`](#8-validate-journal-entry-action) | POST | Validate journal entry action | `accounting.journal-entries.validate` |
| 5 | [`/api/v3/accounting/journal-entries/{id}/confirm`](#9-confirm-journal-entry) | POST | Confirm journal entry | `accounting.journal-entries.confirm` |
| 6 | [`/api/v3/accounting/journal-entries/{id}/void`](#10-void-journal-entry) | POST | Void journal entry | `accounting.journal-entries.void` |
| 7 | [`/api/v3/accounting/journal-entries/{id}`](#11-delete-journal-entry) | DELETE | Delete journal entry | `accounting.journal-entries.delete` |

### Official Receipts
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 1 | [`/api/v3/accounting/official-receipts`](#12-list-official-receipts) | GET | List official receipts | `accounting.official-receipts.read` |
| 2 | [`/api/v3/accounting/official-receipts/{id}`](#13-get-official-receipt-by-id) | GET | Get official receipt by id | `accounting.official-receipts.read` |
| 3 | [`/api/v3/accounting/official-receipts`](#14-create-official-receipt) | POST | Create official receipt | `accounting.official-receipts.create` |
| 4 | [`/api/v3/accounting/official-receipts/multi`](#15-create-official-receipts-multi) | POST | Create official receipts in batch | `accounting.official-receipts.create` |
| 5 | [`/api/v3/accounting/official-receipts/{id}/void`](#16-void-official-receipt) | POST | Void official receipt | `accounting.official-receipts.void` |
| 6 | [`/api/v3/accounting/official-receipts/void-multi`](#17-void-official-receipts-multi) | POST | Void official receipts in batch | `accounting.official-receipts.void` |

### Payment Vouchers
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 1 | [`/api/v3/accounting/payment-vouchers`](#18-list-payment-vouchers) | GET | List payment vouchers | `accounting.payment-vouchers.read` |
| 2 | [`/api/v3/accounting/payment-vouchers/{id}`](#19-get-payment-voucher-by-id) | GET | Get payment voucher by id | `accounting.payment-vouchers.read` |

### Credit Control
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 1 | [`/api/v3/accounting/credit-control/bypass/check`](#20-credit-control-bypass-check) | POST | Validate bypass code | `accounting.credit-control.bypass` |
| 2 | [`/api/v3/accounting/credit-control/bypass-codes`](#21-credit-control-bypass-codes) | GET | List bypass code options | `accounting.credit-control.read` |

### Reports
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 1 | [`/api/v3/accounting/reports/debtors-aging`](#22-debtors-aging-report) | GET | Debtors aging report | `accounting.reports.read` |
| 2 | [`/api/v3/accounting/reports/creditors-aging`](#23-creditors-aging-report) | GET | Creditors aging report | `accounting.reports.read` |

### Recurring Invoices
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 1 | [`/api/v3/accounting/recurring-invoices/generate`](#24-recurring-invoice-generation) | POST | Generate recurring invoices | `accounting.recurring-invoices.generate` |

## 1) List Chart of Accounts
### Request
`GET /api/v3/accounts`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `organization_id` | string | No |
| `org_id` | string | No |
| `organization_code` | string | No |
| `org_code` | string | No |

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `id`, `code`, `name`, `updated`

### Example cURL
```bash
curl -G "https://<host>/api/v3/accounts" -H "Authorization: Bearer <token>" -H "x-uid: support" --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "id": "1-1-100", "code": "1100-000", "name": "Cash On Hand", "updated": "" }], "meta": { "execute_time_ms": 6, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 2) List Currencies
### Request
`GET /api/v3/accounting/reference/currencies`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `code`, `name`, `updated`

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/accounting/reference/currencies" -H "Authorization: Bearer <token>" -H "x-uid: support"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "code": "MYR", "name": "Malaysian Ringgit", "updated": "" }], "meta": { "execute_time_ms": 4, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 3) List Countries
### Request
`GET /api/v3/accounting/reference/countries`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `code`, `name`, `updated`

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/accounting/reference/countries" -H "Authorization: Bearer <token>" -H "x-uid: support"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "code": "MY", "name": "Malaysia", "updated": "" }], "meta": { "execute_time_ms": 4, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 4) List Chart of Accounts (Alias)
### Request
`GET /api/v3/accounting/reference/accounts`

### Query Parameters
Same as `GET /api/v3/accounts`.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `id`, `code`, `name`, `updated`

### Example cURL
```bash
curl -G "https://<host>/api/v3/accounting/reference/accounts" -H "Authorization: Bearer <token>" -H "x-uid: support" --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "id": "1-1-100", "code": "1100-000", "name": "Cash On Hand", "updated": "" }], "meta": { "execute_time_ms": 6, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 5) List Journal Entries
### Request
`GET /api/v3/accounting/journal-entries`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `page` | int | No | default `1` |
| `per_page` | int | No | default `50`, max `200` |
| `all` | string | No |
| `paginate` | string | No |
| `document_no` | string | No | exact document no |
| `document_status` | string | No | accepted: `D` (Draft), `CO` (Completed), `V` (Voided) |
| `date_from` | date | No |
| `date_to` | date | No |
| `updated_from` | datetime | No |
| `updated_to` | datetime | No |
| `organization_id/org_id` or `organization_code/org_code` | string | No | org filter |

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `document_id`, `document_no`, `document_date`, `document_status`
- `organization_id`, `organization_code`, `total_debit_amount`, `total_credit_amount`, `updated`
- `lines[]` with line-level `location_id/location_code/location_name` and `tax_id/tax_code/tax_rate`

### Example cURL
```bash
curl -G "https://<host>/api/v3/accounting/journal-entries" -H "Authorization: Bearer <token>" -H "x-uid: support" --data-urlencode "organization_code=BHH" --data-urlencode "all=1"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "document_id": "1-1-7001", "document_no": "JE000101", "document_status": "CO", "updated": "2026-04-10 09:30:00" }], "meta": { "pagination": null, "execute_time_ms": 16, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 6) Get Journal Entry by ID
### Request
`GET /api/v3/accounting/journal-entries/{id}`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `document_id`, `document_no`, `document_date`, `document_status`, `total_debit_amount`, `total_credit_amount`, `updated`
- `lines[]` with account/amount fields

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/accounting/journal-entries/1-1-7001" -H "Authorization: Bearer <token>" -H "x-uid: support"
```

### Success Response Example
```json
{ "status": "OK", "data": { "document_id": "1-1-7001", "document_no": "JE000101", "updated": "2026-04-10 09:30:00", "lines": [{ "document_line_id": "1-1-7001-1", "accounts_code": "1100-000", "debit_amount": "100.00", "credit_amount": "0.00", "updated": "2026-04-10 09:30:00" }] }, "meta": { "execute_time_ms": 12, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 7) Create Journal Entry
### Request
`POST /api/v3/accounting/journal-entries`

Body is required (JSON).

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `organization_id` | No | valid org id/code |
| `organization_code` | No | valid org id/code |
| `branch_id` | No | valid branch id/code |
| `branch_code` | No | valid branch id/code |
| `headerarr` | Yes | object | JE header payload |
| `headerarr.document_date` | No | `YYYY-MM-DD` | optional |
| `headerarr.document_status` | No | valid status code | optional |
| `linearr` | Yes | array | JE lines |
| `linearr[].accounts_id` | Yes | valid id/code |
| `linearr[].accounts_code` | Yes | valid id/code |
| `linearr[].debitamt` | No | decimal string >= 0 |
| `linearr[].creditamt` | No | decimal string >= 0 |
| `linearr[].currency_code` | No | code / decimal |
| `linearr[].currency_rate` | No | code / decimal |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `document_id`, `document_no`, `msg`, `updated`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/accounting/journal-entries" -H "Authorization: Bearer <token>" -H "x-uid: support" -H "Content-Type: application/json" -d '{"organization_code":"BHH","headerarr":{"document_date":"2026-04-10"},"linearr":[{"accounts_code":"1100-000","debitamt":100},{"accounts_code":"4100-000","creditamt":100}]}'
```

### Success Response Example
```json
{ "status": "OK", "data": { "document_id": "1-1-7001", "document_no": "JE000101", "msg": "Document saved successfully", "updated": "" }, "meta": { "execute_time_ms": 23, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 8) Validate Journal Entry Action
### Request
`POST /api/v3/accounting/journal-entries/{id}/validate`

Body is supported (JSON).

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `action` | No | string (example: `void`) | validate target action |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `valid`, `msg`, `updated`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/accounting/journal-entries/1-1-7001/validate" -H "Authorization: Bearer <token>" -H "x-uid: support" -H "Content-Type: application/json" -d '{"action":"void"}'
```

### Success Response Example
```json
{ "status": "OK", "data": { "valid": true, "msg": "Validation passed", "updated": "" }, "meta": { "execute_time_ms": 7, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 9) Confirm Journal Entry
### Request
`POST /api/v3/accounting/journal-entries/{id}/confirm`

Body is not required.

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| None | - | - | send empty body |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `document_id`, `document_no`, `msg`, `updated`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/accounting/journal-entries/1-1-7001/confirm" -H "Authorization: Bearer <token>" -H "x-uid: support"
```

### Success Response Example
```json
{ "status": "OK", "data": { "document_id": "1-1-7001", "document_no": "JE000101", "msg": "Document confirmed successfully", "updated": "" }, "meta": { "execute_time_ms": 12, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 10) Void Journal Entry
### Request
`POST /api/v3/accounting/journal-entries/{id}/void`

Body is supported (JSON).

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `organization_id` | No | valid org id/code |
| `organization_code` | No | valid org id/code |
| `document_reason` | No | string | void reason/audit note |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `document_id`, `document_no`, `msg`, `updated`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/accounting/journal-entries/1-1-7001/void" -H "Authorization: Bearer <token>" -H "x-uid: support" -H "Content-Type: application/json" -d '{"document_reason":"Void test"}'
```

### Success Response Example
```json
{ "status": "OK", "data": { "document_id": "1-1-7001", "document_no": "JE000101", "msg": "Document voided successfully", "updated": "" }, "meta": { "execute_time_ms": 11, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 11) Delete Journal Entry
### Request
`DELETE /api/v3/accounting/journal-entries/{id}`

Body is not required.

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| None | - | - | send empty body |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `document_id`, `msg`, `updated`

### Example cURL
```bash
curl -X DELETE "https://<host>/api/v3/accounting/journal-entries/1-1-7001" -H "Authorization: Bearer <token>" -H "x-uid: support"
```

### Success Response Example
```json
{ "status": "OK", "data": { "document_id": "1-1-7001", "msg": "Document deleted successfully", "updated": "" }, "meta": { "execute_time_ms": 10, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 12) List Official Receipts
### Request
`GET /api/v3/accounting/official-receipts`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `page` | int | No | default `1` |
| `per_page` | int | No | default `50`, max `200` |
| `all` | string | No |
| `paginate` | string | No |
| `document_no` | string | No |
| `document_refno` | string | No |
| `document_status` | string | No | accepted: `D` (Draft), `CO` (Completed), `V` (Voided) |
| `bpartner_id` | string | No |
| `bpartner_no` | string | No |
| `date_from` | date | No |
| `date_to` | date | No |
| `updated_from` | datetime | No |
| `updated_to` | datetime | No |
| `organization_id/org_id` or `organization_code/org_code` | string | No | org filter |

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `document_id`, `document_no`, `document_type`, `document_status`
- `bpartner_id`, `bpartner_no`, `bpartner_name`, `updated`
- `lines[]` with line-level `location_id/location_code/location_name` and `tax_id/tax_code/tax_rate`

### Example cURL
```bash
curl -G "https://<host>/api/v3/accounting/official-receipts" -H "Authorization: Bearer <token>" -H "x-uid: support" --data-urlencode "organization_code=BHH" --data-urlencode "all=1"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "document_id": "1-1-8101", "document_no": "RC000123", "document_type": "RC", "document_status": "CO", "bpartner_no": "BP0001", "updated": "2026-04-10 10:20:00" }], "meta": { "pagination": null, "execute_time_ms": 14, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 13) Get Official Receipt by ID
### Request
`GET /api/v3/accounting/official-receipts/{id}`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- Header fields from list + `updated`
- `lines[]` detail entries

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/accounting/official-receipts/1-1-8101" -H "Authorization: Bearer <token>" -H "x-uid: support"
```

### Success Response Example
```json
{ "status": "OK", "data": { "document_id": "1-1-8101", "document_no": "RC000123", "updated": "2026-04-10 10:20:00", "lines": [] }, "meta": { "execute_time_ms": 10, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 14) Create Official Receipt
### Request
`POST /api/v3/accounting/official-receipts`

Body is required (JSON).

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `organization_id` | No | valid org id/code |
| `organization_code` | No | valid org id/code |
| `headerarr` | Yes | object | OR header payload |
| `linearr` | Yes | array | OR line payload |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `document_id`, `document_no`, `msg`, `updated`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/accounting/official-receipts" -H "Authorization: Bearer <token>" -H "x-uid: support" -H "Content-Type: application/json" -d '{"headerarr":{"organization_code":"BHH"},"linearr":[]}'
```

### Success Response Example
```json
{ "status": "OK", "data": { "document_id": "1-1-8101", "document_no": "RC000123", "msg": "Document saved successfully", "updated": "" }, "meta": { "execute_time_ms": 18, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 15) Create Official Receipts (Multi)
### Request
`POST /api/v3/accounting/official-receipts/multi`

Body is required (JSON).

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `rows` | Yes | array | batch rows |
| `rows[].organization_id` | No | valid org id/code |
| `rows[].organization_code` | No | valid org id/code |
| `rows[].headerarr` | Yes | object | row header payload |
| `rows[].linearr` | Yes | array | row line payload |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `saved_count`, `msg`, `updated`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/accounting/official-receipts/multi" -H "Authorization: Bearer <token>" -H "x-uid: support" -H "Content-Type: application/json" -d '{"rows":[{"headerarr":{"organization_code":"BHH"},"linearr":[]}]}'
```

### Success Response Example
```json
{ "status": "OK", "data": { "saved_count": 2, "msg": "Documents saved successfully", "updated": "" }, "meta": { "execute_time_ms": 32, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 16) Void Official Receipt
### Request
`POST /api/v3/accounting/official-receipts/{id}/void`

Body is supported (JSON).

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `organization_id` | No | valid org id/code |
| `organization_code` | No | valid org id/code |
| `document_reason` | No | string | void reason/audit note |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `document_id`, `document_no`, `msg`, `updated`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/accounting/official-receipts/1-1-8101/void" -H "Authorization: Bearer <token>" -H "x-uid: support" -H "Content-Type: application/json" -d '{"document_reason":"Void test"}'
```

### Success Response Example
```json
{ "status": "OK", "data": { "document_id": "1-1-8101", "document_no": "RC000123", "msg": "Document voided successfully", "updated": "" }, "meta": { "execute_time_ms": 15, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 17) Void Official Receipts (Multi)
### Request
`POST /api/v3/accounting/official-receipts/void-multi`

Body is required (JSON).

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `document_ids` | Yes | array of receipt ids | targets to void |
| `document_reason` | No | string | void reason/audit note |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `voided_count`, `msg`, `updated`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/accounting/official-receipts/void-multi" -H "Authorization: Bearer <token>" -H "x-uid: support" -H "Content-Type: application/json" -d '{"document_ids":["1-1-8101","1-1-8102"],"document_reason":"Batch void"}'
```

### Success Response Example
```json
{ "status": "OK", "data": { "voided_count": 2, "msg": "Documents voided successfully", "updated": "" }, "meta": { "execute_time_ms": 20, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 18) List Payment Vouchers
### Request
`GET /api/v3/accounting/payment-vouchers`

### Query Parameters
Same as `GET /api/v3/accounting/official-receipts`.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- Same as official receipt list fields.
- Includes `lines[]` with line-level `location_id/location_code/location_name` and `tax_id/tax_code/tax_rate`.

### Example cURL
```bash
curl -G "https://<host>/api/v3/accounting/payment-vouchers" -H "Authorization: Bearer <token>" -H "x-uid: support" --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "document_id": "1-1-8201", "document_no": "APV000123", "updated": "2026-04-10 10:30:00" }], "meta": { "pagination": null, "execute_time_ms": 14, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 19) Get Payment Voucher by ID
### Request
`GET /api/v3/accounting/payment-vouchers/{id}`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- Header fields from list + `updated`
- `lines[]` detail entries

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/accounting/payment-vouchers/1-1-8201" -H "Authorization: Bearer <token>" -H "x-uid: support"
```

### Success Response Example
```json
{ "status": "OK", "data": { "document_id": "1-1-8201", "document_no": "APV000123", "updated": "2026-04-10 10:30:00", "lines": [] }, "meta": { "execute_time_ms": 10, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 20) Credit Control Bypass Check
### Request
`POST /api/v3/accounting/credit-control/bypass/check`

Body is required (JSON).

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `bypass_code` | Yes | valid bypass code string | main validation code |
| additional legacy fields | No | legacy-compatible payload | send when flow requires |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `valid`, `msg`, `updated`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/accounting/credit-control/bypass/check" -H "Authorization: Bearer <token>" -H "x-uid: support" -H "Content-Type: application/json" -d '{"bypass_code":"CC-BYPASS-01"}'
```

### Success Response Example
```json
{ "status": "OK", "data": { "valid": true, "msg": "Bypass validated", "updated": "" }, "meta": { "execute_time_ms": 8, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 21) Credit Control Bypass Codes
### Request
`GET /api/v3/accounting/credit-control/bypass-codes`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `id`, `code`, `name`, `updated`

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/accounting/credit-control/bypass-codes" -H "Authorization: Bearer <token>" -H "x-uid: support"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "id": "1-1-901", "code": "CC-BYPASS-01", "name": "Manager Override", "updated": "" }], "meta": { "execute_time_ms": 6, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 22) Debtors Aging Report
### Request
`GET /api/v3/accounting/reports/debtors-aging`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `till_date` | date | No | report cutoff |
| `document_type` | string | No | e.g. `SI`, `PI` |
| `currency_code` | string | No | currency filter |
| `accounts_code` | string | No | account code filter |
| `bpartner_no` | string | No | business partner filter |
| `bpartnergroup_code` | string | No | group filter |
| `industry_code` | string | No | industry filter |
| `salesagent_no` | string | No | sales agent filter |
| `agent_filter_type` | string | No | agent mode |
| `organization_id/org_id` or `organization_code/org_code` | string | No | org filter |

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `bpartner_no`, `bpartner_name`, `not_due`, `age_1_30`, `age_31_60`, `age_61_90`, `age_over_90`, `updated`

### Example cURL
```bash
curl -G "https://<host>/api/v3/accounting/reports/debtors-aging" -H "Authorization: Bearer <token>" -H "x-uid: support" --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "bpartner_no": "BP0001", "bpartner_name": "ABC Trading", "not_due": "100.00", "age_1_30": "0.00", "age_31_60": "0.00", "age_61_90": "0.00", "age_over_90": "0.00", "updated": "" }], "meta": { "execute_time_ms": 19, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 23) Creditors Aging Report
### Request
`GET /api/v3/accounting/reports/creditors-aging`

### Query Parameters
Same as `GET /api/v3/accounting/reports/debtors-aging`.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- Same aging bucket fields as debtors aging response.

### Example cURL
```bash
curl -G "https://<host>/api/v3/accounting/reports/creditors-aging" -H "Authorization: Bearer <token>" -H "x-uid: support" --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "bpartner_no": "BP0002", "bpartner_name": "XYZ Supplier", "not_due": "80.00", "age_1_30": "20.00", "age_31_60": "0.00", "age_61_90": "0.00", "age_over_90": "0.00", "updated": "" }], "meta": { "execute_time_ms": 19, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 24) Recurring Invoice Generation
### Request
`POST /api/v3/accounting/recurring-invoices/generate`

Body is supported (JSON).

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `organization_id` | No | valid org id/code |
| `organization_code` | No | valid org id/code |
| legacy recurring payload fields | No | legacy-compatible payload | include as needed by recurring setup |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `generated_count`, `msg`, `updated`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/accounting/recurring-invoices/generate" -H "Authorization: Bearer <token>" -H "x-uid: support" -H "Content-Type: application/json" -d '{"organization_code":"BHH"}'
```

### Success Response Example
```json
{ "status": "OK", "data": { "generated_count": 3, "msg": "Recurring invoices generated", "updated": "" }, "meta": { "execute_time_ms": 27, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```
