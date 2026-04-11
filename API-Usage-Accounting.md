## Purpose
This page explains how third-party systems should call Accounting APIs in SimBiz 6 API V3.

## Base URL
- `https://<host>/api/v3`

## Authentication
All accounting endpoints are protected.

Required headers:
- `Authorization: Bearer <token>`

How to get token:
- [API Usage - Auth and System: 1) Get Token](API-Usage-Auth-System#1-get-token)

## Date-Time Format
- `date_from` and `date_to`: `YYYY-MM-DD`
- `updated_from` and `updated_to`: `YYYY-MM-DD HH:MM:SS`

## Endpoint Summary
### Account Master and Reference
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 1 | [`/api/v3/accounting/reference/accounts`](#1-list-chart-of-accounts) | GET | List chart of accounts | `accounting.reference.read` |
| 2 | [`/api/v3/accounting/reference/currencies`](#2-list-currencies) | GET | List currencies | `accounting.reference.read` |
| 3 | [`/api/v3/accounting/reference/countries`](#3-list-countries) | GET | List countries | `accounting.reference.read` |

### Journal Entries
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 1 | [`/api/v3/accounting/journal-entries`](#4-list-journal-entries) | GET | List journal entries | `accounting.journal_entry.read` |
| 2 | [`/api/v3/accounting/journal-entries/{id}`](#5-get-journal-entry-by-id) | GET | Get journal entry by id | `accounting.journal_entry.read` |
| 3 | [`/api/v3/accounting/journal-entries`](#6-create-journal-entry) | POST | Create journal entry | `accounting.journal_entry.write` |
| 4 | [`/api/v3/accounting/journal-entries/{id}/validate`](#7-validate-journal-entry-action) | POST | Validate journal entry action | `accounting.journal_entry.write` |
| 5 | [`/api/v3/accounting/journal-entries/{id}/confirm`](#8-confirm-journal-entry) | POST | Confirm journal entry | `accounting.journal_entry.write` |
| 6 | [`/api/v3/accounting/journal-entries/{id}/void`](#9-void-journal-entry) | POST | Void journal entry | `accounting.journal_entry.void` |
| 7 | [`/api/v3/accounting/journal-entries/{id}`](#10-delete-journal-entry) | DELETE | Delete journal entry | `accounting.journal_entry.delete` |

### Credit Control
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 1 | [`/api/v3/accounting/credit-control/bypass/check`](#11-credit-control-bypass-check) | POST | Validate bypass code | `accounting.credit_control.write` |
| 2 | [`/api/v3/accounting/credit-control/bypass-codes`](#12-credit-control-bypass-codes) | GET | List bypass code options | `accounting.credit_control.read` |

### Reports
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 1 | [`/api/v3/accounting/reports/debtors-aging`](#13-debtors-aging-report) | GET | Debtors aging report | `accounting.report.debtors.read` |
| 2 | [`/api/v3/accounting/reports/creditors-aging`](#14-creditors-aging-report) | GET | Creditors aging report | `accounting.report.creditors.read` |

### Recurring Invoices
| No. | Endpoint | Method | Purpose | Required Permission Scope |
|---:|---|---|---|---|
| 1 | [`/api/v3/accounting/recurring-invoices/generate`](#15-recurring-invoice-generation) | POST | Generate recurring invoices | `accounting.recurring_invoice.generate` |

## 1) List Chart of Accounts
### Request
`GET /api/v3/accounting/reference/accounts`

### Required Permission Scope
- `accounting.reference.read`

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
curl -G "https://<host>/api/v3/accounting/reference/accounts" -H "Authorization: Bearer <token>" --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "id": "1-1-100", "code": "1100-000", "name": "Cash On Hand", "updated": "" }], "meta": { "execute_time_ms": 6, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 2) List Currencies
### Request
`GET /api/v3/accounting/reference/currencies`

### Required Permission Scope
- `accounting.reference.read`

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
curl -X GET "https://<host>/api/v3/accounting/reference/currencies" -H "Authorization: Bearer <token>"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "code": "MYR", "name": "Malaysian Ringgit", "updated": "" }], "meta": { "execute_time_ms": 4, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 3) List Countries
### Request
`GET /api/v3/accounting/reference/countries`

### Required Permission Scope
- `accounting.reference.read`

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
curl -X GET "https://<host>/api/v3/accounting/reference/countries" -H "Authorization: Bearer <token>"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "code": "MY", "name": "Malaysia", "updated": "" }], "meta": { "execute_time_ms": 4, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 4) List Journal Entries
### Request
`GET /api/v3/accounting/journal-entries`

### Required Permission Scope
- `accounting.journal_entry.read`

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
curl -G "https://<host>/api/v3/accounting/journal-entries" -H "Authorization: Bearer <token>" --data-urlencode "organization_code=BHH" --data-urlencode "all=1"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "document_id": "1-1-7001", "document_no": "JE000101", "document_status": "CO", "updated": "2026-04-10 09:30:00" }], "meta": { "pagination": null, "execute_time_ms": 16, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 5) Get Journal Entry by ID
### Request
`GET /api/v3/accounting/journal-entries/{id}`

### Required Permission Scope
- `accounting.journal_entry.read`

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
curl -X GET "https://<host>/api/v3/accounting/journal-entries/1-1-7001" -H "Authorization: Bearer <token>"
```

### Success Response Example
```json
{ "status": "OK", "data": { "document_id": "1-1-7001", "document_no": "JE000101", "updated": "2026-04-10 09:30:00", "lines": [{ "document_line_id": "1-1-7001-1", "accounts_code": "1100-000", "debit_amount": "100.00", "credit_amount": "0.00", "updated": "2026-04-10 09:30:00" }] }, "meta": { "execute_time_ms": 12, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 6) Create Journal Entry
### Request
`POST /api/v3/accounting/journal-entries`

### Required Permission Scope
- `accounting.journal_entry.write`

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
curl -X POST "https://<host>/api/v3/accounting/journal-entries" -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -d '{"organization_code":"BHH","headerarr":{"document_date":"2026-04-10"},"linearr":[{"accounts_code":"1100-000","debitamt":100},{"accounts_code":"4100-000","creditamt":100}]}'
```

### Success Response Example
```json
{ "status": "OK", "data": { "document_id": "1-1-7001", "document_no": "JE000101", "msg": "Document saved successfully", "updated": "" }, "meta": { "execute_time_ms": 23, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 7) Validate Journal Entry Action
### Request
`POST /api/v3/accounting/journal-entries/{id}/validate`

### Required Permission Scope
- `accounting.journal_entry.write`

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
curl -X POST "https://<host>/api/v3/accounting/journal-entries/1-1-7001/validate" -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -d '{"action":"void"}'
```

### Success Response Example
```json
{ "status": "OK", "data": { "valid": true, "msg": "Validation passed", "updated": "" }, "meta": { "execute_time_ms": 7, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 8) Confirm Journal Entry
### Request
`POST /api/v3/accounting/journal-entries/{id}/confirm`

### Required Permission Scope
- `accounting.journal_entry.write`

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
curl -X POST "https://<host>/api/v3/accounting/journal-entries/1-1-7001/confirm" -H "Authorization: Bearer <token>"
```

### Success Response Example
```json
{ "status": "OK", "data": { "document_id": "1-1-7001", "document_no": "JE000101", "msg": "Document confirmed successfully", "updated": "" }, "meta": { "execute_time_ms": 12, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 9) Void Journal Entry
### Request
`POST /api/v3/accounting/journal-entries/{id}/void`

### Required Permission Scope
- `accounting.journal_entry.void`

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
curl -X POST "https://<host>/api/v3/accounting/journal-entries/1-1-7001/void" -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -d '{"document_reason":"Void test"}'
```

### Success Response Example
```json
{ "status": "OK", "data": { "document_id": "1-1-7001", "document_no": "JE000101", "msg": "Document voided successfully", "updated": "" }, "meta": { "execute_time_ms": 11, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 10) Delete Journal Entry
### Request
`DELETE /api/v3/accounting/journal-entries/{id}`

### Required Permission Scope
- `accounting.journal_entry.delete`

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
curl -X DELETE "https://<host>/api/v3/accounting/journal-entries/1-1-7001" -H "Authorization: Bearer <token>"
```

### Success Response Example
```json
{ "status": "OK", "data": { "document_id": "1-1-7001", "msg": "Document deleted successfully", "updated": "" }, "meta": { "execute_time_ms": 10, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 11) Credit Control Bypass Check
### Request
`POST /api/v3/accounting/credit-control/bypass/check`

### Required Permission Scope
- `accounting.credit_control.write`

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
curl -X POST "https://<host>/api/v3/accounting/credit-control/bypass/check" -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -d '{"bypass_code":"CC-BYPASS-01"}'
```

### Success Response Example
```json
{ "status": "OK", "data": { "valid": true, "msg": "Bypass validated", "updated": "" }, "meta": { "execute_time_ms": 8, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 12) Credit Control Bypass Codes
### Request
`GET /api/v3/accounting/credit-control/bypass-codes`

### Required Permission Scope
- `accounting.credit_control.read`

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
curl -X GET "https://<host>/api/v3/accounting/credit-control/bypass-codes" -H "Authorization: Bearer <token>"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "id": "1-1-901", "code": "CC-BYPASS-01", "name": "Manager Override", "updated": "" }], "meta": { "execute_time_ms": 6, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 13) Debtors Aging Report
### Request
`GET /api/v3/accounting/reports/debtors-aging`

### Required Permission Scope
- `accounting.report.debtors.read`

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
curl -G "https://<host>/api/v3/accounting/reports/debtors-aging" -H "Authorization: Bearer <token>" --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "bpartner_no": "BP0001", "bpartner_name": "ABC Trading", "not_due": "100.00", "age_1_30": "0.00", "age_31_60": "0.00", "age_61_90": "0.00", "age_over_90": "0.00", "updated": "" }], "meta": { "execute_time_ms": 19, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 14) Creditors Aging Report
### Request
`GET /api/v3/accounting/reports/creditors-aging`

### Required Permission Scope
- `accounting.report.creditors.read`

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
curl -G "https://<host>/api/v3/accounting/reports/creditors-aging" -H "Authorization: Bearer <token>" --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{ "status": "OK", "data": [{ "bpartner_no": "BP0002", "bpartner_name": "XYZ Supplier", "not_due": "80.00", "age_1_30": "20.00", "age_31_60": "0.00", "age_61_90": "0.00", "age_over_90": "0.00", "updated": "" }], "meta": { "execute_time_ms": 19, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```

## 15) Recurring Invoice Generation
### Request
`POST /api/v3/accounting/recurring-invoices/generate`

### Required Permission Scope
- `accounting.recurring_invoice.generate`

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
curl -X POST "https://<host>/api/v3/accounting/recurring-invoices/generate" -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -d '{"organization_code":"BHH"}'
```

### Success Response Example
```json
{ "status": "OK", "data": { "generated_count": 3, "msg": "Recurring invoices generated", "updated": "" }, "meta": { "execute_time_ms": 27, "request_time": "2026-04-10 14:10:00", "response_time": "2026-04-10 14:10:00" } }
```
