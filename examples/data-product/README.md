# Data product: Golden Customers

A complete contract for a master data product. It shows how governance decisions end up in a file that a pipeline can check:

| Decision | Where in the contract |
|---|---|
| Who decides, who maintains? | `team` with Data Owner and Data Steward |
| Who may see personal data, and who approves it? | `roles`, `classification` and the `pii` tag |
| What does "good enough" mean? | `quality` rules with a `dimension` and a threshold |
| How long is data kept? | `slaProperties` |

Run it against the sample data:

```bash
cd examples/data-product
datacontract test customers.odcs.yaml
```

To see it fail, change `C-10006` in `customers.csv` to the segment `retial` and the VAT ID of `C-10001`. The test then reports the wrong segment and the undetected duplicate.

All companies and contacts are fictional.
