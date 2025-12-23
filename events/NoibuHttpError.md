# NoibuHTTPError

Generated when HTTP requests return an error status code (>=400)

## Fields

### Common fields

| Field        | Type             | Description                             |
| ------------ | ---------------- | --------------------------------------- |
| `eventType`  | `string`         | NoibuHTTPError                          |
| `domain`     | `string`         | The domain where the event occurred.    |
| `sessionId`  | `string`         | Noibu Session ID.                       |
| `occurredAt` | `number (int64)` | Unix epoch milliseconds (browser time). |
| `receivedAt` | `number (int64)` | Unix epoch milliseconds (server time).  |

### Event-specific fields

| Field          | Type             | Description                             |
| -------------- | ---------------- | --------------------------------------- |
| `statusCode`   | `number (int64)` | The status code returned by the request |
| `errorDetails` | `string`         | The details for the http error          |
| `errorURL`     | `string`         | The url being requested                 |

## Example payload

```json
{
  "eventType": "NoibuJSError",
  "domain": "example.com",
  "sessionId": "session_123",
  "occurredAt": 1734864000000,
  "receivedAt": 1734864000123,
  "statusCode": 400,
  "errorDetails": "Bad Request - The request had bad syntax or was inherently impossible to be satisfied.",
  "errorURL": "https://api.example.com/v1/example"
}
```
