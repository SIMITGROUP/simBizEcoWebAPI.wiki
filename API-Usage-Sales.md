# API Usage - Sales

## Endpoints
- `GET /api/v3/sales-orders`
- `GET /api/v3/sales-orders/{id}`
- `POST /api/v3/sales-orders`
- `POST /api/v3/sales-orders/{documentNo}/void`
- `GET /api/v3/sales-invoices`
- `GET /api/v3/sales-invoices/{id}`
- `POST /api/v3/sales-invoices`
- `POST /api/v3/sales-invoices/{documentNo}/void`
- `POST /api/v3/debtor-credit-notes`
- `GET /api/v3/debtor-credit-notes`
- `GET /api/v3/debtor-credit-notes/{id}`
- `POST /api/v3/debtor-debit-notes`
- `GET /api/v3/debtor-debit-notes`
- `GET /api/v3/debtor-debit-notes/{id}`
- `POST /api/v3/official-receipts`
- `GET /api/v3/official-receipts`
- `GET /api/v3/official-receipts/{id}`

## Lookup Pattern
- Use `GET /api/v3/sales-orders/{id}`, `GET /api/v3/sales-invoices/{id}`, `GET /api/v3/debtor-credit-notes/{id}`, `GET /api/v3/debtor-debit-notes/{id}`, and `GET /api/v3/official-receipts/{id}` when you already have the internal record id.
- Use `POST /api/v3/sales-orders/{documentNo}/void` and `POST /api/v3/sales-invoices/{documentNo}/void` when the operation is document-number based.
- Sales list endpoints return `data` as an array and `meta.pagination` with paging details.
- Detail endpoints return `data` as one object and `meta` as an empty object.

## List Sales Orders / Invoices

### Query Parameters
| Parameter | Description |
|---|---|
| `page`, `per_page` | pagination |
| `document_no` | exact document no |
| `document_status` | exact status |
| `date_from`, `date_to` | document date range |
| `updated_from`, `updated_to` | updated datetime range |
| `organization_id` / `org_id` | org filter by id |
| `organization_code` / `org_code` | org filter by code |

### Example Request
```bash
curl -G "https://<host>/api/v3/sales-orders" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "organization_code=BHH" \
  --data-urlencode "document_status=CO" \
  --data-urlencode "updated_from=2026-01-01 00:00:00" \
  --data-urlencode "updated_to=2026-12-31 23:59:59" \
  --data-urlencode "page=1" \
  --data-urlencode "per_page=20"
```

### Example Response
```json
{
  "status": "OK",
  "data": [
    {
      "id": "1-1-8001",
      "document_no": "SO000123",
      "document_status": "CO",
      "organization_code": "BHH",
      "updated": "2026-04-09 10:22:11"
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

## Get Sales Order by ID

### Example Request
```bash
curl -X GET "https://<host>/api/v3/sales-orders/1-1-8001" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support"
```

### Example Response
```json
{
  "status": "OK",
  "data": {
    "id": "1-1-8001",
    "document_no": "SO000123",
    "document_status": "CO",
    "organization_code": "BHH",
    "updated": "2026-04-09 10:22:11"
  },
  "meta": {}
}
```

## Create Sales Invoice Example

### Request
```bash
curl -X POST "https://<host>/api/v3/sales-invoices" \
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

### Success Response Shape
```json
{
  "status": "OK",
  "data": {
    "id": "1-1-8101",
    "document_no": "SI000456",
    "document_status": "DR",
    "organization_code": "BHH",
    "updated": "2026-04-09 10:22:11"
  },
  "meta": {}
}
```

## Void Sales Order Example
```bash
curl -X POST "https://<host>/api/v3/sales-orders/SO000123/void" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -H "Content-Type: application/json" \
  -d '{
    "organization_code": "BHH",
    "document_reason": "Customer cancel"
  }'
```

## Create Debtor Credit Note / Debit Note / Official Receipt

Use the same request structure as sales invoice (`headerarr` + `linearr`).

### Debtor Credit Note Example
```bash
curl -X POST "https://<host>/api/v3/debtor-credit-notes" \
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

### List Debtor Credit Notes Example
```bash
curl -G "https://<host>/api/v3/debtor-credit-notes" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "organization_code=BHH" \
  --data-urlencode "updated_from=2026-01-01 00:00:00" \
  --data-urlencode "updated_to=2026-12-31 23:59:59" \
  --data-urlencode "page=1" \
  --data-urlencode "per_page=20"
```

### List Response Example
```json
{
  "status": "OK",
  "data": [
    {
      "id": "1-1-8102",
      "document_no": "CN000012",
      "document_status": "CO",
      "organization_code": "BHH",
      "updated": "2026-04-09 10:22:11"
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
