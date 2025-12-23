# NoibuAlert

Generated whenever an alert is displayed to the user, including inline validation errors and global warning banners.

## Fields

### Common fields

| Field        | Type             | Description                             |
| ------------ | ---------------- | --------------------------------------- |
| `eventType`  | `string`         | NoibuAlert                              |
| `domain`     | `string`         | The domain where the event occurred.    |
| `sessionId`  | `string`         | Noibu Session ID.                       |
| `occurredAt` | `number (int64)` | Unix epoch milliseconds (browser time). |
| `receivedAt` | `number (int64)` | Unix epoch milliseconds (server time).  |

### Event-specific fields

| Field          | Type     | Description                                        |
| -------------- | -------- | -------------------------------------------------- |
| `alertType`    | `string` | Alert category/type identifier.                    |
| `alertMessage` | `string` | Human-readable alert message.                      |
| `alertTarget`  | `string` | Target element or subsystem the alert pertains to. |

### alertType values

| Value               | Description                                               |
| ------------------- | --------------------------------------------------------- |
| `CHECKOUT_ERROR`    | Error encountered during the checkout process.            |
| `CONTACT_ERROR`     | Error related to contact or customer information input.   |
| `DELIVERY_ERROR`    | Error related to delivery or shipping selection.          |
| `DISCOUNT_ERROR`    | Error applying or validating discounts or promotions.     |
| `INPUT_INVALID`     | One or more input fields contain invalid values.          |
| `INPUT_REQUIRED`    | One or more required input fields are missing.            |
| `INVENTORY_ERROR`   | Error related to product availability or inventory state. |
| `MERCHANDISE_ERROR` | Error related to product or variant data.                 |
| `PAYMENT_ERROR`     | Error encountered during payment processing.              |

## Example payload

```json
{
  "eventType": "NoibuAlert",
  "domain": "example.com",
  "sessionId": "session_123",
  "occurredAt": 1734864000000,
  "receivedAt": 1734864000123,
  "alertType": "CHECKOUT_ERROR",
  "alertMessage": "Inventory low",
  "alertTarget": "cart"
}
```
