# Supplier Recall Check | UiPath Maestro Flow

My first **UiPath Maestro Flow**. It reads a shipment notice from Gmail, identifies the supplier, checks that supplier against **live FDA food recall data**, assesses the risk against a company policy, and asks a human to review only when the result is not clear.


---

## Flow overview

![Complete Maestro Flow](assests/01-complete-flow.png)

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Get Email List]
    B --> C[Download Email Attachment]
    C --> D[Agent: Identify shipment]
    D --> E[Script: Clean supplier name]
    E --> F[HTTP: Search FDA recalls]
    F -->|Non-200| G[End]
    F -->|200| H[Filter: Class I and II]
    H --> I[Agent: Assess recall risk]
    I --> J{Needs a human?}
    J -->|CLEAR| K[End]
    J -->|REVIEW or HOLD| L[Quick Form: Quality review]
    L -->|Approve or Deny| M[End]
```

## Tech stack

| Component | Purpose |
|---|---|
| UiPath Maestro Flow | Orchestration |
| Gmail connector | Read the shipment email and attachment |
| Autonomous Agents | Document extraction and risk assessment |
| Analyze Files tool | Read the shipment PDF |
| Storage Bucket and Context index | Ground the assessment in the recall policy |
| [openFDA Food Enforcement API](https://open.fda.gov/apis/food/enforcement/) | Live recall data |
| JavaScript | Clean the supplier name |
| Quick Form | Human-in-the-loop review |

## Prerequisites

- UiPath Cloud account (the free Community plan was the starting point in the guide)
- Gmail account that can send and receive the test mail
- Shipment notice and recall policy PDFs from the `resources`

---

## Build walkthrough

### 1. Create the project

In Studio, create a new **Maestro Flow** and rename the solution to `Supplier Recall Check`.


### 2. Get the shipment email

Add **Get Email List**, create a Gmail connection in the **Shared** folder, and set:

- Email folder: `Inbox`
- Additional filter: `subject:"Shipment Notice"`

### 3. Download the attachment

Add **Download Email Attachment By File Name** and set **Email ID**:

```
$vars.getEmailList1.output[0].ID
```

### 4. Identify the shipment (Agent 1)

An Autonomous Agent with the **Analyze Files** tool reads the document. Its prompt tells it to pick the sending company (not the consignee or carrier) and to return `UNKNOWN` rather than guess.
Find Agent 1 prompts here - `/Agent_1 _Prompts.txt`

| Output | Meaning |
|---|---|
| `supplierName` | Legal name of the supplier |
| `productDescription` | Goods shipped |
| `lotNumber` | Lot or batch numbers |
| `shipmentDate` | Date in `YYYY-MM-DD` format |


### 5. Clean the supplier name (Script)

Removes suffixes such as Inc. or LLC, plus punctuation, so the name matches openFDA records more reliably.

```javascript
const raw = $vars.autonomousAgent1.output.supplierName || "";

const cleaned = raw
  .replace(/\b(inc|llc|ltd|co|corp|corporation|company)\.?\b/gi, "")
  .replace(/[,\.]/g, "")
  .replace(/\s+/g, " ")
  .trim();

return { supplierClean: cleaned };
```



### 6. Search FDA recalls (HTTP Request)

URL expression:

```javascript
[ "https://api.fda.gov/food/enforcement.json?search=recalling_firm:\"",
  $vars.script1.output.supplierClean, "\"&limit=20" ].join('')
```

| Branch | Condition |
|---|---|
| Success | `$self.output.code === 200` |
| Error | `$self.output.code !== 200` (goes to End) |

openFDA returns **404 when there are no matches**, so that branch normally means no recall was found.



### 7. Keep important recalls (Filter)

- Collection: `$vars.httpRequest1.output.body.results`
- Keep items where Classification equals `Class I` **OR** `Class II`



### 8. Assess recall risk (Agent 2)

A second Autonomous Agent compares the shipment with the recall records, using the policy PDF through a Context index named `supplier-quality-recall`. It checks product match, lot overlap, and recall status and age. Unknown information makes the result more cautious.
Find Agent 2 prompts here - `/Agent_2_Prompts.txt`

| Disposition | Meaning |
|---|---|
| `CLEAR` | Release to normal receiving |
| `REVIEW` | Segregate until a human decides |
| `HOLD` | Quarantine and escalate the same day |

Output Variables: `recommendation`, `rationale`, `productMatch`, `lotOverlap`, `drivingRecall`

### Note - Create a Storage Bucket on Same Tenant Folder
Upload file `resources/Supplier_Quality_Recall_Policy.pdf`, this will act as 'Context' for Agent 2.
![Storage Bucket View](assests/02-storage-bucket.png)

### 9. Needs a human? (Decision)

```javascript
$vars.autonomousAgent2.output.recommendation !== "CLEAR"
```

`False` goes to End. `True` goes to the review form.


### 10. Quality review (Quick Form)

The reviewer sees the supplier, shipment details, recommendation, rationale, match results, driving recall and recall reasons, adds notes, then selects **Approve** or **Deny**. Showing the recall reasons lets the reviewer check the agent's judgment.


---

## How to run

1. Send an email to the connected Gmail account with the subject `Shipment Notice` and attach `Shipment_Notice_RunA.pdf`.
2. Click **Debug** in Studio.
3. Complete the Quality review form if it opens.



## Results

The test document names **Rizo Lopez Foods, Inc.**, which has an FDA recall on record. The expected disposition is `HOLD` or `REVIEW`, which opens the human review form. Results can change as openFDA data updates.
![Expected Results](assests/03-expected-results.png)



---

## Troubleshooting

| Problem | What to check |
|---|---|
| Wrong company extracted | Supplier role rules in Agent 1's system prompt |
| 404 for an expected supplier | Script output, then the API URL in a browser |
| Empty filter result | The recalls may all be Class III |
| Review form does not open | Agent recommendation and Decision condition |

## Known limitations

- The whole shipment is assessed together, not line by line.
- API errors and timeouts follow the same path as "no recalls found", so this is not production-ready.
- Live data means results may differ between runs.

## Resources
- [UiPath Maestro documentation](https://docs.uipath.com/maestro/automation-cloud/latest/user-guide/flow-getting-started)
- [openFDA Food Enforcement API](https://open.fda.gov/apis/food/enforcement/)

## Author

[Shaik Mustaq](https://github.com/Shaik-Mustaq)
