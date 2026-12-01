# ContractLinePrice

How the line is priced: a pricing model and its properties, for example `standard` with `unitPrice`.


## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `model`                                                                                    | *str*                                                                                      | :heavy_check_mark:                                                                         | The pricing model, for example `standard`.                                                 |
| `properties`                                                                               | Dict[str, *Any*]                                                                           | :heavy_check_mark:                                                                         | The model's properties. A rate is a decimal string, for example `{ "unitPrice": "1000" }`. |