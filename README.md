# AI-2 — Prompt Engineering

## 1. Objective and experimental setup

The objective is to explore zero-shot prompting, few-shot prompting, step-by-step reasoning and structured JSON output.

- Date: 27 November 2026
- Sentiment and reasoning experiments: Gemini in Google AI Studio.
- Structured output experiments: ChatGPT, after Gemini became temporarily unavailable.
- Exact model versions and settings were not recorded in the supplied transcripts.
- Method: 17 prompt runs with actual responses copied by the experimenter. Separate fresh sessions were recommended but not confirmed; earlier conversation context may have influenced results. No API replication or API JSON mode was performed. Evaluation is manual.
- Response blocks preserve the supplied answer text; interface timestamps, SVG markers and collapsed Thoughts controls are excluded. Prompt templates preserve the wording with whitespace normalized. The direct reasoning prompt is reconstructed from the supplied test instructions because only its response was copied.

## 2. Zero-shot vs. few-shot prompting

### Zero-shot prompt

```text
Classify the sentiment of the following customer review as Positive, Negative, or Neutral. Return only the label.

Review: {{review}}
```

### Few-shot prompt

```text
Classify the sentiment of the following customer review as Positive, Negative, or Neutral. Return only the label.

Review: The product works perfectly and I love it.
Label: Positive

Review: It broke after one day.
Label: Negative

Review: The package arrived on Tuesday.
Label: Neutral

Review: The screen is excellent but the battery is disappointing.
Label: Neutral

Review: {{review}}
Label:
```

Replace `{{review}}` with each test review below. The intended labeling convention is that balanced mixed reviews are Neutral, factual reviews are Neutral, and clearly favorable or unfavorable reviews receive the corresponding label.

### Test inputs and actual response blocks

| ID | Review (exact input) | Expected label |
|---|---|---|
| 1 | The headphones sound amazing and are comfortable. | Positive |
| 2 | The charger stopped working after two days. | Negative |
| 3 | The parcel contains two cables. | Neutral |
| 4 | The camera is great but the battery is terrible. | Neutral |
| 5 | Delivery was slow, but overall I am very happy with the product. | Positive |

Zero-shot responses, in input order:

**Test 1**
```text
Positive
```
**Test 2**
```text
Negative
```
**Test 3**
```text
Neutral
```
**Test 4**
```text
Neutral
```
**Test 5**
```text
Positive
```

Few-shot responses, in input order:

**Test 1**
```text
Positive
```
**Test 2**
```text
Negative
```
**Test 3**
```text
Neutral
```
**Test 4**
```text
Neutral
```
**Test 5**
```text
Positive
```

### Results and analysis

| Metric | Zero-shot | Few-shot |
|---|---:|---:|
| Correct labels | 5/5 | 5/5 |
| Observed accuracy | 100% | 100% |
| Label-only responses | 5/5 | 5/5 |

Accuracy = correct labels / total inputs × 100.

Both approaches matched all five expected labels in these tests. Few-shot examples clarify the desired treatment of balanced mixed reviews, but they did not improve measured accuracy here. A larger dataset with ambiguous reviews and isolated runs would be necessary to establish whether examples improve consistency.

## 3. Chain-of-thought / step-by-step prompting

### Direct prompt

```text
A customer buys a laptop priced at Rs. 48,000. The store applies a 15% discount, followed by an additional 10% discount on the reduced price. GST of 18% is applied to the final discounted price. A delivery charge of Rs. 250 is then added.

What is the total amount payable? Return only the final answer.
```

### Actual model response

```text
Rs. 43,579.60
```

### Step-by-step prompt

```text
A customer buys a laptop priced at Rs. 48,000. The store applies a 15% discount, followed by an additional 10% discount on the reduced price. GST of 18% is applied to the final discounted price. A delivery charge of Rs. 250 is then added. Think step by step and show a concise calculation for each discount, GST and delivery charge before giving the final answer.
```

### Actual model response

```text
1. **First Discount (15%):**
   - Discount = 15% of Rs. 48,000 = Rs. 7,200
   - Price after first discount = Rs. 48,000 − Rs. 7,200 = Rs. 40,800
2. **Second Discount (10% on reduced price):**
   - Discount = 10% of Rs. 40,800 = Rs. 4,080
   - Final discounted price = Rs. 40,800 − Rs. 4,080 = Rs. 36,720
3. **GST (18% on final discounted price):**
   - GST = 18% of Rs. 36,720 = Rs. 6,609.60
   - Price after GST = Rs. 36,720 + Rs. 6,609.60 = Rs. 43,329.60
4. **Delivery Charge:**
   - Total payable = Rs. 43,329.60 + Rs. 250 = Rs. 43,579.60

**Final Answer:** Rs. 43,579.60
```

