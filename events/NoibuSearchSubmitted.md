# NoibuSearchSubmitted

Generated whenever the user performs a product search

## Fields

### Common fields

| Field        | Type             | Description                             |
| ------------ | ---------------- | --------------------------------------- |
| `eventType`  | `string`         | NoibuAlertEvent                         |
| `domain`     | `string`         | The domain where the event occurred.    |
| `sessionId`  | `string`         | Noibu Session ID.                       |
| `occurredAt` | `number (int64)` | Unix epoch milliseconds (browser time). |
| `receivedAt` | `number (int64)` | Unix epoch milliseconds (server time).  |

### Event-specific fields

| Field             | Type               | Description                        |
| ----------------- | ------------------ | ---------------------------------- |
| `productVariants` | `ProductVariant[]` | The products found for the search. |
| `query`           | `string`           | The search query that was executed |

## Example payload

```json
{
  "eventType": "NoibuAddToCart",
  "domain": "example.com",
  "sessionId": "session_123",
  "occurredAt": 1734864000000,
  "receivedAt": 1734864000123,
  "productVariants": [
    {
      "id": 744343,
      "imageURL": "https://example.com/1.gif",
      "price": {
        "value": 20,
        "currency": "CAD"
      },
      "product": {
        "id": 123432,
        "title": "Product 1",
        "type": "MY_PRODUCT_TYPE",
        "url": "/my_product",
        "vendor": "My Vendor"
      },
      "sku": "SKU12345",
      "title": "Purple Product 1"
    }
  ],
  "query": "purple"
}
```
