# Monthly cloud cost review

Use one copy per currency and billing scope. Keep the completed copy private.
Use role names and service labels. Leave out account IDs, keys, prompts and customer data.

## Set the baseline

- Period and time zone __________
- Currency and scope __________
- Outcome measured (e.g. accepted documents or paying accounts) __________
- [ ] Match current and previous periods, including the treatment of credits, tax and support.
- [ ] Separate expiring credits, refunds, commitments and one-time charges.
- [ ] Reconcile service totals against the final invoice. Record any unexplained difference.

| Measure | Previous month | Current month |
| --- | ---: | ---: |
| Comparable spend | | |
| Successful outcomes | | |
| Spend per outcome | | |
| Largest service charge | | |
| Monthly budget | | |

Divide spend by completed outcomes only when the count is positive.
Example with fictional USD amounts: $120 for 800 tasks is $0.15 each.
At $135 for 1,000 tasks, the total rose 12.5% while unit cost fell 10%.

## Investigate one change

- [ ] AWS EC2. Match stopped instances with retained volumes, snapshots and Elastic IPs.
- [ ] Azure VMs. Check whether shutdown left a host allocated. Reconcile disk and network charges.
- [ ] Cloud SQL. Split runtime, storage, separately billed backups and IP charges by SKU.
- [ ] AI. Count accepted tasks once. Include paid retries and separately billed tools once.
- [ ] Check service ownership, recovery requirements, peak demand and quality before acting.

## Record the decision

- Hypothesis and evidence __________
- Owner and review date __________
- Estimated monthly reduction and assumptions __________
- One-time implementation cost __________
- Reliability or quality threshold for rollback __________
- [ ] Next month, compare actual spend with a baseline adjusted for workload volume.
- [ ] Record the observed difference separately from the original estimate.
- [ ] Check whether a price change, credit or another intervention explains the result.

FindCloudCost · https://findcloudcost.com/cloud-cost-guides/
