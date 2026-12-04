# ContractOwnerlessEntitlementBlocker

An entitlement that no contract line owns, such as a subscription's, holds the entitlement.


## Fields

| Field                               | Type                                | Required                            | Description                         |
| ----------------------------------- | ----------------------------------- | ----------------------------------- | ----------------------------------- |
| `kind`                              | *Literal["entitlement"]*            | :heavy_check_mark:                  | N/A                                 |
| `entitlement_id`                    | *str*                               | :heavy_check_mark:                  | The id of the blocking entitlement. |