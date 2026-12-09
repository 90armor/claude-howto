<!-- i18n-source: 07-plugins/documentation/templates/api-endpoint.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

# [METHOD] /api/v1/[endpoint]

<a id="description"></a>

## ဖော်ပြချက်
ဒီ endpoint က ဘာလုပ်လဲ ဆိုတာ အတိုချုပ် ရှင်းပြချက်။

## Authentication
လိုအပ်တဲ့ authentication နည်းလမ်း (ဥပမာ Bearer token)။

<a id="parameters"></a>

## Parameter တွေ

<a id="path-parameters"></a>

### Path Parameter တွေ
| နာမည် | Type | လိုအပ် | ဖော်ပြချက် |
|------|------|----------|-------------|
| id | string | လို | Resource ID |

<a id="query-parameters"></a>

### Query Parameter တွေ
| နာမည် | Type | လိုအပ် | ဖော်ပြချက် |
|------|------|----------|-------------|
| page | integer | မလို | Page နံပါတ် (default: 1) |
| limit | integer | မလို | Page တစ်ခုစာ item အရေအတွက် (default: 20) |

### Request Body
```json
{
  "field": "value"
}
```

<a id="responses"></a>

## Response တွေ

### 200 OK
```json
{
  "success": true,
  "data": {
    "id": "123",
    "name": "Example"
  }
}
```

### 400 Bad Request
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input"
  }
}
```

### 404 Not Found
```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "Resource not found"
  }
}
```

<a id="examples"></a>

## နမူနာတွေ

### cURL
```bash
curl -X GET "https://api.example.com/api/v1/endpoint" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json"
```

### JavaScript
```javascript
const response = await fetch('/api/v1/endpoint', {
  headers: {
    'Authorization': 'Bearer token',
    'Content-Type': 'application/json'
  }
});
const data = await response.json();
```

### Python
```python
import requests

response = requests.get(
    'https://api.example.com/api/v1/endpoint',
    headers={'Authorization': 'Bearer token'}
)
data = response.json()
```

<a id="rate-limits"></a>

## Rate Limit တွေ
- Authenticated user တွေအတွက် တစ်နာရီကို request 1000
- Public endpoint တွေအတွက် တစ်နာရီကို request 100

<a id="related-endpoints"></a>

## ဆက်စပ် Endpoint တွေ
- [GET /api/v1/related](#)
- [POST /api/v1/related](#)

---

**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/plugins
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
