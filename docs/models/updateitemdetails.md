# UpdateItemDetails


## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `code`                                                             | *Optional[str]*                                                    | :heavy_minus_sign:                                                 | ITEM_IN_LIVE_CONTRACT when a live contract's line uses the item.   |
| `item_id`                                                          | *Optional[str]*                                                    | :heavy_minus_sign:                                                 | N/A                                                                |
| `count`                                                            | *Optional[int]*                                                    | :heavy_minus_sign:                                                 | How many live contracts use the item.                              |
| `contracts`                                                        | List[[models.UpdateItemContract](../models/updateitemcontract.md)] | :heavy_minus_sign:                                                 | Up to five of the live contracts that use the item.                |