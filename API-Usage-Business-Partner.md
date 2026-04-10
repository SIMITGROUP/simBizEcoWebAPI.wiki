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
| `with_details` | string | No | `1/true/yes` to include `address[]` and `contact[]` in list rows |
| `organization_id` / `org_id` | string | No | org filter by id |
| `organization_code` / `org_code` | string | No | org filter by code |

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data[]` | array | list of business partner rows |
| `data[].bpartner_id` | string | business partner id |
| `data[].bpartner_no` | string | business partner no |
| `data[].bpartner_name` | string | business partner name |
| `data[].group_id` | string | group id |
| `data[].group_code` | string | group code |
| `data[].group_name` | string | group name |
| `data[].industry_id` | string | industry id |
| `data[].industry_code` | string | industry code |
| `data[].industry_name` | string | industry name |
| `data[].organization_id` | string | organization id |
| `data[].organization_code` | string | organization code |
| `data[].organization_name` | string | organization name |
| `data[].currency_code` | string | currency code |
| `data[].isdebtor` | string | debtor flag (`1`/`0`) |
| `data[].iscreditor` | string | creditor flag (`1`/`0`) |
| `data[].isactive` | string | active flag (`1`/`0`) |
| `data[].updated` | datetime string | `YYYY-MM-DD HH:MM:SS` or empty |
| `data[].address[]` | array | present when `with_details=1` |
| `data[].address[].address_id` | string | address id |
| `data[].address[].address_name` | string | address label |
| `data[].address[].address_seq` | string | address sequence |
| `data[].address[].address_street1` | string | street line 1 |
| `data[].address[].address_street2` | string | street line 2 |
| `data[].address[].address_street3` | string | street line 3 |
| `data[].address[].address_street4` | string | street line 4 |
| `data[].address[].address_postcode` | string | postcode |
| `data[].address[].address_city` | string | city |
| `data[].address[].address_area` | string | area id |
| `data[].address[].address_area_code` | string | area code |
| `data[].address[].address_area_name` | string | area name |
| `data[].address[].address_country` | string | country code |
| `data[].address[].address_country_name` | string | country name |
| `data[].address[].address_tel1` | string | tel 1 |
| `data[].address[].address_tel2` | string | tel 2 |
| `data[].address[].address_fax` | string | fax |
| `data[].address[].address_desc` | string | description |
| `data[].address[].isshipment` | string | shipment flag (`1`/`0`) |
| `data[].address[].isinvoice` | string | invoice flag (`1`/`0`) |
| `data[].address[].isactive` | string | active flag (`1`/`0`) |
| `data[].address[].updated` | datetime string | `YYYY-MM-DD HH:MM:SS` or empty |
| `data[].contact[]` | array | present when `with_details=1` |
| `data[].contact[].contacts_id` | string | contact id |
| `data[].contact[].contacts_code` | string | contact code |
| `data[].contact[].contacts_name` | string | contact name |
| `data[].contact[].alternatename` | string | alternate name |
| `data[].contact[].description` | string | description |
| `data[].contact[].greeting` | string | greeting |
| `data[].contact[].email` | string | email |
| `data[].contact[].hpno` | string | mobile no 1 |
| `data[].contact[].hpno2` | string | mobile no 2 |
| `data[].contact[].tel_1` | string | tel 1 |
| `data[].contact[].tel_2` | string | tel 2 |
| `data[].contact[].fax` | string | fax |
| `data[].contact[].department` | string | department |
| `data[].contact[].uid` | string | uid |
| `data[].contact[].ic_no` | string | ic no |
| `data[].contact[].races_id` | string | race id |
| `data[].contact[].races_code` | string | race code |
| `data[].contact[].races_name` | string | race name |
| `data[].contact[].gender` | string | gender |
| `data[].contact[].language` | string | language |
| `data[].contact[].dateofbirth` | date string | `YYYY-MM-DD` or empty |
| `data[].contact[].seqno` | string | sequence |
| `data[].contact[].isactive` | string | active flag (`1`/`0`) |
| `data[].contact[].updated` | datetime string | `YYYY-MM-DD HH:MM:SS` or empty |
| `meta.pagination` | object/null | pagination object or `null` for `all=1` |
| `meta.execute_time_ms` | int | execution time in ms |
| `meta.request_time` | datetime string | request timestamp |
| `meta.response_time` | datetime string | response timestamp |

### Example cURL
```bash
curl -G "https://<host>/api/v3/business-partners" \
  -H "Authorization: Bearer <token>" \
  -H "x-uid: support" \
  --data-urlencode "organization_code=BHH" \
  --data-urlencode "is_debtor=1" \
  --data-urlencode "with_details=1" \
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
      "updated": "2026-04-09 10:15:00",
      "address": [
        {
          "address_id": "AD001",
          "address_name": "HQ",
          "address_seq": "1",
          "address_street1": "No 1 Jalan A",
          "address_street2": "",
          "address_street3": "",
          "address_street4": "",
          "address_postcode": "50450",
          "address_city": "Kuala Lumpur",
          "address_area": "AR01",
          "address_area_code": "KL",
          "address_area_name": "Kuala Lumpur",
          "address_country": "MY",
          "address_country_name": "Malaysia",
          "address_tel1": "03-12345678",
          "address_tel2": "",
          "address_fax": "",
          "address_desc": "",
          "isshipment": "1",
          "isinvoice": "1",
          "isactive": "1",
          "updated": "2026-04-09 10:15:00"
        }
      ],
      "contact": [
        {
          "contacts_id": "CT001",
          "contacts_code": "PIC01",
          "contacts_name": "John Tan",
          "alternatename": "",
          "description": "",
          "greeting": "mr",
          "email": "john@example.com",
          "hpno": "0123456789",
          "hpno2": "",
          "tel_1": "",
          "tel_2": "",
          "fax": "",
          "department": "Sales",
          "uid": "",
          "ic_no": "",
          "races_id": "R01",
          "races_code": "CH",
          "races_name": "Chinese",
          "gender": "m",
          "language": "en",
          "dateofbirth": "",
          "seqno": "1",
          "isactive": "1",
          "updated": "2026-04-09 10:15:00"
        }
      ]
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
| Field | Type | Notes |
|---|---|---|
| `data` | object | single business partner row |
| `data.bpartner_id` | string | business partner id |
| `data.bpartner_no` | string | business partner no |
| `data.bpartner_name` | string | business partner name |
| `data.group_id` | string | group id |
| `data.group_code` | string | group code |
| `data.group_name` | string | group name |
| `data.industry_id` | string | industry id |
| `data.industry_code` | string | industry code |
| `data.industry_name` | string | industry name |
| `data.organization_id` | string | organization id |
| `data.organization_code` | string | organization code |
| `data.organization_name` | string | organization name |
| `data.currency_code` | string | currency code |
| `data.isdebtor` | string | debtor flag (`1`/`0`) |
| `data.iscreditor` | string | creditor flag (`1`/`0`) |
| `data.updated` | datetime string | `YYYY-MM-DD HH:MM:SS` or empty |
| `data.address[]` | array | multiple address rows |
| `data.address[].address_id` | string | address id |
| `data.address[].address_name` | string | address label |
| `data.address[].address_seq` | string | address sequence |
| `data.address[].address_street1` | string | street line 1 |
| `data.address[].address_street2` | string | street line 2 |
| `data.address[].address_street3` | string | street line 3 |
| `data.address[].address_street4` | string | street line 4 |
| `data.address[].address_postcode` | string | postcode |
| `data.address[].address_city` | string | city |
| `data.address[].address_area` | string | area id |
| `data.address[].address_area_code` | string | area code |
| `data.address[].address_area_name` | string | area name |
| `data.address[].address_country` | string | country code |
| `data.address[].address_country_name` | string | country name |
| `data.address[].address_tel1` | string | tel 1 |
| `data.address[].address_tel2` | string | tel 2 |
| `data.address[].address_fax` | string | fax |
| `data.address[].address_desc` | string | description |
| `data.address[].isshipment` | string | shipment flag (`1`/`0`) |
| `data.address[].isinvoice` | string | invoice flag (`1`/`0`) |
| `data.address[].isactive` | string | active flag (`1`/`0`) |
| `data.address[].updated` | datetime string | `YYYY-MM-DD HH:MM:SS` or empty |
| `data.contact[]` | array | multiple contact rows |
| `data.contact[].contacts_id` | string | contact id |
| `data.contact[].contacts_code` | string | contact code |
| `data.contact[].contacts_name` | string | contact name |
| `data.contact[].alternatename` | string | alternate name |
| `data.contact[].description` | string | description |
| `data.contact[].greeting` | string | greeting |
| `data.contact[].email` | string | email |
| `data.contact[].hpno` | string | mobile no 1 |
| `data.contact[].hpno2` | string | mobile no 2 |
| `data.contact[].tel_1` | string | tel 1 |
| `data.contact[].tel_2` | string | tel 2 |
| `data.contact[].fax` | string | fax |
| `data.contact[].department` | string | department |
| `data.contact[].uid` | string | uid |
| `data.contact[].ic_no` | string | ic no |
| `data.contact[].races_id` | string | race id |
| `data.contact[].races_code` | string | race code |
| `data.contact[].races_name` | string | race name |
| `data.contact[].gender` | string | gender |
| `data.contact[].language` | string | language |
| `data.contact[].dateofbirth` | date string | `YYYY-MM-DD` or empty |
| `data.contact[].seqno` | string | sequence |
| `data.contact[].isactive` | string | active flag (`1`/`0`) |
| `data.contact[].updated` | datetime string | `YYYY-MM-DD HH:MM:SS` or empty |
| `meta.execute_time_ms` | int | execution time in ms |
| `meta.request_time` | datetime string | request timestamp |
| `meta.response_time` | datetime string | response timestamp |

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
    "updated": "2026-04-09 10:15:00",
    "address": [
      {
        "address_id": "AD001",
        "address_name": "HQ",
        "address_seq": "1",
        "address_street1": "No 1 Jalan A",
        "address_street2": "",
        "address_street3": "",
        "address_street4": "",
        "address_postcode": "50450",
        "address_city": "Kuala Lumpur",
        "address_area": "AR01",
        "address_area_code": "KL",
        "address_area_name": "Kuala Lumpur",
        "address_country": "MY",
        "address_country_name": "Malaysia",
        "address_tel1": "03-12345678",
        "address_tel2": "",
        "address_fax": "",
        "address_desc": "",
        "isshipment": "1",
        "isinvoice": "1",
        "isactive": "1",
        "updated": "2026-04-09 10:15:00"
      }
    ],
    "contact": [
      {
        "contacts_id": "CT001",
        "contacts_code": "PIC01",
        "contacts_name": "John Tan",
        "alternatename": "",
        "description": "",
        "greeting": "mr",
        "email": "john@example.com",
        "hpno": "0123456789",
        "hpno2": "",
        "tel_1": "",
        "tel_2": "",
        "fax": "",
        "department": "Sales",
        "uid": "",
        "ic_no": "",
        "races_id": "R01",
        "races_code": "CH",
        "races_name": "Chinese",
        "gender": "m",
        "language": "en",
        "dateofbirth": "",
        "seqno": "1",
        "isactive": "1",
        "updated": "2026-04-09 10:15:00"
      }
    ]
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
| Field | Type | Notes |
|---|---|---|
| `data` | object | single business partner row |
| `data.bpartner_id` | string | business partner id |
| `data.bpartner_no` | string | business partner no |
| `data.bpartner_name` | string | business partner name |
| `data.group_id` | string | group id |
| `data.group_code` | string | group code |
| `data.group_name` | string | group name |
| `data.industry_id` | string | industry id |
| `data.industry_code` | string | industry code |
| `data.industry_name` | string | industry name |
| `data.organization_id` | string | organization id |
| `data.organization_code` | string | organization code |
| `data.organization_name` | string | organization name |
| `data.currency_code` | string | currency code |
| `data.isdebtor` | string | debtor flag (`1`/`0`) |
| `data.iscreditor` | string | creditor flag (`1`/`0`) |
| `data.updated` | datetime string | `YYYY-MM-DD HH:MM:SS` or empty |
| `data.address[]` | array | multiple address rows |
| `data.address[].address_id` | string | address id |
| `data.address[].address_name` | string | address label |
| `data.address[].address_seq` | string | address sequence |
| `data.address[].address_street1` | string | street line 1 |
| `data.address[].address_street2` | string | street line 2 |
| `data.address[].address_street3` | string | street line 3 |
| `data.address[].address_street4` | string | street line 4 |
| `data.address[].address_postcode` | string | postcode |
| `data.address[].address_city` | string | city |
| `data.address[].address_area` | string | area id |
| `data.address[].address_area_code` | string | area code |
| `data.address[].address_area_name` | string | area name |
| `data.address[].address_country` | string | country code |
| `data.address[].address_country_name` | string | country name |
| `data.address[].address_tel1` | string | tel 1 |
| `data.address[].address_tel2` | string | tel 2 |
| `data.address[].address_fax` | string | fax |
| `data.address[].address_desc` | string | description |
| `data.address[].isshipment` | string | shipment flag (`1`/`0`) |
| `data.address[].isinvoice` | string | invoice flag (`1`/`0`) |
| `data.address[].isactive` | string | active flag (`1`/`0`) |
| `data.address[].updated` | datetime string | `YYYY-MM-DD HH:MM:SS` or empty |
| `data.contact[]` | array | multiple contact rows |
| `data.contact[].contacts_id` | string | contact id |
| `data.contact[].contacts_code` | string | contact code |
| `data.contact[].contacts_name` | string | contact name |
| `data.contact[].alternatename` | string | alternate name |
| `data.contact[].description` | string | description |
| `data.contact[].greeting` | string | greeting |
| `data.contact[].email` | string | email |
| `data.contact[].hpno` | string | mobile no 1 |
| `data.contact[].hpno2` | string | mobile no 2 |
| `data.contact[].tel_1` | string | tel 1 |
| `data.contact[].tel_2` | string | tel 2 |
| `data.contact[].fax` | string | fax |
| `data.contact[].department` | string | department |
| `data.contact[].uid` | string | uid |
| `data.contact[].ic_no` | string | ic no |
| `data.contact[].races_id` | string | race id |
| `data.contact[].races_code` | string | race code |
| `data.contact[].races_name` | string | race name |
| `data.contact[].gender` | string | gender |
| `data.contact[].language` | string | language |
| `data.contact[].dateofbirth` | date string | `YYYY-MM-DD` or empty |
| `data.contact[].seqno` | string | sequence |
| `data.contact[].isactive` | string | active flag (`1`/`0`) |
| `data.contact[].updated` | datetime string | `YYYY-MM-DD HH:MM:SS` or empty |
| `meta.execute_time_ms` | int | execution time in ms |
| `meta.request_time` | datetime string | request timestamp |
| `meta.response_time` | datetime string | response timestamp |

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
    "updated": "2026-04-09 10:15:00",
    "address": [
      {
        "address_id": "AD001",
        "address_name": "HQ",
        "address_seq": "1",
        "address_street1": "No 1 Jalan A",
        "address_street2": "",
        "address_street3": "",
        "address_street4": "",
        "address_postcode": "50450",
        "address_city": "Kuala Lumpur",
        "address_area": "AR01",
        "address_area_code": "KL",
        "address_area_name": "Kuala Lumpur",
        "address_country": "MY",
        "address_country_name": "Malaysia",
        "address_tel1": "03-12345678",
        "address_tel2": "",
        "address_fax": "",
        "address_desc": "",
        "isshipment": "1",
        "isinvoice": "1",
        "isactive": "1",
        "updated": "2026-04-09 10:15:00"
      }
    ],
    "contact": [
      {
        "contacts_id": "CT001",
        "contacts_code": "PIC01",
        "contacts_name": "John Tan",
        "alternatename": "",
        "description": "",
        "greeting": "mr",
        "email": "john@example.com",
        "hpno": "0123456789",
        "hpno2": "",
        "tel_1": "",
        "tel_2": "",
        "fax": "",
        "department": "Sales",
        "uid": "",
        "ic_no": "",
        "races_id": "R01",
        "races_code": "CH",
        "races_name": "Chinese",
        "gender": "m",
        "language": "en",
        "dateofbirth": "",
        "seqno": "1",
        "isactive": "1",
        "updated": "2026-04-09 10:15:00"
      }
    ]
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
| Field | Type | Notes |
|---|---|---|
| `data[]` | array | list of BP group rows |
| `data[].id` | string | group id |
| `data[].code` | string | group code |
| `data[].name` | string | group name |
| `data[].updated` | datetime string | `YYYY-MM-DD HH:MM:SS` or empty |
| `meta.execute_time_ms` | int | execution time in ms |
| `meta.request_time` | datetime string | request timestamp |
| `meta.response_time` | datetime string | response timestamp |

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
| Field | Type | Notes |
|---|---|---|
| `data[]` | array | list of BP industry rows |
| `data[].id` | string | industry id |
| `data[].code` | string | industry code |
| `data[].name` | string | industry name |
| `data[].updated` | datetime string | `YYYY-MM-DD HH:MM:SS` or empty |
| `meta.execute_time_ms` | int | execution time in ms |
| `meta.request_time` | datetime string | request timestamp |
| `meta.response_time` | datetime string | response timestamp |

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

