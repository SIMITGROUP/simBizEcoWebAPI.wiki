## Purpose
This page explains how third-party systems should call Inventory APIs in SimBiz 6 API V3.

## Base URL
- `https://<host>/api/v3`

## Authentication
All inventory endpoints are protected.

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
| 1 | `/api/v3/inventory/items` | GET | List inventory items |
| 2 | `/api/v3/inventory/items/{id}` | GET | Get item by id |
| 3 | `/api/v3/inventory/items/by-code/{itemCode}` | GET | Get item by code |
| 4 | `/api/v3/inventory/items/by-barcode/{barcode}` | GET | Get item by barcode |
| 5 | `/api/v3/inventory/items/count` | GET | Get item count |
| 6 | `/api/v3/inventory/items/{id}/purchase-list` | GET | Get item purchase history |
| 7 | `/api/v3/inventory/reports/stock` | GET | Get stock report |
| 8 | `/api/v3/inventory/stocks/by-location` | GET | Get stock by location |
| 9 | `/api/v3/inventory/reference-data/{resource}` | GET | Get reference lists |
| 10 | `/api/v3/inventory/items` | POST | Create item |
| 11 | `/api/v3/inventory/items/{id}` | PATCH | Update item |

## 1) List Inventory Items
### Request
`GET /api/v3/inventory/items`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `page` | int | No | default `1` |
| `per_page` | int | No | default `50`, max `200` |
| `all` / `paginate` | string | No | `all=1` or `paginate=0` |
| `q` | string | No | search by code/name/barcode |
| `item_id` | string | No | exact item id |
| `item_code` | string | No | exact item code |
| `item_name` | string | No | partial item name |
| `item_barcode` | string | No | exact barcode |
| `category_id` / `category_code` | string | No | category filter |
| `brand_id` / `brand_code` | string | No | brand filter |
| `type_id` / `type_code` | string | No | type filter |
| `uom_id` / `uom_code` | string | No | base uom filter |
| `is_active` | string | No | `1/0/true/false/yes/no` |
| `is_stock` | string | No | `1/0/true/false/yes/no` |
| `is_purchase` | string | No | `1/0/true/false/yes/no` |
| `is_sold` | string | No | `1/0/true/false/yes/no` |
| `updated_from` | datetime | No | updated range start |
| `updated_to` | datetime | No | updated range end |
| `organization_id` / `org_id` | string | No | org filter by id |
| `organization_code` / `org_code` | string | No | org filter by code |

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data[]` | array | list of item rows |
| `data[].item_id` | string | item id |
| `data[].item_code` | string | item code |
| `data[].item_name` | string | item name |
| `data[].item_barcode` | string | item barcode |
| `data[].category_id` | string | category id |
| `data[].category_code` | string | category code |
| `data[].category_name` | string | category name |
| `data[].brand_id` | string | brand id |
| `data[].brand_code` | string | brand code |
| `data[].brand_name` | string | brand name |
| `data[].type_id` | string | type id |
| `data[].type_code` | string | type code |
| `data[].type_name` | string | type name |
| `data[].uom_id` | string | base uom id |
| `data[].uom_code` | string | base uom code |
| `data[].uom_name` | string | base uom name |
| `data[].balanceqty` | string/number | balance quantity |
| `data[].isstock` | string | stock flag (`1`/`0`) |
| `data[].ispurchase` | string | purchase flag (`1`/`0`) |
| `data[].issold` | string | sold flag (`1`/`0`) |
| `data[].purchaseprice` | string/number | default purchase price |
| `data[].sellprice` | string/number | default selling price |
| `data[].costingmethod_code` | string | costing method |
| `data[].isactive` | string | active flag (`1`/`0`) |
| `data[].created` | datetime string | created datetime |
| `data[].createdby` | string | created by |
| `data[].updated` | datetime string | updated datetime |
| `data[].updatedby` | string | updated by |
| `data[].organization_id` | string | organization id |
| `data[].organization_code` | string | organization code |
| `data[].organization_name` | string | organization name |
| `meta.filters` | object | applied filters |
| `meta.pagination` | object/null | pagination object or `null` for `all=1` |
| `meta.execute_time_ms` | int | execution time in ms |
| `meta.request_time` | datetime string | request timestamp |
| `meta.response_time` | datetime string | response timestamp |

### Example cURL
```bash
curl -G "https://<host>/api/v3/inventory/items" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "organization_code=BHH" \
  --data-urlencode "q=ITEM" \
  --data-urlencode "is_stock=1" \
  --data-urlencode "uom_code=PCS" \
  --data-urlencode "all=1"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": [
    {
      "item_id": "1-1-10",
      "item_code": "ITEM001",
      "item_name": "Sample Item",
      "item_barcode": "9551234567890",
      "category_id": "1-1-100",
      "category_code": "CAT001",
      "category_name": "General",
      "brand_id": "1-1-200",
      "brand_code": "BRAND001",
      "brand_name": "SimBiz",
      "type_id": "1-1-300",
      "type_code": "TYPE001",
      "type_name": "Stock Item",
      "uom_id": "1-1-400",
      "uom_code": "PCS",
      "uom_name": "Pieces",
      "balanceqty": "120.0000",
      "isstock": "1",
      "ispurchase": "1",
      "issold": "1",
      "purchaseprice": "12.5000",
      "sellprice": "18.0000",
      "costingmethod_code": "AVG",
      "organization_id": "1",
      "organization_code": "BHH",
      "organization_name": "BHH",
      "isactive": "1",
      "created": "2026-04-01 08:00:00",
      "createdby": "support",
      "updated": "2026-04-09 09:30:00",
      "updatedby": "support"
    }
  ],
  "meta": {
    "filters": {
      "organization_id": "1",
      "organization_code": "BHH",
      "q": "ITEM",
      "item_id": "",
      "item_code": "",
      "item_name": "",
      "item_barcode": "",
      "category_id": "",
      "category_code": "",
      "brand_id": "",
      "brand_code": "",
      "type_id": "",
      "type_code": "",
      "uom_id": "",
      "uom_code": "PCS",
      "is_active": "1",
      "is_stock": "1",
      "is_purchase": "",
      "is_sold": "",
      "updated_from": "",
      "updated_to": ""
    },
    "pagination": null,
    "execute_time_ms": 15,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 2) Get Item by ID
