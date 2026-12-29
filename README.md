# FindCloudCost Community

[Download the free FinOps practice kit](https://github.com/Vitorspk/findcloudcost-community/releases/download/v1.0.0/FindCloudCost-Practice-Kit.zip) · [FindCloudCost on X](https://x.com/findcloudcost)

Unzip the folder and open **START-HERE.html** in your browser. Work through four short exercises on growth, credits, total rows and missing costs. Reveal each answer when you are ready. The worksheet works offline and includes a monthly review checklist. No installation or signup required.

[![Find cloud waste. Keep your data private.](screenshots/community-cover.png)](https://findcloudcost.com/workspace/)

Practice reading cloud bills with five small, fictional CSVs. Each exercise works on paper, in a spreadsheet or in the free [FindCloudCost workspace](https://findcloudcost.com/workspace/). No account, payment card or cloud key is needed.

## Where did the extra $22 go?

Open the [AWS demo](https://findcloudcost.com/aws-cost-analyzer/). Start with the two months in the **Spend by provider** table. January cost $105 and February cost $127. Which service explains most of the difference?

[Check your answer](aws-examples/README.md) · [Try the CSV](sample-bills/aws.csv) · [Browse the complete guide library](https://findcloudcost.com/cloud-cost-guides/)

## Choose a question

| Question | Exercise | Sample |
| --- | --- | --- |
| Did compute or storage grow faster? | [AWS month-over-month changes](aws-examples/README.md) | [AWS](sample-bills/aws.csv) |
| How does a credit affect the bill? | [Azure net charges](azure-examples/README.md) | [Azure](sample-bills/azure.csv) |
| Which rows count toward the invoice? | [Google Cloud totals](gcp-examples/README.md) | [Google Cloud](sample-bills/google.csv) |
| How do cache hits and retries affect unit cost? | [OpenAI usage and cost per successful task](ai-cost-examples/README.md) | [Costs](sample-bills/openai.csv) · [Activity](sample-bills/activity.csv) |

[Run a monthly review](finops-checklists/monthly-finops-checklist.md) · [Investigate a bill](cloud-cost-guides/README.md) · [See the interface](screenshots/README.md)

## Working with the samples

Download the raw CSV file from GitHub before choosing it in the analyzer. The examples use different dates and scopes. Work one exercise at a time and keep currencies separate. The workspace opens with a different fictional portfolio so your starting numbers may differ until you import the exercise file.

FindCloudCost processes supported billing files in your browser. The public repository contains learning materials for the hosted product. It does not contain the application source. Read the [privacy notice](https://findcloudcost.com/privacy/) and [security notes](https://findcloudcost.com/security/) before using real reports in the product.

For a correction, email [FindCloudCost support](mailto:support@findcloudcost.com) with the exercise name and a description using the samples. Never post invoices, account IDs, secrets, prompts or customer information on GitHub or send them to support.