Body is required (JSON object with `header` and `line`).

Body Parameters (root):
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `header` | Yes | object | header payload |
| `line` | Yes | object | line payload |
| `address` | No | array | optional address rows |
| `contact` | No | array | optional contact rows |

Body Parameters (`header`):
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `header.organization_id` | No | valid organization id | use id or code |
| `header.organization_code` | No | valid organization code | use id or code |
| `header.bpartner_no` | Yes | non-empty string | unique partner number |
| `header.bpartner_name` | Yes | non-empty string | partner display name |
| `header.group_id` / `header.group_code` | No | valid group id/code | if code provided, must exist |
| `header.industry_id` / `header.industry_code` | No | valid industry id/code | if code provided, must exist |
| `header.isactive` | No | `1` or `0` | default from server if omitted |
| `header.registered_date` | No | `YYYY-MM-DD` | optional |
| `header.document_date` | No | `YYYY-MM-DD` | optional |
| `header.gstno` | No | string | optional |
| `header.companyno` | No | string | optional |
| `header.alternatename` | No | string | optional |
| `header.bankname` / `header.bankaccountno` / `header.bankaccountname` | No | string | optional |
| `header.shortremarks` / `header.description` / `header.tooltips` | No | string | optional |
| `header.uname` / `header.pass` | No | string | optional |
| `header.inchargeperson` | No | string | optional |
| `header.seqno` | No | integer string | optional |
| `header.membergroup_id` / `header.membergroup_code` | No | valid member group id/code | if code provided, must exist |

