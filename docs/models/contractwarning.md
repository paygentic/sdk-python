# ContractWarning

A note on the pending change that never stops an approval. `CONTRACT_HAS_RENEWAL`: the contract has a renewal, which copied its lines when it was created and does not take this change; make the change on the renewal too.


## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `code`                                                               | [models.ContractWarningCode](../models/contractwarningcode.md)       | :heavy_check_mark:                                                   | N/A                                                                  |
| `renewal_contract_id`                                                | *str*                                                                | :heavy_check_mark:                                                   | Unique identifier for a contract.                                    |
| `renewal_contract_start`                                             | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_check_mark:                                                   | N/A                                                                  |
| `message`                                                            | *str*                                                                | :heavy_check_mark:                                                   | N/A                                                                  |