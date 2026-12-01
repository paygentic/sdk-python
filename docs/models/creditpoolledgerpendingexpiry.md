# CreditPoolLedgerPendingExpiry

A grant void or expiry that an open or planned period can still draw down.


## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `kind`                                                                                     | [models.CreditPoolLedgerPendingExpiryKind](../models/creditpoolledgerpendingexpirykind.md) | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `at`                                                                                       | [date](https://docs.python.org/3/library/datetime.html#date-objects)                       | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `amount`                                                                                   | *float*                                                                                    | :heavy_check_mark:                                                                         | The estimated credits that lapse, positive or zero.                                        |
| `grant`                                                                                    | [models.CreditPoolLedgerGrant](../models/creditpoolledgergrant.md)                         | :heavy_check_mark:                                                                         | N/A                                                                                        |