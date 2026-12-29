# AWS · A $22 increase

Use the [AWS CSV](../sample-bills/aws.csv) or [open the matching demo](https://findcloudcost.com/aws-cost-analyzer/). The rows labeled January 1 and February 1 represent full months. For manual import choose the monthly AWS date option before selecting the file.

1. Compare January and February. Exclude the service total row when summing dates.
2. Compare each service’s dollar increase and percentage growth. Do the rankings agree?
3. If the monthly limit is $120, what is the February overage?

## Answer

| Service | January | February | Change | Growth |
| --- | ---: | ---: | ---: | ---: |
| EC2 | $90 | $106 | +$16 | 17.8% |
| S3 | $15 | $21 | +$6 | 40% |
| Total | $105 | $127 | +$22 | 21.0% |

EC2 accounts for about 73% of the extra dollars. S3 has the higher growth rate. February is $7 above the limit. Both months together total $232. These totals alone cannot establish that an instance was idle.

[Check retained EC2 charges](https://findcloudcost.com/stopped-ec2-instance-charges/) · [More exercises](../README.md)
