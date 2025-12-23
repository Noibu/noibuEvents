# NoibuAddToCart

Generated whenever an item is added to the cart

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

| Field           | Type               | Description                       |
| --------------- | ------------------ | --------------------------------- |
| `cartCost`      | `number (float64)` | Total cost of the cart            |
| `cartId`        | `string`           | Unique identifier for the cart    |
| `lineItems`     | `CartLine[]`       | List of items in the cart         |
| `totalQunatity` | `number (int64)`   | Total number of items in the cart |

## Example payload

```json
{
  "eventType": "NoibuAddToCart",
  "domain": "example.com",
  "sessionId": "session_123",
  "occurredAt": 1734864000000,
  "receivedAt": 1734864000123,
  "cartCost": 100.5,
  "cartId": 1236326623,
  "lineItems": [
    {
      "cost": {
        "value": 20.1,
        "currency": "CAD"
      },
      "merchandise": {
        "id": 744343,
        "imageURL": "https://example.com/1.gif",
        "price": {
          "value": 20.1,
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
      },
      "quantity": 1
    },
    {
      "cost": {
        "value": 80.4,
        "currency": "CAD"
      },
      "merchandise": {
        "id": 744343,
        "imageURL": "https://example.com/1.gif",
        "price": {
          "value": 20.1,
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
      },
      "quantity": 4
    }
  ],
  "totalQuantity": 5
}
```
