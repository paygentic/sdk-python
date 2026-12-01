# InvoiceLineItemType

The kind of the stored line. New values may be added, so treat an unrecognised one as a line of an unknown kind rather than failing. A `credit_draw` line records the credits a credit price drew from the customer's credit pool and bills no money; a `credit_overage` line bills the credits no pool grant could cover.

## Example Usage

```python
from paygentic_sdk.models import InvoiceLineItemType

# Open enum: unrecognized values are captured as UnrecognizedStr
value: InvoiceLineItemType = "fee"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"fee"`
- `"metered"`
- `"credit_draw"`
- `"credit_overage"`
- `"manual"`
- `"discount"`
- `"adjustment"`
