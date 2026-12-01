# ContractRateType

`amount` is a rate in currency. `proportion` is a share of another amount.

## Example Usage

```python
from paygentic_sdk.models import ContractRateType

# Open enum: unrecognized values are captured as UnrecognizedStr
value: ContractRateType = "amount"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"amount"`
- `"proportion"`