### Request
`GET /api/v3/inventory/items/{id}`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | single item row |
| `data.item_id` | string | item id |
| `data.item_code` | string | item code |
| `data.item_name` | string | item name |
| `data.item_barcode` | string | item barcode |
| `data.category_id` / `data.category_code` / `data.category_name` | string | category fields |
| `data.brand_id` / `data.brand_code` / `data.brand_name` | string | brand fields |
| `data.type_id` / `data.type_code` / `data.type_name` | string | type fields |
| `data.uom_id` / `data.uom_code` / `data.uom_name` | string | base uom fields |
| `data.balanceqty` | string/number | balance quantity |
| `data.isstock` / `data.ispurchase` / `data.issold` | string | stock/purchase/sold flags |
| `data.purchaseprice` / `data.sellprice` | string/number | default pricing |
| `data.costingmethod_code` | string | costing method |
| `data.isactive` | string | active flag (`1`/`0`) |
| `data.created` / `data.createdby` | datetime string / string | created audit fields |
| `data.updated` / `data.updatedby` | datetime string / string | updated audit fields |
| `data.organization_id` / `data.organization_code` / `data.organization_name` | string | organization fields |
| `meta.execute_time_ms` | int | execution time in ms |
| `meta.request_time` | datetime string | request timestamp |
| `meta.response_time` | datetime string | response timestamp |

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/inventory/items/1-1-10" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "item_id": "1-1-10",
    "item_code": "ITEM001",
    "item_name": "Sample Item",
    "item_barcode": "9551234567890",
    "category_id": "1-1-100",
    "category_code": "CAT001",
    "category_name": "General",
    "brand_id": "1-1-200",
    "brand_code": "BRAND001",
    "brand_name": "SimBiz",
    "type_id": "1-1-300",
    "type_code": "TYPE001",
    "type_name": "Stock Item",
    "uom_id": "1-1-400",
    "uom_code": "PCS",
    "uom_name": "Pieces",
    "balanceqty": "120.0000",
    "isstock": "1",
    "ispurchase": "1",
    "issold": "1",
    "purchaseprice": "12.5000",
    "sellprice": "18.0000",
    "costingmethod_code": "AVG",
    "organization_id": "1",
    "organization_code": "BHH",
    "organization_name": "BHH",
    "isactive": "1",
    "created": "2026-04-01 08:00:00",
    "createdby": "support",
    "updated": "2026-04-09 09:30:00",
    "updatedby": "support"
  },
  "meta": {
    "execute_time_ms": 9,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 3) Get Item by Code
### Request
`GET /api/v3/inventory/items/by-code/{itemCode}`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | same complete field set as get-by-id |
| `meta.execute_time_ms` | int | execution time in ms |
| `meta.request_time` | datetime string | request timestamp |
| `meta.response_time` | datetime string | response timestamp |

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/inventory/items/by-code/ITEM001" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "item_id": "1-1-10",
    "item_code": "ITEM001",
    "item_name": "Sample Item",
    "item_barcode": "9551234567890",
    "category_id": "1-1-100",
    "category_code": "CAT001",
    "category_name": "General",
    "brand_id": "1-1-200",
    "brand_code": "BRAND001",
    "brand_name": "SimBiz",
    "type_id": "1-1-300",
    "type_code": "TYPE001",
    "type_name": "Stock Item",
    "uom_id": "1-1-400",
    "uom_code": "PCS",
    "uom_name": "Pieces",
    "balanceqty": "120.0000",
    "isstock": "1",
    "ispurchase": "1",
    "issold": "1",
    "purchaseprice": "12.5000",
    "sellprice": "18.0000",
    "costingmethod_code": "AVG",
    "organization_id": "1",
    "organization_code": "BHH",
    "organization_name": "BHH",
    "isactive": "1",
    "created": "2026-04-01 08:00:00",
    "createdby": "support",
    "updated": "2026-04-09 09:30:00",
    "updatedby": "support"
  },
  "meta": {
    "execute_time_ms": 9,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 4) Get Item by Barcode
