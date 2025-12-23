# NoibuOrderTransaction

Order transaction event (payment or transaction record associated with an order).

## Fields

### Common fields

| Field        | Type             | Description                             |
| ------------ | ---------------- | --------------------------------------- |
| `eventType`  | `string`         | NoibuOrderTransaction                   |
| `domain`     | `string`         | The domain where the event occurred.    |
| `sessionId`  | `string`         | Noibu Session ID.                       |
| `occurredAt` | `number (int64)` | Unix epoch milliseconds (browser time). |
| `receivedAt` | `number (int64)` | Unix epoch milliseconds (server time).  |

### Event-specific fields

| Field                 | Type               | Description                                               |
| --------------------- | ------------------ | --------------------------------------------------------- |
| `orderId`             | `string`           | Shopify Order identifier associated with the transaction. |
| `transactionValue`    | `number (float64)` | Transaction value.                                        |
| `transactionCurrency` | `string`           | Currency code for the transactione (e.g., USD).           |
| `transactionGateway`  | `string`           | Payment/transaction gateway identifier.                   |
| `transactionName`     | `string`           | Gateway-provided transaction name or label.               |
| `transactionType`     | `string`           | Transaction type (e.g., sale, authorization, refund).     |

### Transaction Types

| Value               | Description                                                                                 |
| ------------------- | ------------------------------------------------------------------------------------------- |
| `creditCard`        | A securely vaulted or manually entered credit card                                          |
| `redeemable`        | A redeemable payment method, such as a gift card or store credit.                           |
| `deferred`          | A deferred payment, such as invoicing the buyer and collecting payment later.               |
| `local`             | A local payment method specific to the current region or market.                            |
| `manualPayment`     | A manual payment method, such as an in-person retail transaction.                           |
| `paymentOnDelivery` | A payment that will be collected on delivery.                                               |
| `wallet`            | An integrated wallet, such as PayPal, Google Pay, Apple Pay, etc.                           |
| `offsite`           | A payment processed outside of Shopify's checkout, excluding integrated wallets.            |
| `customOnSite`      | A custom payment method that is processed through a checkout extension with a payments app. |
| `other`             | Another type of payment not defined here.                                                   |

## Example payload

```json
{
  "eventType": "NoibuOrderTransaction",
  "domain": "example.com",
  "sessionId": "session_123",
  "occurredAt": 1734864000000,
  "receivedAt": 1734864000123,
  "orderId": "1000123",
  "transactionValue": 120.55,
  "transactionCurrency": "CAD",
  "transactionGateway": "stripe",
  "transactionName": "Stripe Payment",
  "transactionType": "offsite"
}
```
