<img src="logo.svg" width="48" align="right" alt="">

# vectorlists

**Vector search that only looks at the rows a person may see**, inside PostgreSQL.

A usual vector index covers the whole table and drops the forbidden rows afterwards. On questions about something outside a user's list, pgvector with its default settings found 66% and 54% of the right rows on our two text sets, without an error. `vectorlists` keeps a small, compressed copy of every permission list and searches only that.

| On 1.0 and 1.5 million rows, ten answers, one client | Right rows found | Time |
|---|---|---|
| pgvector, tuned | 95 to 99% | 14 and 24 ms |
| vectorlists | about 99% | 0.7 and 1.6 ms |

The price is space: every membership carries its own code. [The paper](https://doi.org/10.5281/zenodo.25686149) has the comparison with Qdrant, the costs, and a section on what all this does not show.

## Where to go

| | |
|---|---|
| Try the extension | [`vectorlists`](https://github.com/vectorlists/vectorlists) |
| Check or repeat the measurements | [`vectorlists-benchmark`](https://github.com/vectorlists/vectorlists-benchmark) |
| Read the paper (preprint, not peer reviewed) | [doi.org/10.5281/zenodo.25686149](https://doi.org/10.5281/zenodo.25686149) |

**Status:** a research prototype, mostly written by an AI assistant under the direction of its author, Ahmad Shah. It is tested on PostgreSQL 14 to 18, but no person with PostgreSQL experience has reviewed it yet. If you are one, [your review is very welcome](https://github.com/vectorlists/vectorlists/issues).
