# Error Responses

## General Fields
All errors will contain the following JSON fields:

| Attributes | Type | Description |
| --- | --- | --- |
| type  | string | The type name of the error returned |
| title | string | A short human-readable description of the error |
| status | integer | The HTTP status code returned; should be 4xx or 5xx |

For specific error types, there may be additional fields; see below for further information.

## Error Types

### Validation Error

#### Common Fields
| Attribute | Value |
| --- | --- |
| type | `"ValidationError"` |
| title | `"One or more parameters are invalid"` |
| status | `422` |

#### Additional Fields
| Attribute | Type | Description |
| --- | --- | --- |
| invalidParams  | array | List of errors from validation |
| invalidParams[#].name | string | The name of the field whose value is invalid |
| invalidParams[#].reason | string | The reason why the value is invalid |

#### Example
```json
{
  "type": "ValidationError",
  "title": "The requested record could not be found",
  "status": 422,
  "invalidParams": [
    {
      "name": "email",
      "reason": "This value is required"
    },
    {
      "name": "password",
      "reason": "This value must be at least 8 characters"
    }
  ]
}
```

### Record Not Found Error
#### Common Fields
| Attribute | Value |
| --- | --- |
| type | `"RecordNotFoundError"` |
| title | `"The requested record could not be found"` |
| status | `404` |

#### Example
```json
{
  "type": "RecordNotFoundError",
  "title": "The requested record could not be found",
  "status": 404
}
```

### Access Forbidden
#### Common Fields
| Attribute | Value |
| --- | --- |
| type | `"AccessForbidden"` |
| title | `"Access Forbidden"` |
| status | `403` |

#### Example
```json
{
  "type": "AccessForbidden",
  "title": "Access Forbidden",
  "status": 403
}
```

### Access Unauthorized
#### Common Fields
| Attribute | Value |
| --- | --- |
| type | `"AccessUnauthorized"` |
| title | `"You are not authorized"` |
| status | `401` |

#### Example
```json
{
  "type": "AccessUnauthorized",
  "title": "You are not authorized",
  "status": 401
}
```

### Bad Request
#### Common Fields
| Attribute | Value |
| --- | --- |
| type | `"BadRequest"` |
| title | `"Invalid params"` |
| status | `400` |

#### Example
```json
{
  "type": "BadRequest",
  "title": "Invalid params",
  "status": 400
}
```

### Internal Server Error
#### Common Fields
| Attribute | Value |
| --- | --- |
| type | `"InternalServerError"` |
| title | `"Internal Server Error"` |
| status | `500` |

#### Example
```json
{
  "type": "InternalServerError",
  "title": "Internal Server Error",
  "status": 500
}
```
