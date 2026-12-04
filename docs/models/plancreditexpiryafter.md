# PlanCreditExpiryAfter

Each refill's credits expire a fixed time after the refill takes effect.


## Fields

| Field                                                                                                 | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `type`                                                                                                | *Literal["after"]*                                                                                    | :heavy_check_mark:                                                                                    | N/A                                                                                                   |
| `duration`                                                                                            | *str*                                                                                                 | :heavy_check_mark:                                                                                    | ISO 8601 duration (e.g. 'P1Y') after the refill takes effect. At least one day and at most 100 years. |