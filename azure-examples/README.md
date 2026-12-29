# Azure · Separate usage from adjustments

Read the [Azure CSV](../sample-bills/azure.csv). The three entries cover two January dates in US date format. What would happen if you ignored the negative entry?

## Answer

The VM line contributes $44.25. Storage adds $8.25 and a $1.25 credit brings net storage to $7.00. The sample total is **$51.25**. Adding only positive charges would report $52.50. These two days are insufficient to infer a full monthly run rate.

Before investigating an idle VM, identify the period and its allocation state. The sample does not include either a resource identifier or a power-state timeline.

[Open Azure analyzer](https://findcloudcost.com/azure-cost-analyzer/) · [Model an allocated shutdown](https://findcloudcost.com/azure-vm-stopped-vs-deallocated/) · [More exercises](../README.md)
