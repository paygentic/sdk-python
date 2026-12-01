# LineItemSourceType

`subscription` for a line of a subscription, `contract` for a line generated from a contract, `manual` for a manual line on a contract line or on a customer alone. More values may be added.

## Example Usage

```python
from paygentic_sdk.models import LineItemSourceType

# Open enum: unrecognized values are captured as UnrecognizedStr
value: LineItemSourceType = "subscription"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"subscription"`
- `"contract"`
- `"manual"`
