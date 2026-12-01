# ContractPaymentTerm

`in_advance` charges a period when it starts. `in_arrears` charges it when it ends.

## Example Usage

```python
from paygentic_sdk.models import ContractPaymentTerm

# Open enum: unrecognized values are captured as UnrecognizedStr
value: ContractPaymentTerm = "in_advance"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"in_advance"`
- `"in_arrears"`
