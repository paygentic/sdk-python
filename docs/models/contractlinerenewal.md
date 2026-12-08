# ContractLineRenewal

Whether the line is copied into the contract's renewal: `include` copies it, `exclude` ends it with the contract.

## Example Usage

```python
from paygentic_sdk.models import ContractLineRenewal

# Open enum: unrecognized values are captured as UnrecognizedStr
value: ContractLineRenewal = "include"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"include"`
- `"exclude"`
