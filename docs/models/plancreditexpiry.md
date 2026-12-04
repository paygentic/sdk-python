# PlanCreditExpiry

When each refill's credits expire. Optional on write and always returned on read; an allocation stored without one reads as `never`. `end_of_period` is accepted only with a `recurrencePeriod`.


## Supported Types

### `models.PlanCreditExpiryNever`

```python
value: models.PlanCreditExpiryNever = /* values here */
```

### `models.PlanCreditExpiryEndOfPeriod`

```python
value: models.PlanCreditExpiryEndOfPeriod = /* values here */
```

### `models.PlanCreditExpiryAfter`

```python
value: models.PlanCreditExpiryAfter = /* values here */
```

