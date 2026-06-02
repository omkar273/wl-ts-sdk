# WebhookEvents

## Overview

### Available Operations

* [postWebhookEventsCreditNoteCreated](#postwebhookeventscreditnotecreated) - credit_note.created
* [postWebhookEventsCreditNoteUpdated](#postwebhookeventscreditnoteupdated) - credit_note.updated
* [postWebhookEventsCustomerCreated](#postwebhookeventscustomercreated) - customer.created
* [postWebhookEventsCustomerDeleted](#postwebhookeventscustomerdeleted) - customer.deleted
* [postWebhookEventsCustomerUpdated](#postwebhookeventscustomerupdated) - customer.updated
* [postWebhookEventsEntitlementCreated](#postwebhookeventsentitlementcreated) - entitlement.created
* [postWebhookEventsEntitlementDeleted](#postwebhookeventsentitlementdeleted) - entitlement.deleted
* [postWebhookEventsEntitlementUpdated](#postwebhookeventsentitlementupdated) - entitlement.updated
* [postWebhookEventsFeatureCreated](#postwebhookeventsfeaturecreated) - feature.created
* [postWebhookEventsFeatureDeleted](#postwebhookeventsfeaturedeleted) - feature.deleted
* [postWebhookEventsFeatureUpdated](#postwebhookeventsfeatureupdated) - feature.updated
* [postWebhookEventsFeatureWalletBalanceAlert](#postwebhookeventsfeaturewalletbalancealert) - feature.wallet_balance.alert
* [postWebhookEventsInvoiceCommunicationTriggered](#postwebhookeventsinvoicecommunicationtriggered) - invoice.communication.triggered
* [postWebhookEventsInvoicePaymentOverdue](#postwebhookeventsinvoicepaymentoverdue) - invoice.payment.overdue
* [postWebhookEventsInvoiceUpdate](#postwebhookeventsinvoiceupdate) - invoice.update
* [postWebhookEventsInvoiceUpdateFinalized](#postwebhookeventsinvoiceupdatefinalized) - invoice.update.finalized
* [postWebhookEventsInvoiceUpdatePayment](#postwebhookeventsinvoiceupdatepayment) - invoice.update.payment
* [postWebhookEventsInvoiceUpdateVoided](#postwebhookeventsinvoiceupdatevoided) - invoice.update.voided
* [postWebhookEventsPaymentCreated](#postwebhookeventspaymentcreated) - payment.created
* [postWebhookEventsPaymentFailed](#postwebhookeventspaymentfailed) - payment.failed
* [postWebhookEventsPaymentPending](#postwebhookeventspaymentpending) - payment.pending
* [postWebhookEventsPaymentSuccess](#postwebhookeventspaymentsuccess) - payment.success
* [postWebhookEventsPaymentUpdated](#postwebhookeventspaymentupdated) - payment.updated
* [postWebhookEventsSubscriptionActivated](#postwebhookeventssubscriptionactivated) - subscription.activated
* [postWebhookEventsSubscriptionCancelled](#postwebhookeventssubscriptioncancelled) - subscription.cancelled
* [postWebhookEventsSubscriptionCreated](#postwebhookeventssubscriptioncreated) - subscription.created
* [postWebhookEventsSubscriptionDraftCreated](#postwebhookeventssubscriptiondraftcreated) - subscription.draft.created
* [postWebhookEventsSubscriptionPaused](#postwebhookeventssubscriptionpaused) - subscription.paused
* [postWebhookEventsSubscriptionPhaseCreated](#postwebhookeventssubscriptionphasecreated) - subscription.phase.created
* [postWebhookEventsSubscriptionPhaseDeleted](#postwebhookeventssubscriptionphasedeleted) - subscription.phase.deleted
* [postWebhookEventsSubscriptionPhaseUpdated](#postwebhookeventssubscriptionphaseupdated) - subscription.phase.updated
* [postWebhookEventsSubscriptionRenewalDue](#postwebhookeventssubscriptionrenewaldue) - subscription.renewal.due
* [postWebhookEventsSubscriptionResumed](#postwebhookeventssubscriptionresumed) - subscription.resumed
* [postWebhookEventsSubscriptionUpdated](#postwebhookeventssubscriptionupdated) - subscription.updated
* [postWebhookEventsWalletCreated](#postwebhookeventswalletcreated) - wallet.created
* [postWebhookEventsWalletCreditBalanceDropped](#postwebhookeventswalletcreditbalancedropped) - wallet.credit_balance.dropped
* [postWebhookEventsWalletCreditBalanceRecovered](#postwebhookeventswalletcreditbalancerecovered) - wallet.credit_balance.recovered
* [postWebhookEventsWalletOngoingBalanceDropped](#postwebhookeventswalletongoingbalancedropped) - wallet.ongoing_balance.dropped
* [postWebhookEventsWalletOngoingBalanceRecovered](#postwebhookeventswalletongoingbalancerecovered) - wallet.ongoing_balance.recovered
* [postWebhookEventsWalletTerminated](#postwebhookeventswalletterminated) - wallet.terminated
* [postWebhookEventsWalletTransactionCreated](#postwebhookeventswallettransactioncreated) - wallet.transaction.created
* [postWebhookEventsWalletUpdated](#postwebhookeventswalletupdated) - wallet.updated

## postWebhookEventsCreditNoteCreated

Fired when a new credit note is created. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/credit_note.created" method="post" path="/webhook-events/credit_note.created" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsCreditNoteCreated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsCreditNoteCreated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-credit-note-created.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsCreditNoteCreated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsCreditNoteCreated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoCreditNoteWebhookPayload](../../sdk/models/webhook-dto-credit-note-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsCreditNoteUpdated

Fired when a credit note is updated. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/credit_note.updated" method="post" path="/webhook-events/credit_note.updated" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsCreditNoteUpdated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsCreditNoteUpdated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-credit-note-updated.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsCreditNoteUpdated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsCreditNoteUpdated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoCreditNoteWebhookPayload](../../sdk/models/webhook-dto-credit-note-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsCustomerCreated

Fired when a new customer is created. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/customer.created" method="post" path="/webhook-events/customer.created" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsCustomerCreated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsCustomerCreated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-customer-created.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsCustomerCreated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsCustomerCreated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoCustomerWebhookPayload](../../sdk/models/webhook-dto-customer-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsCustomerDeleted

Fired when a customer is deleted. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/customer.deleted" method="post" path="/webhook-events/customer.deleted" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsCustomerDeleted();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsCustomerDeleted } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-customer-deleted.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsCustomerDeleted(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsCustomerDeleted failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoCustomerWebhookPayload](../../sdk/models/webhook-dto-customer-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsCustomerUpdated

Fired when a customer is updated. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/customer.updated" method="post" path="/webhook-events/customer.updated" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsCustomerUpdated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsCustomerUpdated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-customer-updated.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsCustomerUpdated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsCustomerUpdated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoCustomerWebhookPayload](../../sdk/models/webhook-dto-customer-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsEntitlementCreated

Fired when a new entitlement is created. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/entitlement.created" method="post" path="/webhook-events/entitlement.created" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsEntitlementCreated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsEntitlementCreated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-entitlement-created.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsEntitlementCreated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsEntitlementCreated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoEntitlementWebhookPayload](../../sdk/models/webhook-dto-entitlement-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsEntitlementDeleted

Fired when an entitlement is deleted. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/entitlement.deleted" method="post" path="/webhook-events/entitlement.deleted" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsEntitlementDeleted();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsEntitlementDeleted } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-entitlement-deleted.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsEntitlementDeleted(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsEntitlementDeleted failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoEntitlementWebhookPayload](../../sdk/models/webhook-dto-entitlement-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsEntitlementUpdated

Fired when an entitlement is updated. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/entitlement.updated" method="post" path="/webhook-events/entitlement.updated" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsEntitlementUpdated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsEntitlementUpdated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-entitlement-updated.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsEntitlementUpdated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsEntitlementUpdated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoEntitlementWebhookPayload](../../sdk/models/webhook-dto-entitlement-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsFeatureCreated

Fired when a new feature is created. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/feature.created" method="post" path="/webhook-events/feature.created" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsFeatureCreated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsFeatureCreated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-feature-created.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsFeatureCreated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsFeatureCreated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoFeatureWebhookPayload](../../sdk/models/webhook-dto-feature-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsFeatureDeleted

Fired when a feature is deleted. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/feature.deleted" method="post" path="/webhook-events/feature.deleted" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsFeatureDeleted();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsFeatureDeleted } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-feature-deleted.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsFeatureDeleted(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsFeatureDeleted failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoFeatureWebhookPayload](../../sdk/models/webhook-dto-feature-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsFeatureUpdated

Fired when a feature is updated. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/feature.updated" method="post" path="/webhook-events/feature.updated" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsFeatureUpdated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsFeatureUpdated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-feature-updated.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsFeatureUpdated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsFeatureUpdated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoFeatureWebhookPayload](../../sdk/models/webhook-dto-feature-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsFeatureWalletBalanceAlert

Fired when a feature's associated wallet balance crosses an alert threshold. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/feature.wallet_balance.alert" method="post" path="/webhook-events/feature.wallet_balance.alert" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsFeatureWalletBalanceAlert();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsFeatureWalletBalanceAlert } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-feature-wallet-balance-alert.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsFeatureWalletBalanceAlert(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsFeatureWalletBalanceAlert failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoAlertWebhookPayload](../../sdk/models/webhook-dto-alert-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsInvoiceCommunicationTriggered

Fired when an invoice communication (e.g. email notification) is triggered. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/invoice.communication.triggered" method="post" path="/webhook-events/invoice.communication.triggered" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsInvoiceCommunicationTriggered();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsInvoiceCommunicationTriggered } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-invoice-communication-triggered.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsInvoiceCommunicationTriggered(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsInvoiceCommunicationTriggered failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoCommunicationWebhookPayload](../../sdk/models/webhook-dto-communication-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsInvoicePaymentOverdue

Fired when an invoice payment is overdue past the due date. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/invoice.payment.overdue" method="post" path="/webhook-events/invoice.payment.overdue" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsInvoicePaymentOverdue();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsInvoicePaymentOverdue } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-invoice-payment-overdue.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsInvoicePaymentOverdue(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsInvoicePaymentOverdue failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoInvoiceWebhookPayload](../../sdk/models/webhook-dto-invoice-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsInvoiceUpdate

Fired when an invoice is updated. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/invoice.update" method="post" path="/webhook-events/invoice.update" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsInvoiceUpdate();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsInvoiceUpdate } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-invoice-update.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsInvoiceUpdate(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsInvoiceUpdate failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoInvoiceWebhookPayload](../../sdk/models/webhook-dto-invoice-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsInvoiceUpdateFinalized

Fired when an invoice is finalized and locked for payment. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/invoice.update.finalized" method="post" path="/webhook-events/invoice.update.finalized" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsInvoiceUpdateFinalized();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsInvoiceUpdateFinalized } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-invoice-update-finalized.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsInvoiceUpdateFinalized(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsInvoiceUpdateFinalized failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoInvoiceWebhookPayload](../../sdk/models/webhook-dto-invoice-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsInvoiceUpdatePayment

Fired when an invoice payment status changes. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/invoice.update.payment" method="post" path="/webhook-events/invoice.update.payment" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsInvoiceUpdatePayment();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsInvoiceUpdatePayment } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-invoice-update-payment.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsInvoiceUpdatePayment(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsInvoiceUpdatePayment failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoInvoiceWebhookPayload](../../sdk/models/webhook-dto-invoice-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsInvoiceUpdateVoided

Fired when an invoice is voided (e.g. order cancelled or duplicate). Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/invoice.update.voided" method="post" path="/webhook-events/invoice.update.voided" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsInvoiceUpdateVoided();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsInvoiceUpdateVoided } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-invoice-update-voided.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsInvoiceUpdateVoided(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsInvoiceUpdateVoided failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoInvoiceWebhookPayload](../../sdk/models/webhook-dto-invoice-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsPaymentCreated

Fired when a new payment is created. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/payment.created" method="post" path="/webhook-events/payment.created" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsPaymentCreated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsPaymentCreated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-payment-created.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsPaymentCreated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsPaymentCreated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoPaymentWebhookPayload](../../sdk/models/webhook-dto-payment-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsPaymentFailed

Fired when a payment fails. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/payment.failed" method="post" path="/webhook-events/payment.failed" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsPaymentFailed();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsPaymentFailed } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-payment-failed.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsPaymentFailed(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsPaymentFailed failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoPaymentWebhookPayload](../../sdk/models/webhook-dto-payment-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsPaymentPending

Fired when a payment is pending processing. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/payment.pending" method="post" path="/webhook-events/payment.pending" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsPaymentPending();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsPaymentPending } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-payment-pending.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsPaymentPending(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsPaymentPending failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoPaymentWebhookPayload](../../sdk/models/webhook-dto-payment-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsPaymentSuccess

Fired when a payment succeeds. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/payment.success" method="post" path="/webhook-events/payment.success" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsPaymentSuccess();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsPaymentSuccess } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-payment-success.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsPaymentSuccess(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsPaymentSuccess failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoPaymentWebhookPayload](../../sdk/models/webhook-dto-payment-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsPaymentUpdated

Fired when a payment is updated. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/payment.updated" method="post" path="/webhook-events/payment.updated" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsPaymentUpdated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsPaymentUpdated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-payment-updated.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsPaymentUpdated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsPaymentUpdated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoPaymentWebhookPayload](../../sdk/models/webhook-dto-payment-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsSubscriptionActivated

Fired when a draft subscription is activated. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/subscription.activated" method="post" path="/webhook-events/subscription.activated" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsSubscriptionActivated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsSubscriptionActivated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-subscription-activated.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsSubscriptionActivated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsSubscriptionActivated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoSubscriptionWebhookPayload](../../sdk/models/webhook-dto-subscription-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsSubscriptionCancelled

Fired when a subscription is cancelled (immediately or end-of-period). Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/subscription.cancelled" method="post" path="/webhook-events/subscription.cancelled" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsSubscriptionCancelled();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsSubscriptionCancelled } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-subscription-cancelled.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsSubscriptionCancelled(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsSubscriptionCancelled failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoSubscriptionWebhookPayload](../../sdk/models/webhook-dto-subscription-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsSubscriptionCreated

Fired when a new subscription is created. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/subscription.created" method="post" path="/webhook-events/subscription.created" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsSubscriptionCreated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsSubscriptionCreated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-subscription-created.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsSubscriptionCreated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsSubscriptionCreated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoSubscriptionWebhookPayload](../../sdk/models/webhook-dto-subscription-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsSubscriptionDraftCreated

Fired when a new draft subscription is created (not yet activated). Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/subscription.draft.created" method="post" path="/webhook-events/subscription.draft.created" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsSubscriptionDraftCreated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsSubscriptionDraftCreated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-subscription-draft-created.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsSubscriptionDraftCreated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsSubscriptionDraftCreated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoSubscriptionWebhookPayload](../../sdk/models/webhook-dto-subscription-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsSubscriptionPaused

Fired when a subscription is paused. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/subscription.paused" method="post" path="/webhook-events/subscription.paused" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsSubscriptionPaused();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsSubscriptionPaused } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-subscription-paused.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsSubscriptionPaused(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsSubscriptionPaused failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoSubscriptionWebhookPayload](../../sdk/models/webhook-dto-subscription-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsSubscriptionPhaseCreated

Fired when a new subscription phase is created. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/subscription.phase.created" method="post" path="/webhook-events/subscription.phase.created" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsSubscriptionPhaseCreated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsSubscriptionPhaseCreated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-subscription-phase-created.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsSubscriptionPhaseCreated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsSubscriptionPhaseCreated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoSubscriptionPhaseWebhookPayload](../../sdk/models/webhook-dto-subscription-phase-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsSubscriptionPhaseDeleted

Fired when a subscription phase is deleted. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/subscription.phase.deleted" method="post" path="/webhook-events/subscription.phase.deleted" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsSubscriptionPhaseDeleted();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsSubscriptionPhaseDeleted } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-subscription-phase-deleted.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsSubscriptionPhaseDeleted(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsSubscriptionPhaseDeleted failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoSubscriptionPhaseWebhookPayload](../../sdk/models/webhook-dto-subscription-phase-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsSubscriptionPhaseUpdated

Fired when a subscription phase is updated. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/subscription.phase.updated" method="post" path="/webhook-events/subscription.phase.updated" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsSubscriptionPhaseUpdated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsSubscriptionPhaseUpdated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-subscription-phase-updated.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsSubscriptionPhaseUpdated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsSubscriptionPhaseUpdated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoSubscriptionPhaseWebhookPayload](../../sdk/models/webhook-dto-subscription-phase-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsSubscriptionRenewalDue

Fired when a subscription renewal is upcoming (cron-driven). Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/subscription.renewal.due" method="post" path="/webhook-events/subscription.renewal.due" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsSubscriptionRenewalDue();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsSubscriptionRenewalDue } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-subscription-renewal-due.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsSubscriptionRenewalDue(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsSubscriptionRenewalDue failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoSubscriptionWebhookPayload](../../sdk/models/webhook-dto-subscription-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsSubscriptionResumed

Fired when a paused subscription is resumed. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/subscription.resumed" method="post" path="/webhook-events/subscription.resumed" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsSubscriptionResumed();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsSubscriptionResumed } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-subscription-resumed.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsSubscriptionResumed(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsSubscriptionResumed failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoSubscriptionWebhookPayload](../../sdk/models/webhook-dto-subscription-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsSubscriptionUpdated

Fired when a subscription is updated (e.g. quantity, billing anchor, or metadata changes). Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/subscription.updated" method="post" path="/webhook-events/subscription.updated" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsSubscriptionUpdated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsSubscriptionUpdated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-subscription-updated.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsSubscriptionUpdated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsSubscriptionUpdated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoSubscriptionWebhookPayload](../../sdk/models/webhook-dto-subscription-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsWalletCreated

Fired when a new wallet is created. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/wallet.created" method="post" path="/webhook-events/wallet.created" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsWalletCreated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsWalletCreated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-wallet-created.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsWalletCreated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsWalletCreated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoWalletWebhookPayload](../../sdk/models/webhook-dto-wallet-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsWalletCreditBalanceDropped

Fired when a wallet's credit balance drops below an alert threshold. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/wallet.credit_balance.dropped" method="post" path="/webhook-events/wallet.credit_balance.dropped" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsWalletCreditBalanceDropped();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsWalletCreditBalanceDropped } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-wallet-credit-balance-dropped.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsWalletCreditBalanceDropped(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsWalletCreditBalanceDropped failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoWalletWebhookPayload](../../sdk/models/webhook-dto-wallet-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsWalletCreditBalanceRecovered

Fired when a wallet's credit balance recovers above an alert threshold. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/wallet.credit_balance.recovered" method="post" path="/webhook-events/wallet.credit_balance.recovered" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsWalletCreditBalanceRecovered();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsWalletCreditBalanceRecovered } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-wallet-credit-balance-recovered.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsWalletCreditBalanceRecovered(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsWalletCreditBalanceRecovered failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoWalletWebhookPayload](../../sdk/models/webhook-dto-wallet-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsWalletOngoingBalanceDropped

Fired when a wallet's ongoing balance drops below an alert threshold. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/wallet.ongoing_balance.dropped" method="post" path="/webhook-events/wallet.ongoing_balance.dropped" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsWalletOngoingBalanceDropped();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsWalletOngoingBalanceDropped } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-wallet-ongoing-balance-dropped.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsWalletOngoingBalanceDropped(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsWalletOngoingBalanceDropped failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoWalletWebhookPayload](../../sdk/models/webhook-dto-wallet-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsWalletOngoingBalanceRecovered

Fired when a wallet's ongoing balance recovers above an alert threshold. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/wallet.ongoing_balance.recovered" method="post" path="/webhook-events/wallet.ongoing_balance.recovered" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsWalletOngoingBalanceRecovered();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsWalletOngoingBalanceRecovered } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-wallet-ongoing-balance-recovered.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsWalletOngoingBalanceRecovered(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsWalletOngoingBalanceRecovered failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoWalletWebhookPayload](../../sdk/models/webhook-dto-wallet-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsWalletTerminated

Fired when a wallet is terminated. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/wallet.terminated" method="post" path="/webhook-events/wallet.terminated" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsWalletTerminated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsWalletTerminated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-wallet-terminated.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsWalletTerminated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsWalletTerminated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoWalletWebhookPayload](../../sdk/models/webhook-dto-wallet-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsWalletTransactionCreated

Fired when a new wallet transaction is created (top-up, deduction, etc.). Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/wallet.transaction.created" method="post" path="/webhook-events/wallet.transaction.created" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsWalletTransactionCreated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsWalletTransactionCreated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-wallet-transaction-created.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsWalletTransactionCreated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsWalletTransactionCreated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoTransactionWebhookPayload](../../sdk/models/webhook-dto-transaction-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |

## postWebhookEventsWalletUpdated

Fired when a wallet is updated. Doc-only for parsing.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/webhook-events/wallet.updated" method="post" path="/webhook-events/wallet.updated" -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.webhookEvents.postWebhookEventsWalletUpdated();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { OmkarCore } from "@omkar273/sdk/core.js";
import { webhookEventsPostWebhookEventsWalletUpdated } from "@omkar273/sdk/funcs/webhook-events-post-webhook-events-wallet-updated.js";

// Use `OmkarCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const omkar = new OmkarCore({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const res = await webhookEventsPostWebhookEventsWalletUpdated(omkar);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("webhookEventsPostWebhookEventsWalletUpdated failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.WebhookDtoWalletWebhookPayload](../../sdk/models/webhook-dto-wallet-webhook-payload.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| models.SDKError | 4XX, 5XX        | \*/\*           |