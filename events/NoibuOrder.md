# NoibuOrder

Generated when checkout is successfully completed and an order is created.

## Fields

### Common fields

| Field        | Type             | Description                             |
| ------------ | ---------------- | --------------------------------------- |
| `eventType`  | `string`         | NoibuOrder                              |
| `domain`     | `string`         | The domain where the event occurred.    |
| `sessionId`  | `string`         | Noibu Session ID.                       |
| `occurredAt` | `number (int64)` | Unix epoch milliseconds (browser time). |
| `receivedAt` | `number (int64)` | Unix epoch milliseconds (server time).  |

### Event-specific fields

| Field                | Type                    | Description                                                       |
| -------------------- | ----------------------- | ----------------------------------------------------------------- |
| `orderId`            | `string`                | The Shopify Order identifier.                                     |
| `customerId`         | `string`                | The Shopify ID for the customer.                                  |
| `checkoutValue`      | `number (float64)`      | Checkout subtotal or estimated value at start.                    |
| `checkoutCurrency`   | `string`                | Currency code for the checkout value (e.g., USD).                 |
| `checkoutItemCount`  | `number (int)`          | Number of items in the checkout.                                  |
| `checkoutItems`      | `LineItem[]`            | Items in the cart                                                 |
| `checkoutToken`      | `string`                | Unique Shopify identifier for a particular checkout checkout      |
| `checkoutAttributes` | `Attribute[]`           | A list of attributes accumulated throughout the checkout process. |
| `checkoutDiscounts`  | `DiscountApplication[]` | A list of discounts applied                                       |

## Example payload

```json
{
  "eventType": "NoibuCheckoutStarted",
  "domain": "example.com",
  "sessionId": "session_123",
  "occurredAt": 1734864000000,
  "receivedAt": 1734864000123,
  "orderId": "1000123",
  "customerId": "12345678",
  "checkoutValue": 89.99,
  "checkoutCurrency": "USD",
  "checkoutItemCount": 2,
  "checkoutItems": [
    {
      "id": "12345",
      "price": 20,
      "quantity": 1,
      "title": "Product 1"
    },
    {
      "id": "12346",
      "price": 7,
      "quantity": 1,
      "title": "Product 2"
    }
  ],
  "checkoutToken": "123456ABCDEF",
  "checkoutAttributes": [
    {
      "key1": "value1"
    },
    {
      "key2": "value1"
    }
  ],
  "checkoutDiscounts": [
    {
      "allocationMethod": "ACROSS",
      "targetSelection": "ALL",
      "targetType": "LINE_ITEM",
      "title": "DISCOUNT20",
      "type": "DISCOUNT_CODE",
      "amount": {
        "value": 20,
        "currentCode": "CAD"
      }
    },
    {
      "allocationMethod": "EACH",
      "targetSelection": "ENTITLED",
      "targetType": "SHIPPING_LINE",
      "title": "20PERCENT",
      "type": "SCRIPT",
      "amount": {
        "percentage": 20
      }
    }
  ]
}
```
