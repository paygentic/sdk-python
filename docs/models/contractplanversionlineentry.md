# ContractPlanVersionLineEntry

One new line for each price of the plan version. A line copies the price's model, rate, cadence, payment term, display fields and entitlement template, and does not follow later changes to the plan.


## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `plan_version_id`                                          | *str*                                                      | :heavy_check_mark:                                         | The plan version to copy. It must belong to your merchant. |