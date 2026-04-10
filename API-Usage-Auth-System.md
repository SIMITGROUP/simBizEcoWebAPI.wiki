## Purpose
This page explains how third-party systems should authenticate and perform basic system checks in SimBiz 6 API V3.

## Related Auth Design (Planned Hardening)
- [Auth Module Overview](Auth-Module-Overview)
- [Auth Permission Model](Auth-Permission-Model)
- [Auth Data Model](Auth-Data-Model)
- [Auth Endpoint Spec](Auth-Endpoint-Spec)
- [Auth Implementation Notes](Auth-Implementation-Notes)

## Base URL
- `https://<host>/api/v3`

## Endpoint Summary
| No. | Endpoint | Method | Purpose |
|---:|---|---|---|
| 1 | [`/api/v3/auth/token`](#1-get-app-token-recommended) | POST | Get app bearer token (recommended) |
| 2 | [`/api/v3/token`](#2-get-token-legacy-user-secret) | POST | Get legacy user token (compatibility) |
| 3 | [`/api/v3/health`](#3-health-check) | GET | Check API service health |

<a id="1-get-token"></a>
## 1) Get App Token (Recommended)
### Request
`POST /api/v3/auth/token`

Body is required (JSON).

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `grant_type` | No | `client_credentials` | default `client_credentials` |
| `client_id` | Yes | non-empty string | app client id |
| `client_secret` | Yes | non-empty string | app client secret |
| `organization_code` | No | valid organization code | required when app has multiple org access and no default org |
| `organization_id` | No | valid organization id | alternative to `organization_code` |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `access_token`, `token_type`, `expires_in`, `expires_at`, `app_code`, `organization_id`, `organization_code`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/auth/token" \
  -H "Content-Type: application/json" \
  -d '{
    "grant_type": "client_credentials",
    "client_id": "<client-id>",
    "client_secret": "<client-secret>",
    "organization_code": "BHH"
  }'
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "access_token": "<token-value>",
    "token_type": "Bearer",
    "expires_in": 3600,
    "expires_at": "2026-04-10 15:10:00",
    "app_code": "EXT_APP",
    "organization_id": "1",
    "organization_code": "BHH"
  },
  "meta": {
    "execute_time_ms": 12,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 2) Get Token (Legacy User Secret)
### Request
`POST /api/v3/token`

Body is required (JSON).

Body Parameters:
| Field | Required | Accepted Value / Format | Notes |
|---|---|---|---|
| `uid` | Yes | non-empty string | integration user id |
| `secret` | Yes | non-empty string | integration secret |
| `organization_code` | No | valid organization code | recommended for multi-org integrations |

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `uid`, `organization_id`, `organization_code`, `token`, `expires_at`, `updated`

### Example cURL
```bash
curl -X POST "https://<host>/api/v3/token" \
  -H "Content-Type: application/json" \
  -d '{
    "uid": "support",
    "secret": "<api-secret>",
    "organization_code": "BHH"
  }'
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "uid": "support",
    "organization_id": "1",
    "organization_code": "BHH",
    "token": "<token-value>",
    "expires_at": "2026-04-09 15:55:00",
    "updated": ""
  },
  "meta": {
    "execute_time_ms": 12,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## 3) Health Check
### Request
`GET /api/v3/health`

### Query Parameters
None.

### Response Fields
| Field | Type | Notes |
|---|---|---|
| `data` | object/array | Endpoint payload. See success response example for exact fields. |
| `meta` | object | Standard metadata including timing fields. |

- `name`, `status`, `updated`

### Example cURL
```bash
curl -X GET "https://<host>/api/v3/health"
```

### Success Response Example
```json
{
  "status": "OK",
  "data": {
    "name": "SimBiz 6 API V3",
    "status": "UP",
    "updated": ""
  },
  "meta": {
    "execute_time_ms": 2,
    "request_time": "2026-04-10 14:10:00",
    "response_time": "2026-04-10 14:10:00"
  }
}
```

## Authentication Note (For Protected APIs)
Recommended:
- Use token from `POST /api/v3/auth/token` and pass:
- `Authorization: Bearer <access_token>`

Legacy compatibility:
- Use token from `POST /api/v3/token` and pass:
- `Authorization: Bearer <token>`
- `x-uid: <uid>`
