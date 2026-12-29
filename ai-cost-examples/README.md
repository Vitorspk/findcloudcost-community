# AI APIs · Usage, spend and outcomes

The [activity CSV](../sample-bills/activity.csv) covers two days. The [cost CSV](../sample-bills/openai.csv) covers only the first day. Use separate views for activity and costs in the [OpenAI analyzer](https://findcloudcost.com/openai-cost-analyzer/).

1. Find total input, cached input, uncached input, output and requests.
2. How much was charged in the cost file? Can it establish the cost of both days?

## Answer

Across the two days there are 20,000 input tokens, including 5,000 cached tokens. That leaves 15,000 uncached. There are 3,500 output tokens and 41 requests. The two billing lines sum to $0.02 for day one. Day two is missing from the billing sample. Do not divide this amount by all 41 requests.

## A separate decision

Suppose 800 documents pass review after $72 of first attempts, $18 of retries and $6 in tools. Cost per accepted document is $96 ÷ 800 = $0.12. A second model delivers 960 accepted documents for $108, or $0.1125 each. Compare the same quality standard and input mix. Your application needs to count outcomes separately.

[Try the unit cost calculator](https://findcloudcost.com/llm-cost-per-successful-request/) · [More exercises](../README.md)
