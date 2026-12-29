# Google Cloud · Reconcile a total row

Read the [Google Cloud CSV](../sample-bills/google.csv). Which four values are present in the unrounded column? Should you sum all four?

## Answer

Use the three detail rows. Cloud SQL is $21.134 − $1.129 = $20.005. Cloud Storage contributes $4.005. Together they yield **$24.010**, matching the $24.01 invoice total. The final row is a check. Counting it as another service would double the bill.

Keep full precision until the final sum. Review the credit separately when estimating future costs. This example gives no information about database utilization.

[Open Google Cloud analyzer](https://findcloudcost.com/gcp-cost-analyzer/) · [Investigate stopped Cloud SQL charges](https://findcloudcost.com/stopped-cloud-sql-costs/) · [More exercises](../README.md)
