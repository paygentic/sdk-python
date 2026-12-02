# Window

The span over which usage is rounded up to whole blocks. Only 'billing_period' is supported: usage is totalled over each billed period of the price and rounded up once. A package price must set pricingUnitId, and cannot set grantDiscountEnabled or invoiceDisplayGroup.

## Example Usage

```python
from paygentic_sdk.models import Window

# Open enum: unrecognized values are captured as UnrecognizedStr
value: Window = "billing_period"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"billing_period"`
