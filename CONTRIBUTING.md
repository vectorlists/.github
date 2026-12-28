# Contributing

Thank you for looking. Most useful right now, in this order:

1. **A review of the C code** by somebody who knows PostgreSQL. Start with `src/` and the triggers in `sql/` of [`vectorlists`](https://github.com/vectorlists/vectorlists).
2. **A wrong or missing answer.** Open an issue with the smallest table that shows it.
3. **A better setting for a system we compare with.** Open an issue in [`vectorlists-benchmark`](https://github.com/vectorlists/vectorlists-benchmark). We will run it and correct the paper if it changes a result.

For a change to the code, please open an issue first. In `vectorlists`, `make installcheck` must pass, and a repaired fault needs a test that failed before. GitHub runs all tests on PostgreSQL 14 to 18 for every pull request.

If an AI wrote part of your change, say so. Much of this code was written that way too.
