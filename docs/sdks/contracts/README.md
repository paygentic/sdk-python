# Contracts

## Overview

A `Contract` is a set of priced lines with a fixed term, owned by one customer and billed in one currency. Every contract, and every change to it, is approved before it bills.

### Available Operations

* [create_contract](#create_contract) - Create
* [list_contracts](#list_contracts) - List
* [get_contract](#get_contract) - Get
* [update_contract](#update_contract) - Update
* [decide_contract](#decide_contract) - Approve or reject
* [get_contract_projected](#get_contract_projected) - Projected invoices

## create_contract

Creates a contract as a draft for a customer of your merchant. Nothing is billed until the contract is approved. Both `autoApprove` values are required, with no default. A customer, item, billable metric or plan version of another merchant answers 404, and nothing is written.

With an `externalReference`, a create finds the contract that record already has. When there is one, the response is that contract, with status 200, and nothing is created. A rejected contract does not count: the record's next create makes a new contract. Sends of one record are handled one at a time. When two sends arrive together and the second waits too long for the first, it answers 409 `TRANSIENT_CONTENTION`: that is not a completed send, so send it again. A new contract answers 201.

A `currency` the platform does not support answers 400 `CONTRACT_CURRENCY_NOT_SUPPORTED` naming it, and nothing is written. A supported `currency` your merchant has not enabled yet answers 201 with a draft, and `validation` holds a `CONTRACT_CURRENCY_NOT_ENABLED` entry on the field `currency`: the draft cannot be approved until you enable the currency.

With `autoApprove.contract: true`, the create needs the `contracts:approve` permission and answers 403 without it. A valid contract is then approved in the same request. When it is not valid, the contract stays a draft and `validation` lists the errors.

### Example Usage

<!-- UsageSnippet language="python" operationID="createContract" method="post" path="/v0/contracts" -->
```python
import os
from paygentic_sdk import Paygentic
from paygentic_sdk.utils import parse_datetime


with Paygentic(
    bearer_auth=os.getenv("PAYGENTIC_BEARER_AUTH", ""),
) as paygentic:

    res = paygentic.contracts.create_contract(customer_id="<id>", currency="Baht", name="<value>", contract_start=parse_datetime("2024-08-09T00:47:00.696Z"), contract_end=parse_datetime("2026-08-18T07:23:51.135Z"), auto_charge=False, bank_transfer_only=False, auto_approve={
        "contract": False,
        "invoices": True,
    }, lines=[])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                                                                                                                                                           | Type                                                                                                                                                                                                                                                                                                                | Required                                                                                                                                                                                                                                                                                                            | Description                                                                                                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `customer_id`                                                                                                                                                                                                                                                                                                       | *str*                                                                                                                                                                                                                                                                                                               | :heavy_check_mark:                                                                                                                                                                                                                                                                                                  | Unique identifier for a customer                                                                                                                                                                                                                                                                                    |
| `currency`                                                                                                                                                                                                                                                                                                          | *str*                                                                                                                                                                                                                                                                                                               | :heavy_check_mark:                                                                                                                                                                                                                                                                                                  | The contract's currency, as an ISO 4217 code. It cannot change after create.                                                                                                                                                                                                                                        |
| `name`                                                                                                                                                                                                                                                                                                              | *str*                                                                                                                                                                                                                                                                                                               | :heavy_check_mark:                                                                                                                                                                                                                                                                                                  | N/A                                                                                                                                                                                                                                                                                                                 |
| `contract_start`                                                                                                                                                                                                                                                                                                    | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                                                                                                                                                  | N/A                                                                                                                                                                                                                                                                                                                 |
| `contract_end`                                                                                                                                                                                                                                                                                                      | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                                                                                                                                                  | N/A                                                                                                                                                                                                                                                                                                                 |
| `auto_charge`                                                                                                                                                                                                                                                                                                       | *bool*                                                                                                                                                                                                                                                                                                              | :heavy_check_mark:                                                                                                                                                                                                                                                                                                  | Charge the invoices with the customer's stored payment method.                                                                                                                                                                                                                                                      |
| `bank_transfer_only`                                                                                                                                                                                                                                                                                                | *bool*                                                                                                                                                                                                                                                                                                              | :heavy_check_mark:                                                                                                                                                                                                                                                                                                  | Pay the invoices by bank transfer only.                                                                                                                                                                                                                                                                             |
| `auto_approve`                                                                                                                                                                                                                                                                                                      | [models.ContractAutoApprove](../../models/contractautoapprove.md)                                                                                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                                                                                                                                  | Two separate choices. `contract`: approve the contract, and each change to it, when it is written. It needs the `contracts:approve` permission. `invoices`: approve its invoices when they are collected.                                                                                                           |
| `lines`                                                                                                                                                                                                                                                                                                             | List[[models.ContractCreateLine](../../models/contractcreateline.md)]                                                                                                                                                                                                                                               | :heavy_check_mark:                                                                                                                                                                                                                                                                                                  | The contract's lines. Every entry is a new line.                                                                                                                                                                                                                                                                    |
| `renewal_of`                                                                                                                                                                                                                                                                                                        | *Optional[str]*                                                                                                                                                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                  | Unique identifier for a contract.                                                                                                                                                                                                                                                                                   |
| `billing_anchor`                                                                                                                                                                                                                                                                                                    | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                  | The date the contract's billing cycles are counted from. Null: the contract start.                                                                                                                                                                                                                                  |
| `billing_starts_at`                                                                                                                                                                                                                                                                                                 | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                  | The date billing starts. Null: the contract start. A rate in force then counts its yearly uplift from the contract year of this date, because a price imported mid-term already carries the earlier uplifts.                                                                                                        |
| `uplift_percent`                                                                                                                                                                                                                                                                                                    | *OptionalNullable[str]*                                                                                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                  | The yearly price uplift, in percent, from 0 to 10000. A contract with a higher uplift is kept as a draft with a `CONTRACT_UPLIFT_OUT_OF_RANGE` validation error and cannot be approved.                                                                                                                             |
| `auto_renewal`                                                                                                                                                                                                                                                                                                      | *Optional[str]*                                                                                                                                                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                  | The term of each renewal: `off`, or an ISO 8601 duration of one day or more, such as `P1Y`. The renewal job creates the next contract this long, starting at `contractEnd`, the merchant's `contractRenewalLeadTime` before it. Left out on create, the contract takes the merchant's `contractAutoRenewalDefault`. |
| `note`                                                                                                                                                                                                                                                                                                              | *OptionalNullable[str]*                                                                                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                  | N/A                                                                                                                                                                                                                                                                                                                 |
| `external_reference`                                                                                                                                                                                                                                                                                                | [Optional[models.ContractExternalReference]](../../models/contractexternalreference.md)                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                  | The record in another system, such as a CRM deal, that the contract comes from. A create that names a record that already has a contract returns that contract and creates nothing.                                                                                                                                 |
| `retries`                                                                                                                                                                                                                                                                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                  | Configuration to override the default retry behavior of the client.                                                                                                                                                                                                                                                 |

### Response

**[models.Contract](../../models/contract.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.Error                 | 400                          | application/json             |
| errors.ValidationError       | 400                          | application/json             |
| errors.Error                 | 401, 403, 404, 409           | application/json             |
| errors.Error                 | 500                          | application/json             |
| errors.PaygenticDefaultError | 4XX, 5XX                     | \*/\*                        |

## list_contracts

Lists the contracts of the merchants you can read, newest first. Pass `merchantId` to list one merchant's contracts: a `merchantId` you cannot read answers 403, not an empty page. Filter by `customerId`, by `status` and by `hasPendingChange`: `true` returns the drafts never approved and the approved contracts with a change that waits for a decision.

### Example Usage

<!-- UsageSnippet language="python" operationID="listContracts" method="get" path="/v0/contracts" -->
```python
import os
from paygentic_sdk import Paygentic


with Paygentic(
    bearer_auth=os.getenv("PAYGENTIC_BEARER_AUTH", ""),
) as paygentic:

    res = paygentic.contracts.list_contracts(request={})

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [models.ListContractsRequest](../../models/listcontractsrequest.md) | :heavy_check_mark:                                                  | The request object to use for the request.                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ListContractsResponse](../../models/listcontractsresponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.Error                 | 400                          | application/json             |
| errors.ValidationError       | 400                          | application/json             |
| errors.Error                 | 401, 403                     | application/json             |
| errors.Error                 | 500                          | application/json             |
| errors.PaygenticDefaultError | 4XX, 5XX                     | \*/\*                        |

## get_contract

Returns the contract in force with its lines: the last approved version, or the draft while nothing is approved yet. When a change waits for approval, `pendingChange` holds it in the same shape, with its own `updatedAt`. A contract of another merchant answers 404, as an unknown one does.

### Example Usage

<!-- UsageSnippet language="python" operationID="getContract" method="get" path="/v0/contracts/{id}" -->
```python
import os
from paygentic_sdk import Paygentic


with Paygentic(
    bearer_auth=os.getenv("PAYGENTIC_BEARER_AUTH", ""),
) as paygentic:

    res = paygentic.contracts.get_contract(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | The contract ID.                                                    |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.Contract](../../models/contract.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.Error                 | 400                          | application/json             |
| errors.ValidationError       | 400                          | application/json             |
| errors.Error                 | 401, 403, 404                | application/json             |
| errors.Error                 | 500                          | application/json             |
| errors.PaygenticDefaultError | 4XX, 5XX                     | \*/\*                        |

## update_contract

Edits the draft while the contract was never approved. Once it is approved, the first PATCH opens a pending change as a copy of the version in force with the fields sent applied, and later PATCHes edit that change. The version in force does not change until the pending change is approved.

Send `basedOnUpdatedAt` with the `updatedAt` you read, to edit a draft or a pending change. Without it, a contract that has one answers 409 `CONTRACT_PENDING_CHANGE_EXISTS`. A draft that changed since you read it answers 409 `CONTRACT_CHANGED`. A rejected contract answers 409 `CONTRACT_NOT_PENDING`. With `autoApprove.contract: true`, a change whose end runs past the start of the contract's renewal answers 409 `CONTRACT_RENEWED`, naming the renewal in `details.renewedBy`, and nothing is written.

When you send `lines`, they are the complete set. A line you leave out is removed. Without `lines`, the lines stay as they are. The customer and the currency cannot change: send the same value or leave them out, else the response is 400 `CONTRACT_FIELD_FIXED`.

When the draft or the pending change, with this PATCH applied, has `autoApprove.contract: true`, the PATCH needs the `contracts:approve` permission and answers 403 without it. This is so even when the body does not send `autoApprove`, for example a rename of a contract that already auto-approves. Such a PATCH approves a draft in the same request when its content is valid. When it is not valid, the draft stays waiting and `validation` lists the errors. A pending change to an approved contract is approved the same way, and its terms apply from each line's next billing moment. When an invoice of the contract is being calculated, the PATCH answers 409 `CONTRACT_INVOICE_CALCULATING` and writes nothing; retry it in a moment.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateContract" method="patch" path="/v0/contracts/{id}" -->
```python
import os
from paygentic_sdk import Paygentic


with Paygentic(
    bearer_auth=os.getenv("PAYGENTIC_BEARER_AUTH", ""),
) as paygentic:

    res = paygentic.contracts.update_contract(id="<id>", lines=[
        {
            "id": "<id>",
            "quantity": "3",
        },
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                                                    | Type                                                                                                                                                                                                         | Required                                                                                                                                                                                                     | Description                                                                                                                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`                                                                                                                                                                                                         | *str*                                                                                                                                                                                                        | :heavy_check_mark:                                                                                                                                                                                           | The contract ID.                                                                                                                                                                                             |
| `customer_id`                                                                                                                                                                                                | *Optional[str]*                                                                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                                                           | Unique identifier for a customer                                                                                                                                                                             |
| `currency`                                                                                                                                                                                                   | *Optional[str]*                                                                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                                                           | N/A                                                                                                                                                                                                          |
| `renewal_of`                                                                                                                                                                                                 | *OptionalNullable[str]*                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                           | Fixed at create: a value other than the contract's own is refused.                                                                                                                                           |
| `name`                                                                                                                                                                                                       | *Optional[str]*                                                                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                                                           | N/A                                                                                                                                                                                                          |
| `contract_start`                                                                                                                                                                                             | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                           | N/A                                                                                                                                                                                                          |
| `contract_end`                                                                                                                                                                                               | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                           | N/A                                                                                                                                                                                                          |
| `billing_anchor`                                                                                                                                                                                             | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                           | The date the contract's billing cycles are counted from. Null: the contract start.                                                                                                                           |
| `billing_starts_at`                                                                                                                                                                                          | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                           | The date billing starts. Null: the contract start. A rate in force then counts its yearly uplift from the contract year of this date, because a price imported mid-term already carries the earlier uplifts. |
| `uplift_percent`                                                                                                                                                                                             | *OptionalNullable[str]*                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                           | The yearly price uplift, in percent, from 0 to 10000. A contract with a higher uplift is kept as a draft with a `CONTRACT_UPLIFT_OUT_OF_RANGE` validation error and cannot be approved.                      |
| `auto_renewal`                                                                                                                                                                                               | *Optional[str]*                                                                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                                                           | The term of each renewal: `off`, or an ISO 8601 duration of one day or more, such as `P1Y`. Changed like any other field, through the pending change.                                                        |
| `note`                                                                                                                                                                                                       | *OptionalNullable[str]*                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                           | N/A                                                                                                                                                                                                          |
| `auto_charge`                                                                                                                                                                                                | *Optional[bool]*                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                           | Charge the invoices with the customer's stored payment method.                                                                                                                                               |
| `bank_transfer_only`                                                                                                                                                                                         | *Optional[bool]*                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                           | Pay the invoices by bank transfer only.                                                                                                                                                                      |
| `terminated_at`                                                                                                                                                                                              | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                           | End the contract early on this date.                                                                                                                                                                         |
| `termination_reason`                                                                                                                                                                                         | *OptionalNullable[str]*                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                           | N/A                                                                                                                                                                                                          |
| `auto_approve`                                                                                                                                                                                               | [Optional[models.AutoApprove]](../../models/autoapprove.md)                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                           | N/A                                                                                                                                                                                                          |
| `lines`                                                                                                                                                                                                      | List[[models.ContractUpdateLine](../../models/contractupdateline.md)]                                                                                                                                        | :heavy_minus_sign:                                                                                                                                                                                           | The complete set of lines. An entry with an `id` keeps that line and changes the fields sent. An entry without one is a new line. A line left out is removed.                                                |
| `based_on_updated_at`                                                                                                                                                                                        | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                           | The `updatedAt` of the draft or pending change you read. It is required to edit a draft or a pending change. A different value answers 409 `CONTRACT_CHANGED`.                                               |
| `retries`                                                                                                                                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                           | Configuration to override the default retry behavior of the client.                                                                                                                                          |

### Response

**[models.Contract](../../models/contract.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.Error                 | 400                          | application/json             |
| errors.ValidationError       | 400                          | application/json             |
| errors.Error                 | 401, 403, 404, 409           | application/json             |
| errors.Error                 | 500                          | application/json             |
| errors.PaygenticDefaultError | 4XX, 5XX                     | \*/\*                        |

## decide_contract

Approves or rejects the draft of a contract that was never approved, or the change that waits beside an approved contract. Needs the `contracts:approve` permission, whoever wrote the contract. Send the `updatedAt` of the version you read as `basedOnUpdatedAt`.

`approve` writes every line item of the whole term in one transaction, and the contract becomes the version in force with the approver and the time recorded. The approval time is read from the customer's test clock when it has one. Approving a change to a contract that is already approved writes every line again from its first window not yet billed: line items on a `CLOSING` or `CLOSED` invoice come off it, and line items on an invoice past `DRAFT` do not change. A `DRAFT` invoice that the change would bill differently is cancelled, and all its lines go back to be invoiced again with the changed ones on the next collection; a `DRAFT` the change bills the same is left as it is. It answers 409 `CONTRACT_INVOICE_CALCULATING` and changes nothing when a line item it would change is on an invoice being calculated; retry the approval a moment later. `reject` ends a draft as `rejected`, or discards a pending change and leaves the version in force as it was.

409 carries a `code`. `CONTRACT_NOT_PENDING`: nothing waits for a decision, because the contract was decided or rejected. `CONTRACT_CHANGED`: the version changed after you read it. `CONTRACT_INVALID`: the content has validation errors, listed in `details.errors`. `CONTRACT_RENEWED`: the contract has a renewal, named in `details.renewedBy`, and the change's end (`contractEnd`, or an earlier `terminatedAt`) runs past the renewal's start; reject the renewal, or terminate it at its start, first. Each 409 leaves the contract as it was.

### Example Usage

<!-- UsageSnippet language="python" operationID="decideContract" method="post" path="/v0/contracts/{id}/decision" -->
```python
import os
from paygentic_sdk import Paygentic
from paygentic_sdk.utils import parse_datetime


with Paygentic(
    bearer_auth=os.getenv("PAYGENTIC_BEARER_AUTH", ""),
) as paygentic:

    res = paygentic.contracts.decide_contract(id="<id>", decision="reject", based_on_updated_at=parse_datetime("2025-04-08T08:14:55.793Z"))

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                         | Type                                                                                                                                              | Required                                                                                                                                          | Description                                                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                                              | *str*                                                                                                                                             | :heavy_check_mark:                                                                                                                                | The contract ID.                                                                                                                                  |
| `decision`                                                                                                                                        | [models.ContractDecisionDecision](../../models/contractdecisiondecision.md)                                                                       | :heavy_check_mark:                                                                                                                                | `approve` generates the line items and makes the version the one in force. `reject` rejects a draft, or discards a pending change.                |
| `based_on_updated_at`                                                                                                                             | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                              | :heavy_check_mark:                                                                                                                                | The `updatedAt` of the draft or pending change as the person read it. When it changed since, the decision is refused with 409 `CONTRACT_CHANGED`. |
| `reason`                                                                                                                                          | *Optional[str]*                                                                                                                                   | :heavy_minus_sign:                                                                                                                                | Why the version is rejected. An approval refuses it.                                                                                              |
| `text`                                                                                                                                            | *Optional[str]*                                                                                                                                   | :heavy_minus_sign:                                                                                                                                | Notes on the rejection. An approval refuses it.                                                                                                   |
| `retries`                                                                                                                                         | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                  | :heavy_minus_sign:                                                                                                                                | Configuration to override the default retry behavior of the client.                                                                               |

### Response

**[models.Contract](../../models/contract.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.Error                 | 400                          | application/json             |
| errors.ValidationError       | 400                          | application/json             |
| errors.Error                 | 401, 403, 404, 409           | application/json             |
| errors.Error                 | 500                          | application/json             |
| errors.PaygenticDefaultError | 4XX, 5XX                     | \*/\*                        |

## get_contract_projected

Returns the invoices the contract would produce, grouped as the invoice collector groups them, and writes nothing. It reads the pending change when one waits for approval and the contract in force otherwise. From a line's next billing moment a pending change shows its new amounts; before it, the amounts of the contract in force. A window already on an invoice, whatever its status, is not listed: the contract's invoices show it. When approving the pending change would take a window off its invoice (a draft, or an invoice not yet a draft), its replacement is listed, and so is every other fee or usage window of the contract on a draft that approval cancels. An invoice is one customer, currency, `autoCharge`, `bankTransferOnly`, `autoApprove.invoices`, invoice date and charge date, so a renewal invoiced early is apart from usage charged on the same day. The dates read on the customer's clock: an invoice date that has passed is shown as now. A metered line shows its rate in `unitPrice` and has no `quantity` or `subtotal` until the usage is measured. `paymentTermDays` is the larger of the customer's term (else the merchant's) and the days from the invoice date to the charge date. A rejected contract has no invoices. A draft with content no invoice can be generated from answers 400 `CONTRACT_LINE_NOT_PROJECTABLE`.

### Example Usage

<!-- UsageSnippet language="python" operationID="getContractProjected" method="get" path="/v0/contracts/{id}/projected" -->
```python
import os
from paygentic_sdk import Paygentic


with Paygentic(
    bearer_auth=os.getenv("PAYGENTIC_BEARER_AUTH", ""),
) as paygentic:

    res = paygentic.contracts.get_contract_projected(id="<id>", limit=50, offset=0)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | The contract ID.                                                    |
| `limit`                                                             | *Optional[int]*                                                     | :heavy_minus_sign:                                                  | Number of invoices to return.                                       |
| `offset`                                                            | *Optional[int]*                                                     | :heavy_minus_sign:                                                  | Number of invoices to skip.                                         |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.GetContractProjectedResponse](../../models/getcontractprojectedresponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.Error                 | 400                          | application/json             |
| errors.ValidationError       | 400                          | application/json             |
| errors.Error                 | 401, 403, 404                | application/json             |
| errors.Error                 | 500                          | application/json             |
| errors.PaygenticDefaultError | 4XX, 5XX                     | \*/\*                        |