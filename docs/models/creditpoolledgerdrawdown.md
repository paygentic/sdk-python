# CreditPoolLedgerDrawdown

One price's estimated draw: the usage and the credits it costs.


## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `price`                                                                            | [models.CreditPoolLedgerDrawdownPrice](../models/creditpoolledgerdrawdownprice.md) | :heavy_check_mark:                                                                 | N/A                                                                                |
| `features`                                                                         | List[[models.CreditPoolLedgerFeature](../models/creditpoolledgerfeature.md)]       | :heavy_check_mark:                                                                 | Every metered feature of the price, sorted by `key`.                               |
| `quantity`                                                                         | *float*                                                                            | :heavy_check_mark:                                                                 | The metric value of the price's usage in the unsettled periods.                    |
| `amount`                                                                           | *float*                                                                            | :heavy_check_mark:                                                                 | Credits the usage costs, period to date. Positive when credits are drawn.          |