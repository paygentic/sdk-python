# ContractStatus

`draft` and `rejected` hold while the contract was never approved. After approval the status follows the dates, on the customer's clock: `scheduled` before `contractStart`, `active` from it, and `ended` once `contractEnd` or `terminatedAt` has passed.

## Example Usage

```python
from paygentic_sdk.models import ContractStatus

# Open enum: unrecognized values are captured as UnrecognizedStr
value: ContractStatus = "draft"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"draft"`
- `"rejected"`
- `"scheduled"`
- `"active"`
- `"ended"`