### Request
`GET /api/v3/inventory/items/by-barcode/{barcode}`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object | same complete field set as get-by-id |
| `meta.execute_time_ms` | int | execution time in ms |
| `meta.request_time` | datetime string | request timestamp |
| `meta.response_time` | datetime string | response timestamp |

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/inventory/items/by-barcode/9551234567890" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "item_id": "1-1-10",
    "item_code": "ITEM001",
    "item_name": "Sample Item",
    "item_barcode": "9551234567890",
    "category_id": "1-1-100",
    "category_code": "CAT001",
    "category_name": "General",
    "brand_id": "1-1-200",
    "brand_code": "BRAND001",
    "brand_name": "SimBiz",
    "type_id": "1-1-300",
    "type_code": "TYPE001",
    "type_name": "Stock Item",
    "uom_id": "1-1-400",
    "uom_code": "PCS",
    "uom_name": "Pieces",
    "balanceqty": "120.0000",
    "isstock": "1",
    "ispurchase": "1",
    "issold": "1",
    "purchaseprice": "12.5000",
    "sellprice": "18.0000",
    "costingmethod_code": "AVG",
    "organization_id": "1",
    "organization_code": "BHH",
    "organization_name": "BHH",
    "isactive": "1",
    "created": "2026-04-01 08:00:00",
    "createdby": "support",
    "updated": "2026-04-09 09:30:00",
    "updatedby": "support"
  },
  "meta": {
    "execute_time_ms": 9,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 5) Item Count
### Request
`GET /api/v3/inventory/items/count`

### Query Parameters
Same as `GET /api/v3/inventory/items`.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `rowcount`, `updated`

### Example cURL
```bash
curl -G "https://<host>/api/v3/inventory/items/count" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "rowcount": 128,
    "updated": ""
  },
  "meta": {
    "execute_time_ms": 9,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 6) Item Purchase List
### Request
`GET /api/v3/inventory/items/{id}/purchase-list`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `updated_from` | datetime | No | updated range start |
| `updated_to` | datetime | No | updated range end |
| `organization_id` / `org_id` | string | No | org filter by id |
| `organization_code` / `org_code` | string | No | org filter by code |

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `document_id`, `document_no`, `document_type`, `document_date`, `document_status`
- `documentline_id`, `item_id`, `item_code`, `item_name`, `quantity`, `uom_code`
- `bpartner_id`, `bpartner_no`, `bpartner_name`, `updated`

### Example cURL
```bash
curl -G "https://<host>/api/v3/inventory/items/1-1-10/purchase-list" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": [
    {
      "document_id": "1-1-9001",
      "document_no": "PI000123",
      "document_type": "PI",
      "document_date": "2026-04-09",
      "document_status": "CO",
      "documentline_id": "1-1-9001-1",
      "item_id": "1-1-10",
      "item_code": "ITEM001",
      "item_name": "Sample Item",
      "quantity": "10.0000",
      "uom_code": "PCS",
      "bpartner_id": "1-1-1",
      "bpartner_no": "BP0001",
      "bpartner_name": "ABC Supplier",
      "updated": "2026-04-09 11:00:00"
    }
  ],
  "meta": {
    "execute_time_ms": 13,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 7) Stock Report
### Request
`GET /api/v3/inventory/reports/stock`

### Query Parameters
Same filter set as `GET /api/v3/inventory/items`.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `item_id/code/name`, `category_id/code/name`, `brand_id/code/name`, `type_id/code/name`
- `uom_id/code/name`, `organization_id/code/name`, `basequantity`, `updated`

