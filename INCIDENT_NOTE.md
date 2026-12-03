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
- **Root cause:** the file and function, and why the code gave the wrong result.
- **Fix:** what you changed.
- **Prevention:** a test, a check or a habit that would catch this next time.

## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line
from `pytest`.

```
(paste here)
```

## Anything still open

Faults you suspect but didn't fix, or questions you would ask the business.