### Verification and analysis

Independent arithmetic reference: 48000 × 0.85 × 0.90 × 1.18 + 250 = 43579.60.

Both responses are correct, so no accuracy improvement was observed in these tests. Only one problem was tested, and session isolation was not confirmed, so the comparison cannot establish a general accuracy benefit. The worked calculation makes the answer easier to verify. The displayed steps are a concise mathematical explanation, not a record of private internal reasoning.

## 4. Structured output prompting

### JSON schema

```json
{
  "type": "object",
  "properties": {
    "name": {"type": ["string", "null"]},
    "date": {"type": ["string", "null"], "format": "date"},
    "amount": {"type": ["number", "null"]}
  },
  "required": ["name", "date", "amount"],
  "additionalProperties": false
}
```

All amounts are in Indian rupees. Dates must be YYYY-MM-DD and represent valid calendar dates. Unknown fields must be null.

### Final structured-output prompt

```text
Extract the customer name, transaction date and amount in Indian rupees from the input.

Return exactly one valid JSON object with these keys: name, date, amount.

Rules:
- name: string or null.
- date: string in YYYY-MM-DD format or null. Interpret numeric dates as DD/MM/YYYY.
- amount: number or null. Remove currency symbols and thousands separators.
- Use null for missing or ambiguous values.
- Do not invent information.
- Do not include Markdown fences, comments, explanations or extra keys.

Example input: Ravi paid Rs. 1,250 on 3 May 2026.
Example output: {"name":"Ravi","date":"2026-05-03","amount":1250}

Input: {{text}}
```

### Test 1 — standard transaction

Input:
```text
Ananya Sharma paid Rs. 2,450 on 15 November 2026.
```
Response:
```json
{"name":"Ananya Sharma","date":"2026-11-15","amount":2450}
```

### Test 2 — numeric date and decimal amount

Input:
```text
Receipt: 07/11/2026 | Customer: Rahul Kumar | Total: INR 1,299.50.
```
Response:
```json
{"name":"Rahul Kumar","date":"2026-11-07","amount":1299.50}
```

### Test 3 — missing date

Input:
```text
Priya paid ₹850 for an order. The transaction date was not recorded.
```
Response:
```json
{"name":"Priya","date":null,"amount":850}
```

### Test 4 — missing name

Input:
```text
Anonymous customer transaction: 2026-11-21, amount Rs. 3,000. No customer name recorded.
```
Response:
```json
{"name":null,"date":"2026-11-21","amount":3000}
```

### Test 5 — missing amount

Input:
```text
Meera placed an order on November 25, 2026. The amount has not been confirmed.
```
Response:
```json
{"name":"Meera","date":"2026-11-25","amount":null}
```

### Manual assessment

| Test | Valid JSON | Matches schema | Correct extraction |
|---|---|---|---|
| 1 | Pass | Pass | Pass |
| 2 | Pass | Pass | Pass |
| 3 | Pass | Pass | Pass |
| 4 | Pass | Pass | Pass |
| 5 | Pass | Pass | Pass |

Observed success rate = 5/5 × 100 = 100%.

The explicit field types, date convention, null handling, exact example and prohibition on additional text make the requested format unambiguous. All five displayed responses satisfy the schema on manual inspection, including missing fields. No baseline structured-output prompt was independently tested, so the contribution of each instruction cannot be measured. API Structured Outputs could provide stronger schema enforcement, but it was not used here. Valid JSON also does not guarantee factually correct extraction.

## 5. Conclusion

Zero-shot prompting is useful for simple tasks, while few-shot prompting helps communicate task-specific conventions. Worked reasoning makes multi-step calculations easier to check. Explicit schemas and examples help define machine-readable outputs and missing-value behavior. All 17 observed answers met the selected evaluation criteria. These small tests do not establish general reliability. Repeated isolated runs, a larger dataset, a structured-output baseline and API replication would strengthen the evaluation. The Gemini availability error was an operational interruption, not a scored JSON response.

## 6. References

- OpenAI Prompt Engineering Guide: https://platform.openai.com/docs/guides/prompt-engineering
- Prompt Engineering Guide: https://www.promptingguide.ai/

## 7. AI usage declaration

I used ChatGPT to help design the prompts, prepare this report; I ran the prompts in Google AI Studio and ChatGPT and collected the actual responses. I can explain the techniques, calculations, schema and limitations. No application code was required.
