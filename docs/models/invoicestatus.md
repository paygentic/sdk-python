# InvoiceStatus

The current status of the invoice. APPROVED: the invoice was approved and Paygentic is issuing it; it moves to ISSUED on its own, usually within seconds, unless it is cancelled first. PROJECTED is returned only by GET /v2/invoices/projected and is never the status of a stored invoice.

## Example Usage

```python
from paygentic_sdk.models import InvoiceStatus

# Open enum: unrecognized values are captured as UnrecognizedStr
value: InvoiceStatus = "ACTIVE"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"ACTIVE"`
- `"CLOSING"`
- `"CLOSED"`
- `"CALCULATING"`
- `"DRAFT"`
- `"APPROVED"`
- `"ISSUED"`
- `"PAYMENT_FAILED"`
- `"PAID"`
- `"CANCELLED"`
- `"WRITTEN_OFF"`
- `"FAILED"`
- `"PROJECTED"`
