# Filing

Whether the tax records of the discount are filed with Quaderno: `pending` until filed, `filed` when done, `needs_manual_filing` when Quaderno refused and you file it by hand.

## Example Usage

```python
from paygentic_sdk.models import Filing

# Open enum: unrecognized values are captured as UnrecognizedStr
value: Filing = "pending"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"pending"`
- `"filed"`
- `"needs_manual_filing"`