### Example cURL
```bash
curl -G "https://<host>/api/v3/inventory/reports/stock" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": [
    {
      "item_id": "1-1-10",
      "item_code": "ITEM001",
      "item_name": "Sample Item",
      "basequantity": "25.0000",
      "uom_code": "PCS",
      "organization_id": "1",
      "organization_code": "BHH",
      "organization_name": "BHH",
      "updated": "2026-04-09 09:30:00"
    }
  ],
  "meta": {
    "execute_time_ms": 14,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 8) Stocks by Location
### Request
`GET /api/v3/inventory/stocks/by-location`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `branch_id` | string | No | branch filter |
| `item_codes` | string | No | comma-separated item codes |
| `separate_location` | int/string | No | `1` to split by location |
| `updated_from` | datetime | No | updated range start |
| `updated_to` | datetime | No | updated range end |
| `organization_id` / `org_id` | string | No | org filter by id |
| `organization_code` / `org_code` | string | No | org filter by code |

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `item_id/code/name`, `location_id/code/name`
- `uom_id/code/name`, `basequantity`
- `organization_id/code/name`, `updated`

### Example cURL
```bash
curl -G "https://<host>/api/v3/inventory/stocks/by-location" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "organization_code=BHH" \
  --data-urlencode "separate_location=1"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": [
    {
      "item_id": "1-1-10",
      "item_code": "ITEM001",
      "item_name": "Sample Item",
      "location_id": "1-1-500",
      "location_code": "MAIN",
      "location_name": "Main Store",
      "basequantity": "12.0000",
      "uom_id": "1-1-400",
      "uom_code": "PCS",
      "uom_name": "Pieces",
      "organization_id": "1",
      "organization_code": "BHH",
      "organization_name": "BHH",
      "updated": "2026-04-09 09:30:00"
    }
  ],
  "meta": {
    "execute_time_ms": 16,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 9) Reference Data
### Request
`GET /api/v3/inventory/reference-data/{resource}`

### Query Parameters
| Parameter | Type | Required | Notes |
|---|---|---|---|
| `organization_id` / `org_id` | string | No | org filter by id |
| `organization_code` / `org_code` | string | No | org filter by code |

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `id`, `code`, `name`, `updated`

### Example cURL
```bash
curl -G "https://<host>/api/v3/inventory/reference-data/categories" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "organization_code=BHH"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": [
    { "id": "1-1-100", "code": "CAT001", "name": "General", "updated": "" }
  ],
  "meta": {
    "execute_time_ms": 5,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 10) Create Item
### Request
`POST /api/v3/inventory/items`

Body is required (JSON).

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `organization_id` / `organization_code` | No | valid org id/code | token org fallback when omitted |
| `data` | Yes | object | root payload object |
| `data.header.item_code` | Yes | non-empty string | item code |
| `data.header.item_name` | Yes | non-empty string | item name |
| `data.header.category_id` / `data.header.category_code` | No | valid id/code | category reference |
| `data.header.brand_id` / `data.header.brand_code` | No | valid id/code | brand reference |
| `data.header.type_id` / `data.header.type_code` | No | valid id/code | type reference |
| `data.line.baseuom_code` | Yes | valid uom code | base UOM |
| `data.line.isstock` / `data.line.issold` / `data.line.ispurchase` | No | `1` or `0` | item flags |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `item_id`, `item_code`, `msg`, `updated`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/inventory/items" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -H "Content-Type: application/json" \
  -d '{
    "organization_code": "BHH",
    "data": {
      "header": {
        "item_code": "ITEM-API-001",
        "item_name": "API Created Item",
        "category_code": "CAT001",
        "type_code": "TYPE001",
        "brand_code": "BRAND001"
      },
      "line": {
        "baseuom_code": "PCS",
        "isstock": "1",
        "issold": "1",
        "ispurchase": "1"
      }
    }
  }'
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "item_id": "1-1-10",
    "item_code": "ITEM-API-001",
    "msg": "Item saved successfully",
    "updated": ""
  },
  "meta": {
    "execute_time_ms": 25,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 11) Update Item
### Request
`PATCH /api/v3/inventory/items/{id}`

`{id}` is the target item id.  
Body is required (JSON) and carries changed values.

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `organization_id` / `organization_code` | No | valid org id/code | token org fallback when omitted |
| `data` | Yes | object | root payload object |
| `data.header.item_name` | No | non-empty string | update name |
| `data.header.category_id` / `data.header.category_code` | No | valid id/code | category update |
| `data.header.brand_id` / `data.header.brand_code` | No | valid id/code | brand update |
| `data.header.type_id` / `data.header.type_code` | No | valid id/code | type update |
| `data.line.baseuom_code` | No | valid uom code | update UOM |
| `data.line.isstock` / `data.line.issold` / `data.line.ispurchase` | No | `1` or `0` | update flags |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `item_id`, `item_code`, `msg`, `updated`

### Example cURL
```bash
curl -X PATCH "https://<host>/api/v3/inventory/items/1-1-10" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  -H "Content-Type: application/json" \
  -d '{
    "organization_code": "BHH",
    "data": {
      "header": {
        "item_name": "API Updated Item"
      }
    }
  }'
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "item_id": "1-1-10",
    "item_code": "ITEM-API-001",
    "msg": "Item updated successfully",
    "updated": ""
  },
  "meta": {
    "execute_time_ms": 19,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```