Body Parameters (`line`):
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `line.currency_code` | Yes | valid currency code | example `MYR` |
| `line.isdebtor` | No | `1` or `0` | debtor flag |
| `line.iscreditor` | No | `1` or `0` | creditor flag |
| `line.deliveryterm_id` / `line.deliveryterm_code` | No | valid id/code | optional |
| `line.tax_id` / `line.tax_code` | No | valid id/code | optional |
| `line.salesterms_id` / `line.salesterms_code` | No | valid id/code | optional |
| `line.purchaseterms_id` / `line.purchaseterms_code` | No | valid id/code | optional |
| `line.salespricetag_id` / `line.salespricetag_code` | No | valid id/code | optional |
| `line.purchasepricetag_id` / `line.purchasepricetag_code` | No | valid id/code | optional |
| `line.debtoraccounts_id` / `line.debtoraccounts_code` | No | valid id/code | optional |
| `line.creditoraccounts_id` / `line.creditoraccounts_code` | No | valid id/code | optional |
| `line.salesagent_id` / `line.salesagent_code` | No | valid id/code | optional |
| `line.istransporter` / `line.isprospect` / `line.isdealer` | No | `1` or `0` | optional flags |
| `line.termcontrol` | No | `1` or `0` | optional |
| `line.linkorganization_id` / `line.linkorganization_code` | No | valid id/code | optional |
| `line.linkbranch_id` / `line.linkbranch_code` | No | valid id/code | optional |
| `line.purchaselimit` / `line.saleslimit` | No | decimal string | optional |
| `line.iscontrolsaleslimit` / `line.iscontrolsalesterm` / `line.iscontrolpurchaselimit` / `line.iscontrolpurchaseterm` | No | `1` or `0` | optional flags |

