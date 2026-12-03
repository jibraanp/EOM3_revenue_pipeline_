# Incident note: store revenue pipeline

**Your name:**
**Date:**

## Summary

In two or three sentences: what was wrong with the report, and what state is it in now?

## Faults found

Copy the block below once for every fault you fixed.

### Fault 1

- **Symptom:** what someone saw, and which message it explains.

  Operations, 07:45. The nightly job timed out, so we reran it at 07:30. Since the rerun, every figure in the table is double what it was yesterday.
- **Root cause:** the file and function, and why the code gave the wrong result.

    In file load.py, in function load_table, in method to_sql: if_exists="append"
- **Fix:** what you changed.
  if_exists="replace"
- **Prevention:** a test, a check or a habit that would catch this next time.

### Fault 2

- **Symptom:** what someone saw, and which message it explains.

  Finance, 08:25. Reminder: we resubmitted store 2's April target on 10 April. The later submission replaces the earlier one.
- **Root cause:** the file and function, and why the code gave the wrong result.

  In file tranform.py, in function clean_targets, all rows are kept
- **Fix:** what you changed.

  added .drop_duplicates(subset = ["store_id", "month"], keep = "last") to the end
- **Prevention:** a test, a check or a habit that would catch this next time.

### Fault 3

- **Symptom:** what someone saw, and which message it explains.

  Store 1 manager, 08:40. April is about £3,000 below what our tills recorded.
- **Root cause:** the file and function, and why the code gave the wrong result.

  In extract.py, in PAYMENTS_SQL, at the end of the query: p.payment_date <= :end
- **Fix:** what you changed.

  p.payment_date < CAST(:end AS date)+1
- **Prevention:** a test, a check or a habit that would catch this next time.

### Fault 4

- **Symptom:** what someone saw, and which message it explains.

  Customer services, 09:05. The report says there were no payments for unreturned rentals in any month. We know a film rented from store 2 in March has never come back.
- **Root cause:** the file and function, and why the code gave the wrong result.

  In file transform.py, in function clean_payments, in method dropna: ()
- **Fix:** what you changed.

  dropna(subset="payment_id")
- **Prevention:** a test, a check or a habit that would catch this next time.

### Fault 5

- **Symptom:** what someone saw, and which message it explains.

  Finance, 08:20. We sent targets for both stores for February, March and April. The report doesn't show a single target.
- **Root cause:** the file and function, and why the code gave the wrong result.

  In file transform.py, in function clean_targets: methods extract(r"Store (\d)")
- **Fix:** what you changed.
  
  Changed the regex in extract() to r"(?i)store[\s-]*0*(\d+)"
- **Prevention:** a test, a check or a habit that would catch this next time.

### Fault 6

- **Symptom:** what someone saw, and which message it explains.

  Finance, 08:20. We sent targets for both stores for February, March and April. The report doesn't show a single target.
- **Root cause:** the file and function, and why the code gave the wrong result.

  In file transform.py, in function clean_targets, in to_datetime()
- **Fix:** what you changed.

  Included dayfirst = True in to_datetime()
- **Prevention:** a test, a check or a habit that would catch this next time.
## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line
from `pytest`.

```
Loaded 6 rows into jp_store_monthly_revenue
Loaded: £60,797.86 from 14,414 payments
Source: £60,797.86 from 14,414 payments
Totals match the source: True

6 passed in 1.10s
```


## Anything still open

Faults you suspect but didn't fix, or questions you would ask the business.