Body Parameters (`address[]`, optional):
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `address[].address_name` | No | string | label |
| `address[].address_seq` | No | integer string | sequence |
| `address[].address_street1..4` | No | string | street lines |
| `address[].address_postcode` / `address[].address_city` | No | string | location |
| `address[].address_area` / `address[].address_country` | No | valid code/id | optional |
| `address[].address_tel1` / `address[].address_tel2` / `address[].address_fax` | No | string | contact |
| `address[].isshipment` / `address[].isinvoice` / `address[].isactive` | No | `1` or `0` | flags |

Body Parameters (`contact[]`, optional):
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `contact[].contacts_code` / `contact[].contacts_name` | No | string | contact identity |
| `contact[].email` | No | email string | optional |
| `contact[].hpno` / `contact[].hpno2` / `contact[].tel_1` / `contact[].tel_2` / `contact[].fax` | No | string | phone fields |
| `contact[].greeting` | No | string | e.g. `mr`, `ms` |
| `contact[].gender` | No | `m` or `f` | optional |
| `contact[].dateofbirth` | No | `YYYY-MM-DD` | optional |
| `contact[].isactive` | No | `1` or `0` | optional |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data.status` | string | command status (`OK`) |
| `data.document_id` | string | created business partner id |
| `data.updated` | datetime string | empty string in command response |
| `meta.execute_time_ms` | int | execution time in ms |
| `meta.request_time` | datetime string | request timestamp |
| `meta.response_time` | datetime string | response timestamp |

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

`{id}` is the target business partner id (path parameter).  
Updated values must be sent in JSON body.

Body Parameters (root):
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `header` | Yes | object | header payload |
| `line` | Yes | object | line payload |

Body Parameters (`header`):
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `header.bpartner_id` | No | valid business partner id | auto-filled from path `{id}` if omitted |
| `header.bpartner_no` | No | valid partner no | can be used for matching if id not supplied |
| `header.bpartner_name` | No | non-empty string | update partner name |
| `header.group_id` / `header.group_code` | No | valid group id/code | optional |
| `header.industry_id` / `header.industry_code` | No | valid industry id/code | optional |
| `header.isactive` | No | `1` or `0` | active flag |
| `header.organization_id` / `header.organization_code` | No | valid org id/code | optional |
| other `header` fields from create section | No | same accepted values | optional updates |

Body Parameters (`line`):
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `line.currency_code` | Yes | valid currency code | required by current update flow |
| `line.isdebtor` / `line.iscreditor` | No | `1` or `0` | optional |
| id/code pair fields in create section | No | valid id/code | optional |
| limit/control fields in create section | No | decimal / `1` or `0` | optional |

Update behavior notes:
- If `header.bpartner_id` is missing, API auto-fills it from `{id}` path parameter.
- API can update by `header.bpartner_id` or `header.bpartner_no`; if both are empty, update fails.
- `address` and `contact` are not processed by current PATCH flow; use BP-specific maintenance flow if address/contact updates are required.

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data.status` | string | command status (`OK`) |
| `data.document_id` | string | updated business partner id |
| `data.updated` | datetime string | empty string in command response |
| `meta.execute_time_ms` | int | execution time in ms |
| `meta.request_time` | datetime string | request timestamp |
| `meta.response_time` | datetime string | response timestamp |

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
