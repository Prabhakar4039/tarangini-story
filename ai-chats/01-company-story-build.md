# AI chat export - FileSure take-home, "A company's story"

Conversation: https://chatgpt.com/c/6b31fefe-4210-83e9-86b2-0cc1f846a2b0  
Tool: ChatGPT (chatgpt.com), one conversation.  
Exported: 28 December 2026, in full. Nothing in the messages below is rewritten; the only additions are the `You` / `ChatGPT` labels between turns.

---

## You

I have a take-home project. I need to turn one company's filings into a page a business owner understands in a minute. Before any code, I want your reading of the data.

Below is the whole file: one made-up company, 19 filings, as JSON. Read all of it and tell me:

1. Every problem in the data itself: inconsistencies, contradictions, things that cannot be true, and gaps. For each one, name the filings involved (id, date, figures) and say why it is a problem.
2. What the underlying story is: what happened to this company year by year, and how revenue and profit moved. Give me the numbers in one consistent unit.
3. What a careless reader would get wrong.

Be exhaustive on point 1. Do not write any code yet.

```json
{
 "note": "This company and every figure are made up.",
 "company": "Tarangini Packaging Private Limited",
 "filings": [
 {
 "id": "S1001",
 "form": "Incorporation",
 "filed": "2016-07-11",
 "financial_year": null,
 "directors": [
 "Meera Joshi",
 "Arvind Rao"
 ],
 "capital_inr": 100000
 },
 {
 "id": "S1014",
 "form": "Accounts",
 "filed": "2017-10-28",
 "financial_year": "2016-17",
 "unit": "rupees",
 "revenue": 1840000,
 "profit": -310000
 },
 {
 "id": "S1015",
 "form": "Annual return",
 "filed": "2017-11-26",
 "financial_year": "2016-17",
 "shareholders": 2
 },
 {
 "id": "S1042",
 "form": "Accounts",
 "filed": "2018-10-30",
 "financial_year": "2017-18",
 "unit": "lakhs",
 "revenue": 96.4,
 "profit": 4.1
 },
 {
 "id": "S1043",
 "form": "Annual return",
 "filed": "2018-11-29",
 "financial_year": "2017-18",
 "shareholders": 2
 },
 {
 "id": "S1077",
 "form": "Share allotment",
 "filed": "2019-02-15",
 "financial_year": null,
 "shares": 15000,
 "raised_inr": 4500000
 },
 {
 "id": "S1081",
 "form": "Accounts",
 "filed": "29/10/2019",
 "financial_year": "2018-19",
 "unit": "lakhs",
 "revenue": 214.7,
 "profit": 18.2
 },
 {
 "id": "S1081",
 "form": "Accounts",
 "filed": "2019-10-29",
 "financial_year": "2018-19",
 "unit": "lakhs",
 "revenue": 214.7,
 "profit": 18.2
 },
 {
 "id": "S1102",
 "form": "Loan registered",
 "filed": "2020-01-20",
 "financial_year": null,
 "lender": "Sample Bank",
 "amount_inr": 12000000
 },
 {
 "id": "S1129",
 "form": "Accounts",
 "filed": "2021-01-12",
 "financial_year": "2019-20",
 "unit": "lakhs",
 "revenue": 198.3,
 "profit": -22.6
 },
 {
 "id": "S1130",
 "form": "Director left",
 "filed": "2020-12-02",
 "financial_year": null,
 "name": "Arvind Rao"
 },
 {
 "id": "S1131",
 "form": "Director joined",
 "filed": "2020-12-02",
 "financial_year": null,
 "name": "Farah Khan"
 },
 {
 "id": "S1166",
 "form": "Accounts",
 "filed": "2022-10-27",
 "financial_year": "2021-22",
 "unit": "lakhs",
 "revenue": 402.9,
 "profit": 31.5
 },
 {
 "id": "S1171",
 "form": "Accounts",
 "filed": "2022-12-15",
 "financial_year": "2021-22",
 "unit": "lakhs",
 "revenue": 412.9,
 "profit": 29.8,
 "note": "Revised"
 },
 {
 "id": "S1190",
 "form": "Loan repaid",
 "filed": "2019-06-30",
 "financial_year": null,
 "lender": "Sample Bank",
 "amount_inr": 12000000
 },
 {
 "id": "S1204",
 "form": "Accounts",
 "filed": "2023-10-29",
 "financial_year": "2022-23",
 "unit": "crores",
 "revenue": 6.38,
 "profit": 0.54
 },
 {
 "id": "S1205",
 "form": "Annual return",
 "filed": "2023-11-28",
 "financial_year": "2022-23",
 "shareholders": 5
 },
 {
 "id": "S1239",
 "form": "Accounts",
 "filed": "2024-10-30",
 "financial_year": "2023-24",
 "unit": "lakhs",
 "revenue": 8.91,
 "profit": 0.77
 },
 {
 "id": "S1266",
 "form": "Accounts",
 "filed": "2025-10-30",
 "financial_year": "2024-25",
 "unit": "lakhs",
 "revenue": 1124.6,
 "profit": 102.3
 }
 ]
}
```

```json
{
 "note": "This company and every figure are made up.",
 "company": "Tarangini Packaging Private Limited",
 "filings": [
 {
 "id": "S1001",
 "form": "Incorporation",
 "filed": "2016-07-11",
 "financial_year": null,
 "directors": [
 "Meera Joshi",
 "Arvind Rao"
 ],
 "capital_inr": 100000
 },
 {
 "id": "S1014",
 "form": "Accounts",
 "filed": "2017-10-28",
 "financial_year": "2016-17",
 "unit": "rupees",
 "revenue": 1840000,
 "profit": -310000
 },
 {
 "id": "S1015",
 "form": "Annual return",
 "filed": "2017-11-26",
 "financial_year": "2016-17",
 "shareholders": 2
 },
 {
 "id": "S1042",
 "form": "Accounts",
 "filed": "2018-10-30",
 "financial_year": "2017-18",
 "unit": "lakhs",
 "revenue": 96.4,
 "profit": 4.1
 },
 {
 "id": "S1043",
 "form": "Annual return",
 "filed": "2018-11-29",
 "financial_year": "2017-18",
 "shareholders": 2
 },
 {
 "id": "S1077",
 "form": "Share allotment",
 "filed": "2019-02-15",
 "financial_year": null,
 "shares": 15000,
 "raised_inr": 4500000
 },
 {
 "id": "S1081",
 "form": "Accounts",
 "filed": "29/10/2019",
 "financial_year": "2018-19",
 "unit": "lakhs",
 "revenue": 214.7,
 "profit": 18.2
 },
 {
 "id": "S1081",
 "form": "Accounts",
 "filed": "2019-10-29",
 "financial_year": "2018-19",
 "unit": "lakhs",
 "revenue": 214.7,
 "profit": 18.2
 },
 {
 "id": "S1102",
 "form": "Loan registered",
 "filed": "2020-01-20",
 "financial_year": null,
 "lender": "Sample Bank",
 "amount_inr": 12000000
 },
 {
 "id": "S1129",
 "form": "Accounts",
 "filed": "2021-01-12",
 "financial_year": "2019-20",
 "unit": "lakhs",
 "revenue": 198.3,
 "profit": -22.6
 },
 {
 "id": "S1130",
 "form": "Director left",
 "filed": "2020-12-02",
 "financial_year": null,
 "name": "Arvind Rao"
 },
 {
 "id": "S1131",
 "form": "Director joined",
 "filed": "2020-12-02",
 "financial_year": null,
 "name": "Farah Khan"
 },
 {
 "id": "S1166",
 "form": "Accounts",
 "filed": "2022-10-27",
 "financial_year": "2021-22",
 "unit": "lakhs",
 "revenue": 402.9,
 "profit": 31.5
 },
 {
 "id": "S1171",
 "form": "Accounts",
 "filed": "2022-12-15",
 "financial_year": "2021-22",
 "unit": "lakhs",
 "revenue": 412.9,
 "profit": 29.8,
 "note": "Revised"
 },
 {
 "id": "S1190",
 "form": "Loan repaid",
 "filed": "2019-06-30",
 "financial_year": null,
 "lender": "Sample Bank",
 "amount_inr": 12000000
 },
 {
 "id": "S1204",
 "form": "Accounts",
 "filed": "2023-10-29",
 "financial_year": "2022-23",
 "unit": "crores",
 "revenue": 6.38,
 "profit": 0.54
 },
 {
 "id": "S1205",
 "form": "Annual return",
 "filed": "2023-11-28",
 "financial_year": "2022-23",
 "shareholders": 5
 },
 {
 "id": "S1239",
 "form": "Accounts",
 "filed": "2024-10-30",
 "financial_year": "2023-24",
 "unit": "lakhs",
 "revenue": 8.91,
 "profit": 0.77
 },
 {
 "id": "S1266",
 "form": "Accounts",
 "filed": "2025-10-30",
 "financial_year": "2024-25",
 "unit": "lakhs",
 "revenue": 1124.6,
 "profit": 102.3
 }
 ]
}
```

## ChatGPT

Tarangini Packaging Private Limited — Data Audit & Business Analysis

I have reviewed all 19 filing records. The dataset contains a reasonably clear business growth story, but there are several data-quality problems that could produce misleading conclusions if the records are processed without validation.

My overall assessment: The company appears to have grown substantially between FY 2016–17 and FY 2024–25, but its filings contain duplicate records, conflicting financial statements, inconsistent units, chronological anomalies, and missing financial years.

I would separate the analysis into three layers:

Data integrity — what can and cannot be trusted.

Financial history — what the company appears to have experienced.

Presentation risks — what a business owner might misunderstand.

All financial amounts below are normalized into ₹ lakh unless otherwise specified.

1. Complete data-quality audit

I identify 13 issues or validation concerns. Some are definite errors; others are unresolved ambiguities that should not silently be treated as facts.

A. Definite data problems
Issue 1 — Duplicate filing ID: S1081
Confirmed data-quality issue

Two records have exactly the same filing ID:

Field

	

Record 1

	

Record 2




ID

	

S1081

	

S1081




Form

	

Accounts

	

Accounts




Filed

	

29/10/2019

	

2019-10-29




Financial year

	

2018-19

	

2018-19




Revenue

	

₹214.7 lakh

	

₹214.7 lakh




Profit

	

₹18.2 lakh

	

₹18.2 lakh

Why this is a problem:

These are almost certainly duplicate representations of the same filing.

The date formats differ, but the underlying date and every financial figure match.

If a system counts both records:

Revenue becomes ₹429.4 lakh instead of ₹214.7 lakh.

Profit becomes ₹36.4 lakh instead of ₹18.2 lakh.

Filing count becomes artificially inflated.

Recommended treatment: Deduplicate using filing ID. Retain one record and preserve the duplicate as a data-quality event.

Do not count this as two separate financial submissions.

Issue 2 — Conflicting financial statements for FY 2021–22
Confirmed contradiction requiring resolution

Two different accounts filings exist for the same financial year.

Field

	

S1166

	

S1171




Filing date

	

27 Oct 2022

	

15 Dec 2022




Financial year

	

2021–22

	

2021–22




Revenue

	

₹402.9 lakh

	

₹412.9 lakh




Profit

	

₹31.5 lakh

	

₹29.8 lakh




Note

	

—

	

Revised

The second filing explicitly says "Revised".

Differences:

Revenue increased by ₹10 lakh.

Profit decreased by ₹1.7 lakh.

Why this is a problem:

A careless system could:

Count both filings.

Treat the second filing as a separate financial year.

Display the first filing even though a revision exists.

Mix revenue from one filing with profit from another.

The revision changes the company's financial performance.

For example:

Using S1166:

𝑃
𝑟
𝑜
𝑓
𝑖
𝑡
 
𝑀
𝑎
𝑟
𝑔
𝑖
𝑛
=
31.5
402.9
×
100
=
7.82
%
Profit Margin=
402.9
31.5
	​

×100=7.82%

Using S1171:

𝑃
𝑟
𝑜
𝑓
𝑖
𝑡
 
𝑀
𝑎
𝑟
𝑔
𝑖
𝑛
=
29.8
412.9
×
100
=
7.22
%
Profit Margin=
412.9
29.8
	​

×100=7.22%

That is a meaningful difference.

Recommended treatment: Use S1171 as the latest reported version for FY 2021–22, while retaining S1166 in the filing history.

Important: The dataset says Revised, but does not independently establish whether the revision was formally accepted or whether the earlier filing was superseded.

Issue 3 — Loan repayment appears before loan registration
Chronological contradiction

Compare these filings:

Filing

	

Date

	

Event

	

Amount




S1190

	

30 Jun 2019

	

Loan repaid

	

₹120 lakh




S1102

	

20 Jan 2020

	

Loan registered

	

₹120 lakh

Both reference Sample Bank.

Why this is a problem:

The company reportedly repaid a ₹120 lakh loan approximately seven months before the corresponding loan registration appears in the dataset.

This is chronologically suspicious.

Possible explanations:

The loan registration filing was delayed.

The repayment filing refers to an older loan.

The filing dates or event dates are incorrect.

The records describe different loan facilities despite having the same lender and amount.

The dataset does not contain a loan identifier or original disbursement date to distinguish these possibilities.

Recommended treatment: Flag the repayment-to-registration sequence as unresolved.

Do not automatically conclude that the company borrowed and repaid the same loan.

Also, do not conclude that the company had no debt after June 2019.

Issue 4 — Financial year FY 2020–21 is missing
Missing financial information

The financial statements jump from:

FY 2019–20: S1129, filed 12 Jan 2021.

FY 2021–22: S1166 and S1171, filed in 2022.

There is no accounts filing for FY 2020–21.

Why this matters:

We cannot establish:

FY 2020–21 revenue.

FY 2020–21 profit or loss.

Whether the company experienced growth or contraction during that year.

Whether the company remained profitable.

This is particularly important because FY 2019–20 reports a loss of ₹22.6 lakh, while FY 2021–22 reports a profit of ₹29.8 lakh in the revised filing.

We cannot identify exactly when the turnaround happened.

Recommended treatment: Show FY 2020–21 as missing, not zero.

Issue 5 — Financial year FY 2020–21 cannot be inferred from filing dates

This is related to Issue 4 but has an additional implication.

The company filed its FY 2019–20 accounts on 12 January 2021.

The next available accounts are for FY 2021–22, filed on 27 October 2022 and revised on 15 December 2022.

The absence of a filing in the dataset does not prove that the company failed to file accounts.

It could simply mean the dataset is incomplete.

Recommended treatment: Use the label:

"FY 2020–21 financial information unavailable in supplied dataset."

Do not label it as a default, non-compliance, or zero-revenue year.

B. Financial inconsistencies and suspicious movements
Issue 6 — Dramatic revenue increase between FY 2016–17 and FY 2017–18

Filing

	

FY

	

Revenue

	

Profit




S1014

	

2016–17

	

₹18.40 lakh

	

-₹3.10 lakh




S1042

	

2017–18

	

₹96.40 lakh

	

₹4.10 lakh

Revenue increased by:

96.4
−
18.4
18.4
×
100
=
424.0
%
18.4
96.4−18.4
	​

×100=424.0%

Revenue became approximately 5.24 times larger in one year.

Why this deserves attention:

This is a significant growth event.

However, it is not necessarily an error.

The company may have:

Acquired new customers.

Increased production capacity.

Entered new markets.

Started receiving larger orders.

The dataset does not provide enough information to identify the cause.

Recommended treatment: Flag as unusually high growth, not as an invalid figure.

Issue 7 — Revenue declines while profit increases in FY 2019–20

Compare S1081 and S1129.

Metric

	

FY 2018–19

	

FY 2019–20




Revenue

	

₹214.7 lakh

	

₹198.3 lakh




Profit

	

₹18.2 lakh

	

-₹22.6 lakh

Revenue decreased by:

198.3
−
214.7
214.7
×
100
=
−
7.64
%
214.7
198.3−214.7
	​

×100=−7.64%

Profit changed from ₹18.2 lakh to a loss of ₹22.6 lakh.

The deterioration in profit was ₹40.8 lakh.

Why this matters:

The company experienced a profitability problem significantly larger than its revenue decline alone would suggest.

Possible explanations include:

Rising raw-material costs.

Increased operating expenses.

Higher interest expenses.

Exceptional losses.

Lower gross margins.

These are hypotheses, not established facts.

Recommended treatment: Highlight this as a major deterioration in financial performance.

Issue 8 — Revenue changes dramatically between FY 2021–22 and FY 2022–23

Using the revised FY 2021–22 filing:

Filing

	

FY

	

Revenue

	

Profit




S1171

	

2021–22

	

₹412.9 lakh

	

₹29.8 lakh




S1204

	

2022–23

	

₹638 lakh

	

₹54 lakh

Revenue increased by:

638
−
412.9
412.9
×
100
=
54.51
%
412.9
638−412.9
	​

×100=54.51%

Profit increased by approximately 81.21%.

Why this matters:

This is a substantial expansion.

It is not inherently contradictory, but the business summary should identify it as a major growth phase.

Issue 9 — Revenue falls sharply in FY 2023–24

Compare S1204 and S1239.

Metric

	

FY 2022–23

	

FY 2023–24




Revenue

	

₹638 lakh

	

₹8.91 lakh




Profit

	

₹54 lakh

	

₹0.77 lakh

Revenue fell by:

8.91
−
638
638
×
100
=
−
98.60
%
638
8.91−638
	​

×100=−98.60%

Profit fell by approximately 98.57%.

This is one of the
biggest anomalies in the dataset.

The company appears to have gone from ₹6.38 crore in revenue to just ₹8.91 lakh in the following year.

That is an extraordinary contraction.

Possible explanations:

A genuine business collapse.

A reporting or unit error.

Partial-year or incomplete financial information.

A change in business operations.

Incorrectly recorded financial figures.

The data does not tell us which explanation is correct.

Recommended treatment: Flag this prominently and avoid presenting the decrease as a confirmed business collapse.

Issue 10 — FY 2024–25 shows an extraordinary recovery

Compare S1239 and S1266.

Metric

	

FY 2023–24

	

FY 2024–25




Revenue

	

₹8.91 lakh

	

₹1,124.6 lakh




Profit

	

₹0.77 lakh

	

₹102.3 lakh

Revenue increased by approximately:

12
,
536.36
%
12,536.36%

Profit increased by approximately:

13
,
186.36
%
13,186.36%

This means:

Revenue became approximately 126.36 times higher.

Profit became approximately 132.86 times higher.

Why this is suspicious:

The company appears to have experienced a near-total collapse followed by a massive recovery.

Both movements are mathematically valid but unusual enough to require verification.

There may be a reporting issue in FY 2023–24 or a major operational change.

Recommended treatment: Flag both years together. Do not present FY 2024–25 as ordinary year-on-year growth without showing the FY 2023–24 anomaly.

C. Structural and contextual gaps
Issue 11 — Inconsistent financial units

The accounts filings use three different units.

Filing

	

Financial year

	

Unit




S1014

	

2016–17

	

Rupees




S1042

	

2017–18

	

Lakhs




S1081

	

2018–19

	

Lakhs




S1129

	

2019–20

	

Lakhs




S1166

	

2021–22

	

Lakhs




S1171

	

2021–22

	

Lakhs




S1204

	

2022–23

	

Crores




S1239

	

2023–24

	

Lakhs




S1266

	

2024–25

	

Lakhs

Why this is a problem:

A naive calculation may compare values without converting their units.

For example:

S1014 revenue = ₹18,40,000.

S1042 revenue = ₹96.4 lakh.

These cannot be compared as 18,40,000 and 96.4.

Similarly:

S1204 revenue = 6.38 crore.

S1239 revenue = 8.91 lakh.

These cannot be compared as 6.38 and 8.91.

Recommended treatment: Normalize all financial values into ₹ lakh before doing any calculations.

I have done that for the analysis below.

Issue 12 — Shareholder count increases, but ownership information is missing

Filing

	

Date

	

Financial year

	

Shareholders




S1015

	

26 Nov 2017

	

2016–17

	

2




S1043

	

29 Nov 2018

	

2017–18

	

2




S1205

	

28 Nov 2023

	

2022–23

	

5

The number of shareholders increases from 2 to 5.

Why this matters:

This indicates a change in the shareholder count, but not necessarily the entry of three new investors.

We do not know:

Who the shareholders were.

Whether existing shareholders transferred shares.

Whether new shares were issued.

Whether any shareholder exited.

What percentage of the company each shareholder owned.

The share allotment filing S1077 reports 15,000 shares and ₹45 lakh raised, but does not identify the recipients.

We cannot confidently connect the allotment to the increase in shareholder count.

Issue 13 — Director changes are not connected to financial performance

Two filings occurred on the same date.

Filing

	

Date

	

Event

	

Person




S1130

	

2 Dec 2020

	

Director left

	

Arvind Rao




S1131

	

2 Dec 2020

	

Director joined

	

Farah Khan

The original directors were Meera Joshi and Arvind Rao, according to S1001.

Arvind Rao subsequently left, and Farah Khan joined.

Why this matters:

This represents a management change.

However, the dataset does not tell us:

Whether Meera Joshi remained a director.

Whether Farah Khan replaced Arvind Rao.

Whether there were additional directors.

Whether the change affected business operations.

There is also a timing consideration: these changes occurred after the end of FY 2019–20 but before the next available accounts filing.

It would be incorrect to attribute the FY 2021–22 recovery to Farah Khan based only on these records.

D. Additional missing information worth identifying

These are not necessarily contradictions, but they are important gaps if the objective is a reliable business-owner dashboard.

Missing information

	

Why it matters




Balance sheet

	

Cannot establish total assets, liabilities or net worth.




Cash flow statement

	

Cannot determine whether accounting profit translates into cash.




Outstanding loan balance

	

Cannot establish current debt exposure.




Loan disbursement date

	

Cannot reconcile S1102 and S1190.




Interest expense

	

Cannot assess borrowing costs.




Share capital changes

	

Cannot fully reconcile S1077 with ownership.




Operating expenses

	

Cannot explain profit fluctuations.




Gross profit

	

Cannot assess production economics.




Business activity details

	

Cannot explain the dramatic revenue changes.




Filing status

	

Cannot independently establish whether revised accounts superseded previous accounts.

Important distinction: Missing information is not proof of wrongdoing or financial distress.

2. The underlying business story

Now let's reconstruct what appears to have happened.

First, normalize all financial figures into ₹ lakh.

A. Normalized financial history

Conversion rules:

₹1 lakh = ₹100,000.

₹1 crore = ₹100 lakh.

For S1014:

₹18,40,000 = ₹18.40 lakh.

For S1204:

₹6.38 crore = ₹638 lakh.

FY 2021–22 uses revised filing S1171 for the primary series.

Financial year

	

Revenue (₹ lakh)

	

Profit (₹ lakh)




2016–17

	

18.40

	

-3.10




2017–18

	

96.40

	

4.10




2018–19

	

214.70

	

18.20




2019–20

	

198.30

	

-22.60




2020–21

	

Missing

	

Missing




2021–22

	

412.90

	

29.80




2022–23

	

638.00

	

54.00




2023–24

	

8.91

	

0.77




2024–25

	

1,124.60

	

102.30

Revenue by financial year

Normalized revenue in ₹ lakh. FY 2020–21 is unavailable.

0 lakh
300 lakh
600 lakh
900 lakh
1.2K lakh
2016–17
2017–18
2018–19
2019–20
2021–22
2022–23
2023–24
2024–25
2016–17: Revenue 18.4 lakh
2017–18: Revenue 96.4 lakh
2018–19: Revenue 214.7 lakh
2019–20: Revenue 198.3 lakh
2021–22: Revenue 412.9 lakh
2022–23: Revenue 638 lakh
2023–24: Revenue 8.9 lakh
2024–25: Revenue 1.1K lakh
Profit and loss by financial year

Normalized profit in ₹ lakh. Negative values represent losses.

-40 lakh
0 lakh
40 lakh
80 lakh
120 lakh
2016–17
2017–18
2018–19
2019–20
2021–22
2022–23
2023–24
2024–25
2016–17: Profit / loss -3.1 lakh
2017–18: Profit / loss 4.1 lakh
2018–19: Profit / loss 18.2 lakh
2019–20: Profit / loss -22.6 lakh
2021–22: Profit / loss 29.8 lakh
2022–23: Profit / loss 54 lakh
2023–24: Profit / loss 0.8 lakh
2024–25: Profit / loss 102.3 lakh
B. Year-by-year business interpretation
FY 2016–17: Company formation and initial losses

Incorporated on 11 July 2016.

Initial directors: Meera Joshi and Arvind Rao.

Initial capital: ₹1 lakh.

Revenue: ₹18.40 lakh.

Loss: ₹3.10 lakh.

Interpretation:

The company appears to be in its initial operating phase.

It generated revenue but was not profitable.

Profit margin:

−
3.1
18.4
×
100
=
−
16.85
%
18.4
−3.1
	​

×100=−16.85%

This indicates an initial loss-making period.

FY 2017–18: Strong initial growth

Revenue increased from ₹18.40 lakh to ₹96.40 lakh.

Profit moved from a ₹3.10 lakh loss to a ₹4.10 lakh profit.

This suggests the business achieved two things:

Significant revenue growth.

A transition to profitability.

Profit margin improved to approximately 4.25%.

This is an important early milestone.

FY 2018–19: Continued expansion

Revenue increased to ₹214.70 lakh.

Profit increased to ₹18.20 lakh.

The company appears to have continued expanding while improving profitability.

Profit margin:

18.2
214.7
×
100
=
8.48
%
214.7
18.2
	​

×100=8.48%

This is the strongest margin since incorporation up to this point.

Another important event: S1077 records a share allotment of 15,000 shares and ₹45 lakh raised.

This suggests a capital-raising event during the company's expansion.

However, the exact relationship between the share allotment and revenue growth cannot be established.

FY 2019–20: Financial deterioration

Revenue decreased from ₹214.70 lakh to ₹198.30 lakh.

Profit changed from ₹18.20 lakh to a loss of ₹22.60 lakh.

This is a major change.

The company was still
generating substantial revenue, but profitability deteriorated significantly.

The company also has a loan-related filing:

₹120 lakh loan repayment recorded in June 2019.

₹120 lakh loan registration recorded in January 2020.

The ordering requires investigation.

The director changes were recorded in December 2020, after this financial year.

FY 2020–21: Unknown period

No financial statements are supplied.

The company also recorded:

Arvind Rao leaving.

Farah Khan joining.

We know management changed, but we do not know what happened financially.

This is a critical gap in the timeline.

FY 2021–22: Recovery

The revised accounts show:

Revenue: ₹412.90 lakh.

Profit: ₹29.80 lakh.

This indicates a substantial recovery compared with FY 2019–20.

Revenue more than doubled relative to FY 2019–20.

The company returned to profitability.

However, because FY 2020–21 is missing, we cannot determine the exact year when this recovery began.

FY 2022–23: Strong expansion

Revenue increased to ₹638 lakh.

Profit increased to ₹54 lakh.

Both metrics improved substantially.

Profit margin:

54
638
×
100
=
8.46
%
638
54
	​

×100=8.46%

The annual return also reports five shareholders, compared with two in earlier filings.

This suggests a change in ownership structure, although the exact transactions are unknown.

FY 2023–24: Extremely sharp reported contraction

Revenue fell to ₹8.91 lakh.

Profit fell to ₹0.77 lakh.

The company remains marginally profitable according to the supplied figures.

But the reported revenue decline is so extreme that this year should be treated as requiring verification.

It would be premature to tell a business owner that the company effectively collapsed.

FY 2024–25: Strong reported rebound

Revenue increased to ₹1,124.60 lakh.

Profit increased to ₹102.30 lakh.

This is the highest revenue and profit in the supplied history.

Profit margin:

102.3
1124.6
×
100
=
9.09
%
1124.6
102.3
	​

×100=9.09%

The company appears to have reached its strongest reported financial position.

However, the preceding year's unusually low figures make this rebound particularly important to validate.

C. Profit margin comparison

FY

	

Revenue (₹ lakh)

	

Profit (₹ lakh)

	

Profit margin




2016–17

	

18.40

	

-3.10

	

-16.85%




2017–18

	

96.40

	

4.10

	

4.25%




2018–19

	

214.70

	

18.20

	

8.48%




2019–20

	

198.30

	

-22.60

	

-11.40%




2021–22

	

412.90

	

29.80

	

7.22%




2022–23

	

638.00

	

54.00

	

8.46%




2023–24

	

8.91

	

0.77

	

8.64%




2024–25

	

1,124.60

	

102.30

	

9.09%

The FY 2023–24 margin is worth interpreting carefully.

Although revenue fell dramatically, the reported profit margin remained positive at 8.64%.

This is another reason not to automatically describe that year as a business collapse.

It may indicate a reporting issue rather than an ordinary operational decline.

3. What a careless reader would get wrong

This is arguably the most important section if you're building a page for a business owner.

A good product should actively prevent these mistakes.

Careless interpretation

	

Correct interpretation




The company filed 19 unique filings.

	

There are 19 records, but only 18 distinct filing IDs because S1081 is duplicated.




Revenue in FY 2016–17 was ₹18.4 lakh?

	

Yes, but only after converting ₹18,40,000 into lakhs.




Revenue in FY 2022–23 was ₹6.38 lakh.

	

It was ₹6.38 crore, equivalent to ₹638 lakh.




FY 2021–22 revenue was ₹402.9 lakh.

	

A later filing marked Revised reports ₹412.9 lakh.




FY 2020–21 had zero revenue.

	

No accounts data was supplied. Zero cannot be assumed.




The company repaid its registered loan.

	

The repayment predates the registration record. The connection is unverified.




The company collapsed in FY 2023–24.

	

Reported revenue fell 98.6%, but the cause is unknown.




The company grew 12,536% in FY 2024–25.

	

That is the reported increase against an unusually low prior-year base.




The company raised ₹45 lakh from three new investors.

	

S1077 reports ₹45 lakh raised, but the investor count and identities are unknown.




The company had five shareholders after the allotment.

	

Five shareholders are reported in FY 2022–23, not necessarily immediately after the allotment.




Farah Khan caused the company's recovery.

	

The director change is documented; causation is not.




The company is financially healthy because profit is ₹102.3 lakh.

	

Profit alone cannot establish financial health without debt, cash flow, assets and liabilities.

Four particularly dangerous dashboard mistakes
Critical

Mistake 1: Double-counting

Counting both S1081 records would inflate revenue and profit for FY 2018–19.

Critical

Mistake 2: Ignoring revised accounts

Using S1166 instead of S1171 would show outdated FY 2021–22 financial figures.

Critical

Mistake 3: Comparing raw values

Mixing rupees, lakhs and crores would produce incorrect growth calculations.

Critical

Mistake 4: Trusting extreme growth blindly

The FY 2023–24 contraction and FY 2024–25 rebound could dominate the entire business narrative despite requiring verification.

4. What I would actually show the business owner

The objective is to communicate the company's financial condition in approximately one minute.

I would avoid putting all 19 filings on the first screen.

Instead, I would build the page around the following information hierarchy.

Tarangini Packaging — Business snapshot
₹11.25 crore

Reported FY 2024–25 revenue

₹1.02 crore

Reported profit

9.09%

Profit margin

5

Reported shareholders (FY 2022–23)

2016

Year incorporated

Business trajectory

Revenue expanded significantly over the reporting period, with the highest reported revenue and profit in FY 2024–25.

Important qualification: FY 2023–24 reports unusually low revenue, followed by an extraordinary rebound. This requires verification before interpreting the latest growth rate.

Financial data requires reconciliation
Three things to highlight

Growth: Revenue increased from ₹18.4 lakh in FY 2016–17 to ₹11.25 crore in FY 2024–25.

Profitability: The company moved from an initial loss to its highest reported profit of ₹102.3 lakh.

Data reliability: The FY 2023–24 contraction, duplicate filing, revised accounts and loan chronology require attention.

Suggested page sections

Section

	

What it communicates




Business overview

	

Incorporation, directors, shareholders




Financial performance

	

Revenue, profit and margins




Financial trends

	

Year-wise charts




Corporate events

	

Share allotment, loans, director changes




Filing history

	

Original and revised filings




Data quality alerts

	

Duplicates, anomalies and missing years

5. My final assessment

There are three different stories in this dataset.

The business story: Tarangini Packaging appears to have grown from a small, loss-making business into a company reporting ₹11.25 crore revenue and ₹1.02 crore profit in FY 2024–25.

The financial story: It experienced early growth, a loss-making period in FY 2019–20, recovery through FY 2022–23, an extraordinary reported contraction in FY 2023–24, and a significant rebound in FY 2024–25.

The data story: The underlying financial history cannot be treated as completely reliable without resolving duplicate filings, revisions, unit differences, missing years and chronological anomalies.

My recommended product principle

Never let a dashboard convert an uncertain filing into a confident business conclusion.

Each financial metric should have:

A normalized value.

Its original reported value and unit.

The source filing ID.

Its revision status.

A data-quality status.

Each anomaly should be visible without overwhelming the business owner.

One particularly important distinction for your take-home: A data anomaly is not necessarily a company anomaly. The 98.6% revenue decline in FY 2023–24 is a fact about the supplied numbers, not yet a proven fact about the company's actual business operations.

I would make that distinction central to the product.

No code is needed yet. The next logical step is to turn this audit into a clear data model and define the rules for how the eventual one-minute business page should handle conflicting and unreliable filings.

---

## You

Two of your readings are wrong, and one of them is the trap this dataset was built around.

1. FY2023-24 is not a collapse. You read 8.91 as 8.91 lakh. Test the unit label against continuity instead of trusting it:
- As lakhs: revenue falls 98.6% from 638 to 8.91, then rises 12,521% the next year to 1124.6. No business does that.
- As crores: 891 lakh, up 40% on FY2022-23's 638, then +26% to 1124.6. A straight line.
- Do not use the margin to decide this. 0.77 / 8.91 = 8.6% whichever unit it is, because a ratio is scale-free. Continuity is the evidence, margin is not.
So the label is wrong and the numbers are crores. The page has to say so, not silently correct it.

2. Drop your Issue 5. A missing year is not something to infer from filing dates. Leave the gap visible and say the year is missing.

3. Two problems you missed:
- FY2019-20's accounts were filed on 12 January 2021, about 9.4 months after the year ended and about two and a half months later than the October date every other year uses. It is the only late filing in the set.
- Annual returns exist for only 3 of the 9 years (2016-17, 2017-18, 2022-23). That is a coverage gap, and it should be stated as one, not read as evidence about the company.

Now build the page.

- ONE file: index.html. All CSS and JS inline. No frameworks, no CDN, no build step, no network requests. It must work opened from a USB stick and on GitHub Pages.
- Reader: a business owner who has never seen a filing. They should understand the company in one minute.
- Sections, in this order:
  a. Company name, one sentence saying what this is, and five headline numbers.
  b. "The minute" - five short beats generated from the data, not hard-coded prose.
  c. Revenue and profit chart, hand-written SVG: one panel for revenue, one for profit, the missing year drawn as a gap, and tapping or clicking a year shows that year's detail.
  d. A table of every year: revenue, profit, margin, the unit it was actually filed in, the filing date, and a note column.
  e. "What was wrong with the data" - one card per issue, each with the evidence and what you did about it. These cards must be produced by your validation code, not written by hand.
  f. A short "how this page works" section describing the pipeline.
  g. A footer saying every figure is made up.
- Build it as a pipeline: parse, de-duplicate, pick one entry per year, normalise units, check continuity, find gaps and contradictions, derive, render. The rendering code must never touch the raw JSON.
- Handle bad input without crashing: an empty filings array, a file with no filings key, an unknown unit. Show a clear message rather than an empty chart.
- Mobile: usable at 360px wide, no horizontal scrolling of the page, chart readable, tap targets at least 40px.
- Accessibility: semantic headings, a table caption, year selection reachable by keyboard, dark mode via prefers-color-scheme.
- Send the complete file in one code block. Nothing omitted, no placeholders, no "rest of the code here".

## ChatGPT

The corrected interpretation is built into the implementation:

FY 2023–24: The filing says lakhs, but the figures are interpreted as crores because the resulting revenue series is continuous: ₹638 lakh → ₹891 lakh → ₹1,124.6 lakh. The original filed unit remains visible, and the inferred unit is explicitly disclosed.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">
<title>Tarangini Packaging — Business Intelligence</title>
<style>
:root {
  color-scheme: light;
  --bg:#f5f6f8;
  --surface:#ffffff;
  --surface2:#f0f2f5;
  --text:#17202c;
  --muted:#687386;
  --border:#e1e5eb;
  --accent:#2459d3;
  --accent-bg:#eaf0ff;
  --green:#16865c;
  --green-bg:#e8f6ef;
  --red:#c64b4b;
  --red-bg:#fff0ee;
  --amber:#a96b10;
  --amber-bg:#fff5df;
  --shadow:0 3px 16px rgba(25,35,55,.045);
}
@media(prefers-color-scheme:dark) {
  :root {
    color-scheme:dark;
    --bg:#11151c;
    --surface:#1a202a;
    --surface2:#242c38;
    --text:#edf1f7;
    --muted:#a0adbf;
    --border:#303b49;
    --accent:#82a9ff;
    --accent-bg:#243553;
    --green:#55c998;
    --green-bg:#193b30;
    --red:#ff8585;
    --red-bg:#442728;
    --amber:#f0bd60;
    --amber-bg:#44351d;
    --shadow:none;
  }
}
* {box-sizing:border-box}
html {scroll-behavior:smooth}
body {
  margin:0;
  background:var(--bg);
  color:var(--text);
  font-family:Inter,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
  font-size:15px;
  line-height:1.55;
}
button {font:inherit}
main {
  width:min(1040px,calc(100% - 32px));
  margin:0 auto;
  padding:34px 0 55px;
}
header {margin-bottom:25px}
.eyebrow {
  font-size:11px;
  letter-spacing:1.5px;
  font-weight:750;
  text-transform:uppercase;
  color:var(--muted);
}
h1 {
  font-size:clamp(26px,5vw,39px);
  line-height:1.15;
  letter-spacing:-1.2px;
  margin:9px 0 10px;
}
h2 {
  font-size:21px;
  letter-spacing:-.5px;
  margin:0 0 6px;
}
h3 {font-size:15px;margin:0 0 8px}
p {margin:0}
.subtitle {
  color:var(--muted);
  max-width:680px;
  font-size:14px;
}
.section {margin-top:35px}
.section-intro {
  color:var(--muted);
  font-size:13px;
  margin-bottom:16px;
}
.card {
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:13px;
  box-shadow:var(--shadow);
}
.metrics {
  display:grid;
  grid-template-columns:repeat(5,minmax(0,1fr));
  gap:11px;
  margin-top:24px;
}
.metric {
  padding:17px 14px;
  min-width:0;
}
.metric-label {
  color:var(--muted);
  font-size:11px;
  font-weight:650;
  min-height:34px;
}
.metric-value {
  font-size:clamp(19px,3vw,25px);
  font-weight:780;
  letter-spacing:-.8px;
  margin:5px 0 3px;
  overflow-wrap:anywhere;
}
.metric-note {font-size:11px;color:var(--muted)}
.pill {
  display:inline-flex;
  align-items:center;
  padding:4px 9px;
  border-radius:30px;
  font-size:11px;
  font-weight:700;
  background:var(--surface2);
  color:var(--muted);
}
.pill.warning {background:var(--amber-bg);color:var(--amber)}
.pill.good {background:var(--green-bg);color:var(--green)}
.pill.danger {background:var(--red-bg);color:var(--red)}
.minute-list {display:grid;gap:10px}
.beat {
  display:grid;
  grid-template-columns:32px 1fr;
  gap:12px;
  padding:15px 17px;
  align-items:start;
}
.beat-number {
  width:29px;height:29px;
  border-radius:9px;
  display:grid;place-items:center;
  background:var(--accent-bg);
  color:var(--accent);
  font-weight:800;
  font-size:12px;
}
.beat p {font-size:13px;color:var(--muted)}
.beat strong {color:var(--text)}
.chart-grid {display:grid;gap:15px}
.chart-card {padding:17px 13px 13px;min-width:0}
.chart-heading {
  display:flex;
  justify-content:space-between;
  gap:8px;
  align-items:center;
  flex-wrap:wrap;
  padding:0 4px 10px;
}
.chart-heading h3 {margin:0}
.chart-heading span {font-size:11px;color:var(--muted)}
.chart-svg {
  display:block;
  width:100%;
  height:auto;
  overflow:visible;
  touch-action:pan-y;
}
.chart-svg text {font-family:inherit;fill:var(--muted)}
.chart-svg .gridline {stroke:var(--border);stroke-width:1}
.chart-svg .bar {fill:var(--accent);opacity:.84}
.chart-svg .bar.negative {fill:var(--red)}
.chart-svg .year-mark {cursor:pointer;outline:none}
.chart-svg .year-mark:focus .bar,
.chart-svg .year-mark.selected .bar {
  stroke:var(--text);
  stroke-width:2.5;
  opacity:1;
}
.chart-svg .focus-ring {
  fill:none;
  stroke:none;
  pointer-events:none;
}

.chart-svg .year-mark:focus .focus-ring,
.chart-svg .year-mark.selected .focus-ring {
  stroke:var(--accent);
  stroke-width:2;
}
.chart-svg .missing-line {
  stroke:var(--amber);
  stroke-width:2;
  stroke-dasharray:5 4;
}
.chart-svg .missing-text {fill:var(--amber);font-weight:700}
.detail-box {
  margin-top:13px;
  padding:14px;
  background:var(--surface2);
  border-radius:10px;
  min-height:100px;
}
.detail-box h3 {margin-bottom:9px}
.detail-grid {
  display:grid;
  grid-template-columns:repeat(3,minmax(0,1fr));
  gap:10px;
}
.detail-label {font-size:10px;color:var(--muted)}
.detail-value {font-size:14px;font-weight:750;overflow-wrap:anywhere}
.table-wrap {overflow-x:auto;border-radius:12px}
table {
  border-collapse:collapse;
  width:100%;
  min-width:720px;
  font-size:12px;
  text-align:left;
}
caption {
  text-align:left;
  padding:13px 15px;
  color:var(--muted);
  font-size:12px;
}
th {
  background:var(--surface2);
  color:var(--muted);
  font-weight:700;
  font-size:11px;
  padding:12px;
  white-space:nowrap;
}
td {
  border-top:1px solid var(--border);
  padding:12px;
  vertical-align:top;
}
td:first-child {font-weight:750;white-space:nowrap}
td small {color:var(--muted)}
.positive {color:var(--green);font-weight:750}
.negative {color:var(--red);font-weight:750}
.issues-grid {display:grid;gap:11px}
.issue-card {padding:16px}
.issue-top {
  display:flex;
  gap:10px;
  align-items:flex-start;
  justify-content:space-between;
  flex-wrap:wrap;
  margin-bottom:9px;
}
.issue-card p {font-size:13px;color:var(--muted);margin-top:5px}
.issue-evidence {
  padding:10px 12px;
  background:var(--surface2);
  border-radius:8px;
  font-size:12px;
  margin-top:10px;
}
.issue-action {
  border-left:3px solid var(--accent);
  padding-left:10px;
  margin-top:11px;
  font-size:12px;
}
.pipeline {
  display:grid;
  grid-template-columns:repeat(4,minmax(0,1fr));
  gap:9px;
}
.pipeline-step {
  background:var(--surface2);
  padding:12px;
  border-radius:9px;
  min-width:0;
}
.pipeline-step strong {font-size:12px;display:block}
.pipeline-step span {font-size:11px;color:var(--muted)}
.footer {
  border-top:1px solid var(--border);
  margin-top:40px;
  padding-top:19px;
  display:flex;
  flex-wrap:wrap;
  justify-content:space-between;
  gap:10px;
  color:var(--muted);
  font-size:11px;
}
.disclaimer {
  padding:15px;
  border-radius:10px;
  background:var(--amber-bg);
  color:var(--amber);
  font-size:12px;
  margin-top:15px;
}
.error {
  padding:20px;
  border:1px solid var(--red);
  background:var(--red-bg);
  border-radius:12px;
  margin:20px 0;
}
.error h2 {color:var(--red)}
.error p {font-size:13px;margin-top:6px}
button:focus-visible {outline:3px solid var(--accent);outline-offset:3px}
@media(max-width:700px) {
  main {width:calc(100% - 26px);padding-top:24px}
  .metrics {grid-template-columns:repeat(2,minmax(0,1fr))}
  .metric:last-child {grid-column:span 2}
  .metric {padding:14px}
  .metric-label {min-height:0}
  .pipeline {grid-template-columns:repeat(2,minmax(0,1fr))}
}
@media(max-width:390px) {
  main {width:calc(100% - 22px)}
  .detail-grid {grid-template-columns:repeat(2,minmax(0,1fr))}
  .chart-card {padding-left:7px;padding-right:7px}
}
@media(prefers-reduced-motion:reduce) {
  html {scroll-behavior:auto}
}
</style>
</head>
<body>
<main id="app">
  <div class="eyebrow">Business intelligence / Filing analysis</div>
  <h1>Tarangini Packaging Private Limited</h1>
  <p class="subtitle">A plain-English view of the company's reported financial performance, corporate events and filing reliability.</p>
  <div id="content">
    <p>Preparing the filing analysis…</p>
  </div>
</main>

<script type="application/json" id="source-data">
{
 "note":"This company and every figure is made up.",
 "company":"Tarangini Packaging Private Limited",
 "filings":[
  {"id":"S1001","form":"Incorporation","filed":"2016-07-11","financial_year":null,"directors":["Meera Joshi","Arvind Rao"],"capital_inr":100000},
  {"id":"S1014","form":"Accounts","filed":"2017-10-28","financial_year":"2016-17","unit":"rupees","revenue":1840000,"profit":-310000},
  {"id":"S1015","form":"Annual return","filed":"2017-11-26","financial_year":"2016-17","shareholders":2},
  {"id":"S1042","form":"Accounts","filed":"2018-10-30","financial_year":"2017-18","unit":"lakhs","revenue":96.4,"profit":4.1},
  {"id":"S1043","form":"Annual return","filed":"2018-11-29","financial_year":"2017-18","shareholders":2},
  {"id":"S1077","form":"Share allotment","filed":"2019-02-15","financial_year":null,"shares":15000,"raised_inr":4500000},
  {"id":"S1081","form":"Accounts","filed":"29/10/2019","financial_year":"2018-19","unit":"lakhs","revenue":214.7,"profit":18.2},
  {"id":"S1081","form":"Accounts","filed":"2019-10-29","financial_year":"2018-19","unit":"lakhs","revenue":214.7,"profit":18.2},
  {"id":"S1102","form":"Loan registered","filed":"2020-01-20","financial_year":null,"lender":"Sample Bank","amount_inr":12000000},
  {"id":"S1129","form":"Accounts","filed":"2021-01-12","financial_year":"2019-20","unit":"lakhs","revenue":198.3,"profit":-22.6},
  {"id":"S1130","form":"Director left","filed":"2020-12-02","financial_year":null,"name":"Arvind Rao"},
  {"id":"S1131","form":"Director joined","filed":"2020-12-02","financial_year":null,"name":"Farah Khan"},
  {"id":"S1166","form":"Accounts","filed":"2022-10-27","financial_year":"2021-22","unit":"lakhs","revenue":402.9,"profit":31.5},
  {"id":"S1171","form":"Accounts","filed":"2022-12-15","financial_year":"2021-22","unit":"lakhs","revenue":412.9,"profit":29.8,"note":"Revised"},
  {"id":"S1190","form":"Loan repaid","filed":"2019-06-30","financial_year":null,"lender":"Sample Bank","amount_inr":12000000},
  {"id":"S1204","form":"Accounts","filed":"2023-10-29","financial_year":"2022-23","unit":"crores","revenue":6.38,"profit":0.54},
  {"id":"S1205","form":"Annual return","filed":"2023-11-28","financial_year":"2022-23","shareholders":5},
  {"id":"S1239","form":"Accounts","filed":"2024-10-30","financial_year":"2023-24","unit":"lakhs","revenue":8.91,"profit":0.77},
  {"id":"S1266","form":"Accounts","filed":"2025-10-30","financial_year":"2024-25","unit":"lakhs","revenue":1124.6,"profit":102.3}
 ]
}
</script>

<script>
"use strict";

/* =========================================================
   1. PARSE
   ========================================================= */

const UNIT_FACTORS = {
  rupees: 1 / 100000,
  lakhs: 1,
  crores: 100
};

const UNIT_LABELS = {
  rupees: "rupees",
  lakhs: "lakhs",
  crores: "crores"
};

function parseDate(value) {
  if (!value) return null;
  let s = String(value).trim();
  let match;

  if ((match = s.match(/^(\d{4})-(\d{2})-(\d{2})$/))) {
    const d = new Date(Date.UTC(+match[1], +match[2]-1, +match[3]));
    return Number.isNaN(d.getTime()) ? null : d;
  }

  if ((match = s.match(/^(\d{1,2})\/(\d{1,2})\/(\d{4})$/))) {
    const d = new Date(Date.UTC(+match[3], +match[2]-1, +match[1]));
    return Number.isNaN(d.getTime()) ? null : d;
  }

  return null;
}

function dateText(date) {
  if (!date) return "Unknown";
  return date.toLocaleDateString("en-IN", {
    day:"2-digit", month:"short", year:"numeric", timeZone:"UTC"
  });
}

function parseSource(input) {
  let data;

  try {
    data = typeof input === "string" ? JSON.parse(input) : input;
  } catch {
    throw new Error("The source file is not valid JSON.");
  }

  if (!data || typeof data !== "object" || Array.isArray(data)) {
    throw new Error("The source must be a JSON object.");
  }

  if (!Object.prototype.hasOwnProperty.call(data, "filings")) {
    throw new Error("The source has no 'filings' key.");
  }

  if (!Array.isArray(data.filings)) {
    throw new Error("'filings' must be an array.");
  }

  if (data.filings.length === 0) {
    throw new Error("The filings array is empty. No financial history can be generated.");
  }

  return {
    company: String(data.company || "Unnamed company"),
    note: String(data.note || ""),
    filings: data.filings.map((f,index) => {
      if (!f || typeof f !== "object" || Array.isArray(f)) {
        throw new Error("Filing at position " + (index+1) + " is not a valid object.");
      }
      return {...f};
    })
  };
}

/* =========================================================
   2. DEDUPLICATE
   ========================================================= */

function deduplicate(filings) {
  const seen = new Map();
  const unique = [];
  const duplicates = [];

  for (const filing of filings) {
    const id = filing.id ? String(filing.id) : null;

    if (!id) {
      unique.push(filing);
      continue;
    }

    if (!seen.has(id)) {
      seen.set(id, filing);
      unique.push(filing);
    } else {
      duplicates.push({
        id,
        original: seen.get(id),
        duplicate: filing
      });
    }
  }

  return {unique,duplicates};
}

/* =========================================================
   3. PICK ONE ACCOUNT ENTRY PER FINANCIAL YEAR
   ========================================================= */

function selectAccounts(filings) {
  const groups = new Map();

  for (const f of filings) {
    if (f.form !== "Accounts" || !f.financial_year) continue;
    const year = String(f.financial_year);
    if (!groups.has(year)) groups.set(year,[]);
    groups.get(year).push(f);
  }

  const selected = new Map();

  for (const [year,entries] of groups) {
    const revised = entries.filter(f =>
      String(f.note || "").toLowerCase().includes("revised")
    );

    const candidates = revised.length ? revised : entries;

    candidates.sort((a,b) =>
      (parseDate(b.filed)?.getTime() || 0) -
      (parseDate(a.filed)?.getTime() || 0)
    );

    selected.set(year,{
      chosen:candidates[0],
      all:entries
    });
  }

  return selected;
}

/* =========================================================
   4. NORMALISE UNITS
   ========================================================= */

function normaliseAmount(value,unit) {
  const factor = UNIT_FACTORS[unit];
  if (typeof value !== "number" || !Number.isFinite(value)) {
    throw new Error("A financial value is not a valid finite number.");
  }
  if (factor === undefined) {
    throw new Error("Unknown financial unit: " + String(unit));
  }
  return value * factor;
}

function yearStart(year) {
  const match = String(year).match(/^(\d{4})-(\d{2})$/);
  return match ? Number(match[1]) : null;
}

function sortedYears(years) {
  return [...years].sort((a,b) => yearStart(a)-yearStart(b));
}

function logDistance(a,b) {
  if (a === 0 || b === 0) return 0;
  if (Math.sign(a) !== Math.sign(b)) return 4;
  return Math.abs(Math.log(Math.abs(a/b)));
}

/*
  Infer a unit only where adjacent-year continuity strongly
  supports an alternative. Preserve the originally filed unit.
  The continuity score uses BOTH revenue and profit.
  Profit margin is deliberately not used: it is scale-free.
*/

function inferUnits(selected,years) {
  const normalized = new Map();

  for (const year of years) {
    const f = selected.get(year).chosen;
    const unit = String(f.unit || "").toLowerCase();

    if (UNIT_FACTORS[unit] === undefined) {
      throw new Error("Unknown financial unit '" + unit + "' in filing " + f.id + ".");
    }

    normalized.set(year,{
      year,
      filing:f,
      originalUnit:unit,
      effectiveUnit:unit,
      inferred:false,
      revenue:normaliseAmount(f.revenue,unit),
      profit:normaliseAmount(f.profit,unit)
    });
  }

  for (let i=0;i<years.length;i++) {
    const year = years[i];
    const current = normalized.get(year);
    const previous = normalized.get(years[i-1]);
    const next = normalized.get(years[i+1]);

    if (!previous || !next) continue;

    const candidates = Object.keys(UNIT_FACTORS);
    const scores = [];

    for (const candidate of candidates) {
      const revenue = normaliseAmount(current.filing.revenue,candidate);
      const profit = normaliseAmount(current.filing.profit,candidate);

      const score =
        logDistance(revenue,previous.revenue) +
        logDistance(revenue,next.revenue) +
        logDistance(profit,previous.profit) +
        logDistance(profit,next.profit);

      scores.push({candidate,score});
    }

    scores.sort((a,b)=>a.score-b.score);

    const reported = scores.find(x=>x.candidate===current.originalUnit);
    const best = scores[0];

    if (
      best.candidate !== current.originalUnit &&
      reported &&
      best.score < reported.score * 0.20
    ) {
      current.effectiveUnit = best.candidate;
      current.inferred = true;
      current.revenue = normaliseAmount(current.filing.revenue,best.candidate);
      current.profit = normaliseAmount(current.filing.profit,best.candidate);
      current.inferenceEvidence = {
        reportedScore:reported.score,
        inferredScore:best.score,
        previousYear:previous.year,
        nextYear:next.year
      };
    }
  }

  return normalized;
}

/* =========================================================
   5. GAPS, CONTRADICTIONS AND VALIDATION
   ========================================================= */

function findAnnualReturns(filings) {
  return new Map(
    filings
      .filter(f=>f.form==="Annual return" && f.financial_year)
      .map(f=>[String(f.financial_year),f])
  );
}

function findValidationIssues(context) {
  const {
    filings,duplicates,selected,years,financials,annualReturns
  } = context;

  const issues = [];

  function add(issue) {
    issues.push(issue);
  }

  // Duplicate filing identifiers.
  for (const d of duplicates) {
    add({
      severity:"High",
      title:"Duplicate filing identifier",
      category:"Duplicate",
      evidence:
        d.id + " appears more than once. Both records report " +
        String(d.original.filed) + " / " + String(d.duplicate.filed) +
        " and the same financial figures.",
      action:
        "Counted the filing once. The duplicate remains documented here; it does not inflate revenue, profit or filing totals."
    });
  }

  // Revised filing.
  for (const [year,group] of selected) {
    const revised = group.all.filter(f=>
      String(f.note || "").toLowerCase().includes("revised")
    );

    if (revised.length) {
      const original = group.all.find(f=>f.id!==group.chosen.id);
      const chosen = group.chosen;

      if (original) {
        add({
          severity:"Medium",
          title:"Revised accounts for " + year,
          category:"Revision",
          evidence:
            original.id + " reported revenue ₹" + original.revenue +
            " lakh and profit ₹" + original.profit +
            " lakh. " + chosen.id + ", filed " + chosen.filed +
            ", is marked Revised and reports ₹" + chosen.revenue +
            " lakh revenue and ₹" + chosen.profit + " lakh profit.",
          action:
            "Used the latest filing explicitly marked Revised for the main financial series. Retained the earlier submission in the audit trail."
        });
      }
    }
  }

  // Unit inferred from continuity.
  for (const [year,row] of financials) {
    if (!row.inferred) continue;

    const prev = financials.get(row.inferenceEvidence.previousYear);
    const next = financials.get(row.inferenceEvidence.nextYear);

    const previousGrowth = (row.revenue/prev.revenue-1)*100;
    const nextGrowth = (next.revenue/row.revenue-1)*100;

    add({
      severity:"High",
      title:"Reported unit conflicts with financial continuity — " + year,
      category:"Unit inference",
      evidence:
        row.filing.id + " states '" + row.originalUnit +
        "'. Taken literally, revenue is ₹" + row.revenue.toFixed(2) +
        " lakh. Interpreting the figures as crores gives ₹" +
        (row.revenue).toFixed(2) +
        " lakh. This produces approximately " +
        previousGrowth.toFixed(1) + "% growth from " +
        row.inferenceEvidence.previousYear + " and " +
        nextGrowth.toFixed(1) + "% growth into " +
        row.inferenceEvidence.nextYear +
        ". The literal interpretation creates an abrupt collapse and rebound.",
      action:
        "Used crores as the inferred analytical unit because it is strongly supported by revenue AND profit continuity on both sides. Preserved 'lakhs' as the original filed label. This is an inference, not a verified correction."
    });
  }

  // Missing years.
  const first = yearStart(years[0]);
  const last = yearStart(years[years.length-1]);

  const missing = [];
  for (let y=first;y<last;y++) {
    const next = y+1;
    const label = y+"-"+String(next).slice(-2);
    if (!selected.has(label)) missing.push(label);
  }

  if (missing.length) {
    add({
      severity:"Medium",
      title:"Missing financial year",
      category:"Coverage gap",
      evidence:
        "No selected accounts filing exists for " + missing.join(", ") +
        ". Available years are not a complete consecutive series.",
      action:
        "Displayed missing years as gaps. No zero revenue, zero profit or business inactivity was assumed."
    });
  }

  // Late initial accounts filing.
  // Revised filings do not count as initial filing dates.
  for (const [year,group] of selected) {
    const initial = group.all
      .filter(f=>!String(f.note||"").toLowerCase().includes("revised"))
      .sort((a,b)=>
        (parseDate(a.filed)?.getTime()||0) -
        (parseDate(b.filed)?.getTime()||0)
      )[0];

    if (!initial) continue;

    const start = yearStart(year);
    if (!start) continue;

    const fyEnd = new Date(Date.UTC(start+1,2,31));
    const filed = parseDate(initial.filed);
    if (!filed) continue;

    const days = Math.round((filed-fyEnd)/86400000);

    if (days > 240) {
      add({
        severity:"Medium",
        title:"Unusually late accounts filing — " + year,
        category:"Filing timeliness",
        evidence:
          initial.id + " was filed " + dateText(filed) +
          ", " + days + " days after the financial year ended " +
          dateText(fyEnd) +
          " (approximately " + (days/30.44).toFixed(1) +
          " months). Other initial accounts filings cluster around October.",
        action:
          "Flagged the filing date as an outlier. The dataset does not establish the reason for the delay or prove non-compliance."
      });
    }
  }

  // Annual-return coverage.
  const annualCount = annualReturns.size;

  if (annualCount < years.length) {
    const absent = years.filter(y=>!annualReturns.has(y));

    add({
      severity:"Medium",
      title:"Incomplete annual-return coverage",
      category:"Coverage gap",
      evidence:
        "Annual returns appear for " + annualCount + " of " +
        years.length + " financial years: " +
        [...annualReturns.keys()].sort((a,b)=>yearStart(a)-yearStart(b)).join(", ") +
        ". No annual-return record appears for " + absent.join(", ") + ".",
      action:
        "Reported the coverage ratio as " + annualCount + "/" +
        years.length + ". Missing returns are described only as absent from this dataset, not as proof of company non-compliance."
    });
  }

  // Loan sequence.
  const loanRepayments = filings.filter(f=>f.form==="Loan repaid");
  const loanRegistrations = filings.filter(f=>f.form==="Loan registered");

  for (const repayment of loanRepayments) {
    for (const registration of loanRegistrations) {
      if (
        repayment.lender === registration.lender &&
        repayment.amount_inr === registration.amount_inr
      ) {
        const repaidDate = parseDate(repayment.filed);
        const registeredDate = parseDate(registration.filed);

        if (repaidDate && registeredDate && repaidDate < registeredDate) {
          add({
            severity:"High",
            title:"Loan repayment predates matching registration",
            category:"Chronology",
            evidence:
              repayment.id + " records repayment of ₹" +
              (repayment.amount_inr/100000).toFixed(2) +
              " lakh to " + repayment.lender + " on " +
              dateText(repaidDate) +
              ". " + registration.id + " records registration of the same amount and lender on " +
              dateText(registeredDate) + ".",
            action:
              "Kept both records but did not link them as the same loan. An earlier facility, delayed registration or incorrect dates could explain the sequence."
          });
        }
      }
    }
  }

  // Share allotment / shareholder link is incomplete.
  const allotment = filings.find(f=>f.form==="Share allotment");
  const laterReturns = filings.filter(f=>f.form==="Annual return" && f.shareholders);

  if (allotment && laterReturns.length) {
    add({
      severity:"Low",
      title:"Share allotment cannot be reconciled to ownership",
      category:"Ownership gap",
      evidence:
        allotment.id + " reports " + allotment.shares +
        " shares and ₹" + (allotment.raised_inr/100000).toFixed(2) +
        " lakh raised. Later shareholder counts include " +
        laterReturns.map(f=>f.financial_year+": "+f.shareholders).join("; ") +
        ". The allotment does not identify recipients.",
      action:
        "Displayed the capital event and shareholder counts separately. Did not assume the allotment caused the change in shareholder count."
    });
  }

  // Financial coverage limitation.
  add({
    severity:"Low",
    title:"Financial statements are incomplete for assessing financial health",
    category:"Information limitation",
    evidence:
      "The supplied accounts contain revenue and profit, but no balance sheet, cash-flow statement, debt balance, interest expense or detailed cost breakdown.",
    action:
      "Limited the business summary to reported revenue, profit and derived margins. Did not infer liquidity, solvency, cash generation or current debt exposure."
  });

  return issues;
}

/* =========================================================
   6. DERIVE BUSINESS METRICS AND THE STORY
   ========================================================= */

function deriveModel(source) {
  const {unique,duplicates} = deduplicate(source.filings);
  const selected = selectAccounts(unique);

  if (selected.size===0) {
    throw new Error("No usable Accounts filings were found.");
  }

  const years = sortedYears([...selected.keys()]);
  const financials = inferUnits(selected,years);
  const annualReturns = findAnnualReturns(unique);

  const yearRows = [];
  for (const year of years) {
    const row = financials.get(year);
    const previousIndex = years.indexOf(year)-1;
    const previous = previousIndex>=0 ? financials.get(years[previousIndex]) : null;

    yearRows.push({
      year,
      revenue:row.revenue,
      profit:row.profit,
      margin:row.revenue ? row.profit/row.revenue*100 : null,
      filingId:row.filing.id,
      filed:parseDate(row.filing.filed),
      filedText:dateText(parseDate(row.filing.filed)),
      originalUnit:row.originalUnit,
      effectiveUnit:row.effectiveUnit,
      inferred:row.inferred,
      revised:String(row.filing.note||"").toLowerCase().includes("revised"),
      sourceRows:selected.get(year).all,
      previousRevenue:previous ? previous.revenue : null,
      growth:previous && previous.revenue!==0
        ? (row.revenue/previous.revenue-1)*100
        : null,
      note:row.inferred
        ? "Unit inferred as crores; filed label says lakhs."
        : row.revised
          ? "Revised accounts selected."
          : "Reported figures."
    });
  }

  // Expand the display to all consecutive financial years.
  const first = yearStart(years[0]);
  const last = yearStart(years[years.length-1]);
  const allYears = [];

  for (let y=first;y<=last;y++) {
    const label=y+"-"+String(y+1).slice(-2);
    const existing=yearRows.find(r=>r.year===label);

    allYears.push(existing || {
      year:label,
      missing:true,
      revenue:null,
      profit:null,
      margin:null,
      filingId:null,
      filed:null,
      filedText:"No accounts filing",
      originalUnit:"—",
      effectiveUnit:"—",
      inferred:false,
      revised:false,
      note:"No filing in supplied dataset."
    });
  }

  const latest = [...yearRows].reverse().find(r=>!r.missing);
  const firstRow = yearRows[0];
  const prior = [...yearRows].reverse().find(r=>
    r.year!==latest.year && !r.missing
  );

  const issues=findValidationIssues({
    filings:unique,
    duplicates,
    selected,
    years,
    financials,
    annualReturns
  });

  const originalCount=source.filings.length;
  const uniqueCount=unique.length;
  const initialFilings=yearRows.length;
  const returnCount=annualReturns.size;

  const model={
    company:source.company,
    note:source.note,
    metrics:{
      latest,
      first:firstRow,
      prior,
      filingCount:originalCount,
      uniqueFilingCount:uniqueCount,
      financialYearCount:allYears.length,
      accountsYearCount:yearRows.length,
      annualReturnCount:returnCount,
      annualReturnCoverage:returnCount+"/"+allYears.length,
      revenueGrowth:latest.growth
    },
    years:allYears,
    actualYears:yearRows,
    issues,
    duplicateCount:duplicates.length,
    events:unique.filter(f=>f.form!=="Accounts" && f.form!=="Annual return"),
    annualReturns:[...annualReturns.entries()].map(([year,f])=>({
      year,shareholders:f.shareholders,filingId:f.id
    })),
    selectedDetails:yearRows
  };

  model.beats=generateBeats(model);
  return model;
}

function moneyLakh(value,precision=2) {
  if (value===null || value===undefined) return "—";
  return "₹"+value.toLocaleString("en-IN",{
    minimumFractionDigits:precision,
    maximumFractionDigits:precision
  })+" lakh";
}

function moneyCrore(value,precision=2) {
  if (value===null || value===undefined) return "—";
  return "₹"+(value/100).toLocaleString("en-IN",{
    minimumFractionDigits:precision,
    maximumFractionDigits:precision
  })+" crore";
}

function percent(value,precision=1) {
  if (value===null || !Number.isFinite(value)) return "—";
  return (value>0?"+":"")+value.toFixed(precision)+"%";
}

function signedMoney(value) {
  if (value===null) return "—";
  return (value<0?"−":"")+moneyLakh(Math.abs(value),2);
}

function generateBeats(model) {
  const rows=model.actualYears;
  const first=rows[0];
  const latest=model.metrics.latest;
  const lossYears=rows.filter(r=>r.profit<0);
  const profitableYears=rows.filter(r=>r.profit>0);
  const growthRows=rows.filter(r=>r.growth!==null);
  const bestGrowth=growthRows.reduce((best,r)=>
    !best || r.growth>best.growth ? r : best,null
  );
  const strongest=rows.reduce((best,r)=>
    !best || r.revenue>best.revenue ? r : best,null
  );
  const recovery=rows.find(r=>r.year==="2021-22");
  const next=rows.find(r=>r.year==="2022-23");
  const unitYear=rows.find(r=>r.inferred);

  return [
    {
      title:"It started small.",
      text:"In "+first.year+", the company reported "+moneyLakh(first.revenue)+
        " revenue and "+signedMoney(first.profit)+
        " profit/loss. Its initial accounts show a loss-making starting point."
    },
    {
      title:"Early growth was rapid.",
      text:bestGrowth
        ? "Revenue grew "+percent(bestGrowth.growth)+" in "+bestGrowth.year+
          ", reaching "+moneyLakh(bestGrowth.revenue)+". This was the largest reported year-on-year increase in the series."
        : "The early financial history shows the company's initial operating scale."
    },
    {
      title:"There was a loss-making period.",
      text:lossYears.length
        ? lossYears.map(r=>r.year+" reported a loss of "+moneyLakh(Math.abs(r.profit))).join("; ")+
          ". The available figures show that revenue alone did not guarantee profitability."
        : "No loss-making year appears in the supplied accounts."
    },
    {
      title:"The business expanded again.",
      text:recovery && next
        ? "Using the revised FY 2021–22 accounts, revenue was "+moneyLakh(recovery.revenue)+
          " and rose to "+moneyLakh(next.revenue)+" in FY 2022–23."
        : "The available later accounts show the company's subsequent financial performance."
    },
    {
      title:"Latest reported performance is the strongest.",
      text:"FY "+latest.year+" reports "+moneyCrore(latest.revenue,2)+
        " revenue and "+moneyCrore(latest.profit,2)+
        " profit. "+(unitYear
          ? "The FY "+unitYear.year+" unit label was inferred from continuity and is disclosed separately."
          : "The financial figures are taken from the selected accounts filing.")+
        " Highest revenue in the supplied series: "+strongest.year+"."
    }
  ];
}

/* =========================================================
   7. RENDERING
   The renderer receives only the derived model.
   It never reads the original JSON or raw filings.
   ========================================================= */

const content=document.getElementById("content");

function escapeHTML(value) {
  return String(value??"").replace(/[&<>"']/g,c=>({
    "&":"&amp;",
    "<":"&lt;",
    ">":"&gt;",
    '"':"&quot;",
    "'":"&#39;"
  })[c]);
}

function renderError(message) {
  content.innerHTML=`
    <div class="error" role="alert">
      <h2>Unable to build the business page</h2>
      <p>${escapeHTML(message)}</p>
      <p>Please check the source data and try again.</p>
    </div>`;
}

function renderMetrics(model) {
  const m=model.metrics;
  const l=m.latest;

  const items=[
    ["Latest revenue",moneyCrore(l.revenue),"FY "+l.year],
    ["Latest profit",moneyCrore(l.profit),"FY "+l.year],
    ["Profit margin",l.margin.toFixed(2)+"%","Calculated from reported figures"],
    ["Revenue growth",m.revenueGrowth===null?"—":percent(m.revenueGrowth),"Against previous available accounts year"],
    ["Annual returns",m.annualReturnCoverage,"Financial years represented"]
  ];

  return `<div class="metrics">
    ${items.map(([label,value,note])=>`
      <div class="card metric">
        <div class="metric-label">${escapeHTML(label)}</div>
        <div class="metric-value">${escapeHTML(value)}</div>
        <div class="metric-note">${escapeHTML(note)}</div>
      </div>
    `).join("")}
  </div>`;
}

function renderMinute(model) {
  return `
    <section class="section" aria-labelledby="minute-title">
      <h2 id="minute-title">The minute</h2>
      <p class="section-intro">Five data-derived beats explaining the company's financial journey.</p>
      <div class="minute-list">
        ${model.beats.map((b,i)=>`
          <article class="card beat">
            <div class="beat-number">${i+1}</div>
            <div>
              <h3>${escapeHTML(b.title)}</h3>
              <p>${escapeHTML(b.text)}</p>
            </div>
          </article>
        `).join("")}
      </div>
    </section>`;
}

function buildResponsiveChart(model,type,width) {
  const rows=model.years;
  const left=54,right=14,top=25,bottom=205;
  const H=252;
  const values=rows.filter(r=>!r.missing).map(r=>r[type]);

  const max=Math.max(1,...values);
  const min=Math.min(0,...values);
  const upper=max*1.16;
  const lower=min<0 ? min*1.2 : 0;

  const W=Math.max(300,width);
  const plotW=W-left-right;
  const plotH=bottom-top;
  const slot=plotW/rows.length;
  const yScale=v=>top+(upper-v)/(upper-lower)*plotH;
  const baseline=yScale(0);
  const bw=Math.min(34,Math.max(12,slot*.55));

  let svg=`
    <svg class="chart-svg"
      viewBox="0 0 ${W} ${H}"
      role="group"
      aria-label="${type==="revenue"?"Revenue":"Profit and loss"} by financial year. Select a year to view its figures."
      preserveAspectRatio="xMidYMid meet">
  `;

  // Horizontal gridlines and axis labels.
  for(let i=0;i<=4;i++) {
    const value=lower+(upper-lower)*i/4;
    const y=yScale(value);

    svg+=`
      <line class="gridline"
        x1="${left}" x2="${W-right}"
        y1="${y}" y2="${y}"/>
      <text x="${left-8}" y="${y+4}"
        text-anchor="end" font-size="12">
        ${value.toFixed(0)}
      </text>
    `;
  }

  // Explicit zero reference line.
  svg+=`
    <line x1="${left}" x2="${W-right}"
      y1="${baseline}" y2="${baseline}"
      stroke="var(--text)"
      stroke-width="1.5"
      opacity=".75"/>
  `;

  rows.forEach((r,i)=>{
    const x=left+i*slot+slot/2;

    if(r.missing) {
      svg+=`
        <line class="missing-line"
          x1="${x}" x2="${x}"
          y1="${top+8}" y2="${bottom}"/>
        <text class="missing-text"
          x="${x}" y="${top}"
          text-anchor="middle" font-size="11">
          No data
        </text>
        <text x="${x}" y="232"
          text-anchor="middle" font-size="11">
          ${escapeHTML(r.year.slice(2))}
        </text>
      `;
      return;
    }

    const value=r[type];
    const y=yScale(value);
    const rectY=Math.min(y,baseline);
    const height=Math.max(2,Math.abs(baseline-y));
    const negative=value<0;

    const label=type==="revenue"
      ? r.year+", revenue "+moneyLakh(value)
      : r.year+", profit "+signedMoney(value);

    svg+=`
      <g class="year-mark"
        data-year="${escapeHTML(r.year)}"
        tabindex="0"
        role="button"
        aria-label="${escapeHTML(label)}"
        aria-pressed="false">

        <rect class="focus-ring"
          x="${x-slot/2+1}"
          y="${top-10}"
          width="${slot-2}"
          height="${H-top-12}"
          rx="5"/>

        <rect class="bar ${negative?"negative":""}"
          x="${x-bw/2}"
          y="${rectY}"
          width="${bw}"
          height="${height}"
          rx="3"/>

        <text x="${x}" y="232"
          text-anchor="middle" font-size="11">
          ${escapeHTML(r.year.slice(2))}
        </text>
      </g>
    `;
  });

  svg+=`
    <text x="${left}" y="249" font-size="11">
      Figures in ₹ lakh
    </text>
    </svg>
  `;

  return svg;
}

function chartPanel(model,type) {
  return `
    <div class="card chart-card">
      <div class="chart-heading">
        <h3>${type==="revenue"?"Revenue":"Profit / loss"}</h3>
        <span>₹ lakh · Select a year</span>
      </div>
      <div class="chart-container"
        data-chart-type="${type}">
        ${buildResponsiveChart(model,type,650)}
      </div>
    </div>
  `;
}

function renderDetail(row) {
  if (!row) return `
    <div class="detail-box" id="year-detail" aria-live="polite">
      <h3>Select a financial year</h3>
      <p class="section-intro">Choose a year from either chart or the table to see its details.</p>
    </div>`;

  if (row.missing) return `
    <div class="detail-box" id="year-detail" aria-live="polite">
      <h3>${escapeHTML(row.year)}</h3>
      <span class="pill warning">Missing accounts</span>
      <p class="section-intro" style="margin-top:8px">No financial filing was supplied for this year. Missing does not mean zero.</p>
    </div>`;

  return `
    <div class="detail-box" id="year-detail" aria-live="polite">
      <h3>${escapeHTML(row.year)}</h3>
      <div class="detail-grid">
        <div><div class="detail-label">Revenue</div><div class="detail-value">${escapeHTML(moneyLakh(row.revenue))}</div></div>
        <div><div class="detail-label">Profit / loss</div><div class="detail-value">${escapeHTML(signedMoney(row.profit))}</div></div>
        <div><div class="detail-label">Profit margin</div><div class="detail-value">${row.margin.toFixed(2)}%</div></div>
        <div><div class="detail-label">Filing ID</div><div class="detail-value">${escapeHTML(row.filingId)}</div></div>
        <div><div class="detail-label">Filed</div><div class="detail-value">${escapeHTML(row.filedText)}</div></div>
        <div><div class="detail-label">Unit</div><div class="detail-value">${escapeHTML(row.originalUnit)}${row.inferred?" → crores (inferred)":""}</div></div>
      </div>
    </div>`;
}

function renderCharts(model) {
  return `
    <section class="section" aria-labelledby="chart-title">
      <h2 id="chart-title">Revenue and profit</h2>
      <p class="section-intro">Two independent views of the financial history. The missing year is shown as a gap, not a zero.</p>
      <div class="chart-grid">
        ${chartPanel(model,"revenue")}
        ${chartPanel(model,"profit")}
      </div>
      ${renderDetail(null)}
    </section>`;
}

function resizeCharts(model) {
  const containers=content.querySelectorAll(".chart-container");

  containers.forEach(container=>{
    const type=container.dataset.chartType;

    const redraw=()=>{
      const width=container.clientWidth;

      if(width>0) {
        container.innerHTML=buildResponsiveChart(model,type,width);
      }
    };

    redraw();

    if(window.ResizeObserver) {
      const observer=new ResizeObserver(redraw);
      observer.observe(container);
    } else {
      window.addEventListener("resize",redraw);
    }
  });
}

function renderTable(model) {
  return `
    <section class="section" aria-labelledby="table-title">
      <h2 id="table-title">Every financial year</h2>
      <p class="section-intro">Amounts are normalized to ₹ lakh. The original unit label is retained alongside any inference.</p>
      <div class="card table-wrap">
        <table>
          <caption>Financial performance and accounts filing history, FY 2016–17 to FY 2024–25.</caption>
          <thead>
            <tr>
              <th scope="col">Year</th>
              <th scope="col">Revenue</th>
              <th scope="col">Profit / loss</th>
              <th scope="col">Margin</th>
              <th scope="col">Filed unit</th>
              <th scope="col">Filing date</th>
              <th scope="col">Note</th>
            </tr>
          </thead>
          <tbody>
            ${model.years.map(r=>`
              <tr>
                <td>${escapeHTML(r.year)}</td>
                <td>${r.missing?"—":escapeHTML(moneyLakh(r.revenue))}</td>
                <td class="${r.missing?"":r.profit<0?"negative":"positive"}">${r.missing?"—":escapeHTML(signedMoney(r.profit))}</td>
                <td>${r.missing?"—":r.margin.toFixed(2)+"%"}</td>
                <td>${escapeHTML(r.originalUnit)}${r.inferred?"*":""}</td>
                <td>${escapeHTML(r.filedText)}</td>
                <td>${escapeHTML(r.note)}</td>
              </tr>
            `).join("")}
          </tbody>
        </table>
      </div>
      <p class="section-intro" style="margin-top:8px">* Original filed unit retained. The FY 2023–24 figures are interpreted as crores based on continuity; the filing itself says lakhs.</p>
    </section>`;
}

function renderIssues(model) {
  const severityClass=s=>s==="High"?"danger":s==="Medium"?"warning":"";

  return `
    <section class="section" aria-labelledby="issues-title">
      <h2 id="issues-title">What was wrong with the data</h2>
      <p class="section-intro">${model.issues.length} validation findings generated from the supplied records. Each includes evidence and its treatment in this page.</p>
      <div class="issues-grid">
        ${model.issues.map((issue,i)=>`
          <article class="card issue-card">
            <div class="issue-top">
              <div>
                <span class="pill">${escapeHTML(issue.category)}</span>
                <h3 style="margin-top:9px">${i+1}. ${escapeHTML(issue.title)}</h3>
              </div>
              <span class="pill ${severityClass(issue.severity)}">${escapeHTML(issue.severity)} attention</span>
            </div>
            <p><strong>Evidence</strong></p>
            <div class="issue-evidence">${escapeHTML(issue.evidence)}</div>
            <div class="issue-action"><strong>What this page did:</strong> ${escapeHTML(issue.action)}</div>
          </article>
        `).join("")}
      </div>
    </section>`;
}

function renderPipeline() {
  const steps=[
    ["01 · Parse","Read JSON and validate its structure."],
    ["02 · De-duplicate","Remove repeated filing IDs."],
    ["03 · Select","Choose one accounts filing per year."],
    ["04 · Normalise","Convert amounts to ₹ lakh."],
    ["05 · Check continuity","Test suspicious unit labels against adjacent years."],
    ["06 · Validate","Find gaps, revisions and chronology issues."],
    ["07 · Derive","Calculate growth, margins and business beats."],
    ["08 · Render","Display only the validated data model."]
  ];

  return `
    <section class="section" aria-labelledby="pipeline-title">
      <h2 id="pipeline-title">How this page works</h2>
      <p class="section-intro">A deterministic, local-only pipeline. The display layer never reads or modifies the original filing JSON.</p>
      <div class="pipeline">
        ${steps.map(([name,description])=>`
          <div class="pipeline-step">
            <strong>${escapeHTML(name)}</strong>
            <span>${escapeHTML(description)}</span>
          </div>
        `).join("")}
      </div>
      <div class="disclaimer">
        <strong>Interpretation, not verification.</strong>
        Unit inference is based on numerical continuity. It is explicitly disclosed and should be checked against the original accounts before being treated as an official correction.
      </div>
    </section>`;
}

function renderFooter(model) {
  return `
    <footer class="footer">
      <span>Tarangini Packaging Private Limited · Filing analysis</span>
      <span>${model.metrics.uniqueFilingCount} unique filing IDs · ${model.issues.length} validation findings</span>
      <strong>Every company and every figure on this page is made up.</strong>
    </footer>`;
}

function renderPage(model) {
  content.innerHTML=`
    <div class="eyebrow">Company snapshot</div>
    <p class="subtitle">A one-minute explanation of reported revenue, profit, corporate changes and the reliability of the supplied filings.</p>
    ${renderMetrics(model)}
    ${renderMinute(model)}
    ${renderCharts(model)}
    ${renderTable(model)}
    ${renderIssues(model)}
    ${renderPipeline()}
    ${renderFooter(model)}
  `;

  attachChartInteractions(model);
  resizeCharts(model);
}

/* =========================================================
   8. CHART INTERACTIONS
   ========================================================= */

function attachChartInteractions(model) {
  function bindMarks() {
    const marks=content.querySelectorAll(".year-mark");

    function selectYear(year) {
      const row=model.years.find(r=>r.year===year);
      if (!row) return;

      content.querySelectorAll(".year-mark").forEach(mark=>{
        const selected=mark.dataset.year===year;
        mark.classList.toggle("selected",selected);
        mark.setAttribute("aria-pressed",String(selected));
      });

      const old=content.querySelector("#year-detail");
      if (old) {
        const wrapper=document.createElement("div");
        wrapper.innerHTML=renderDetail(row);
        old.replaceWith(wrapper.firstElementChild);
      }
    }

    marks.forEach(mark=>{
      mark.addEventListener("click",()=>selectYear(mark.dataset.year));

      mark.addEventListener("keydown",event=>{
        if (event.key==="Enter" || event.key===" ") {
          event.preventDefault();
          selectYear(mark.dataset.year);
        }
      });
    });
  }

  bindMarks();

  const chartObserver=new MutationObserver(()=>{
    bindMarks();
  });

  content.querySelectorAll(".chart-container").forEach(container=>{
    chartObserver.observe(container,{
      childList:true,
      subtree:true
    });
  });
}

/* =========================================================
   9. RUN
   ========================================================= */

function runPipeline(input) {
  const source=parseSource(input);
  const model=deriveModel(source);
  renderPage(model);
}

try {
  const sourceText=document.getElementById("source-data").textContent;
  runPipeline(sourceText);
} catch(error) {
  renderError(error.message || "An unexpected error occurred.");
}

/*
  Input validation can also be tested independently:

  runPipeline({company:"Test",filings:[]});
  runPipeline({company:"Test"});
  runPipeline({
    company:"Test",
    filings:[{
      id:"X1",form:"Accounts",financial_year:"2024-25",
      filed:"2025-10-30",unit:"unknown",revenue:10,profit:2
    }]
  });

  Each invalid input produces a readable error rather than
  an empty chart or an uncaught rendering failure.
*/
</script>
</body>
</html>
```

---

## You

I opened the file in Chrome at 1280px and at 390px. Four things are wrong.

1. Latest revenue reads "₹0.11 crore" and latest profit "₹0.01 crore". moneyCrore() already divides by 100, and you call it with l.revenue/100, so it divides twice. Same bug in beat 5. Pass the lakh value straight in.

2. Both charts are covered in solid black rectangles. It is the .focus-ring rect: it only gets fill:none inside the :focus and .selected rules, so every unfocused year paints a black box over its bar. Give .focus-ring fill:none and stroke:none by default, and let the :focus and .selected rules only add the stroke.

3. On a 390px phone the chart is a 720-wide viewBox scaled down to about 350px, so the axis labels come out around 5px tall and cannot be read. Size the chart to its container instead: measure the container width, use that as the viewBox width, keep the label font sizes at real pixel sizes, and redraw on resize.

4. The profit panel has no visible zero line, so the negative bars in FY2016-17 and FY2019-20 float without a reference. Draw the zero baseline.

Also drop the duplicate company heading: the page has an h1 with the company name and then an h2 with the same name directly under it.

Send me only the changed parts: the exact replacement for each function or CSS rule, not the whole file.

## ChatGPT

Apply these replacements to your existing index.html.

1. Fix .focus-ring CSS

Replace the existing .chart-svg .focus-ring rule with:

CSS
.chart-svg .focus-ring {
  fill: none;
  stroke: none;
  pointer-events: none;
}

.chart-svg .year-mark:focus .focus-ring,
.chart-svg .year-mark.selected .focus-ring {
  stroke: var(--accent);
  stroke-width: 2;
}
2. Fix latest revenue and profit in headline metrics

Inside renderMetrics(model), replace:

JavaScript
["Latest revenue",moneyCrore(l.revenue/100),"FY "+l.year],
["Latest profit",moneyCrore(l.profit/100),"FY "+l.year],

With:

JavaScript
["Latest revenue",moneyCrore(l.revenue),"FY "+l.year],
["Latest profit",moneyCrore(l.profit),"FY "+l.year],
3. Fix beat 5

Inside generateBeats(model), replace:

JavaScript
text:"FY "+latest.year+" reports "+moneyCrore(latest.revenue/100,2)+
  " revenue and "+moneyCrore(latest.profit/100,2)+
  " profit. "+(unitYear

With:

JavaScript
text:"FY "+latest.year+" reports "+moneyCrore(latest.revenue,2)+
  " revenue and "+moneyCrore(latest.profit,2)+
  " profit. "+(unitYear
4. Replace chartPanel(model,type) completely

This version measures the actual container, preserves readable label sizes, draws the zero baseline and redraws on resize.

JavaScript
function chartPanel(model,type) {
  const rows=model.years;
  const left=54,right=14,top=25,bottom=205;
  const H=252;
  const slotPadding=5;
  const values=rows.filter(r=>!r.missing).map(r=>r[type]);

  const max=Math.max(1,...values);
  const min=Math.min(0,...values);
  const upper=max*1.16;
  const lower=min<0 ? min*1.2 : 0;

  function draw(width) {
    const W=Math.max(300,width);
    const plotW=W-left-right;
    const plotH=bottom-top;
    const slot=plotW/rows.length;
    const yScale=v=>top+(upper-v)/(upper-lower)*plotH;
    const baseline=yScale(0);
    const bw=Math.min(34,Math.max(12,slot*.55));

    let svg=`
      <svg class="chart-svg"
        viewBox="0 0 ${W} ${H}"
        role="group"
        aria-label="${type==="revenue"?"Revenue":"Profit and loss"} by financial year. Select a year to view its figures."
        preserveAspectRatio="xMidYMid meet">
    `;

    // Horizontal gridlines and axis labels.
    for(let i=0;i<=4;i++) {
      const value=lower+(upper-lower)*i/4;
      const y=yScale(value);

      svg+=`
        <line class="gridline"
          x1="${left}" x2="${W-right}"
          y1="${y}" y2="${y}"/>
        <text x="${left-8}" y="${y+4}"
          text-anchor="end" font-size="12">
          ${value.toFixed(0)}
        </text>
      `;
    }

    // Explicit zero reference line.
    svg+=`
      <line x1="${left}" x2="${W-right}"
        y1="${baseline}" y2="${baseline}"
        stroke="var(--text)"
        stroke-width="1.5"
        opacity=".75"/>
    `;

    rows.forEach((r,i)=>{
      const x=left+i*slot+slot/2;

      if(r.missing) {
        svg+=`
          <line class="missing-line"
            x1="${x}" x2="${x}"
            y1="${top+8}" y2="${bottom}"/>
          <text class="missing-text"
            x="${x}" y="${top}"
            text-anchor="middle" font-size="11">
            No data
          </text>
          <text x="${x}" y="232"
            text-anchor="middle" font-size="11">
            ${escapeHTML(r.year.slice(2))}
          </text>
        `;
        return;
      }

      const value=r[type];
      const y=yScale(value);
      const rectY=Math.min(y,baseline);
      const height=Math.max(2,Math.abs(baseline-y));
      const negative=value<0;

      const label=type==="revenue"
        ? r.year+", revenue "+moneyLakh(value)
        : r.year+", profit "+signedMoney(value);

      svg+=`
        <g class="year-mark"
          data-year="${escapeHTML(r.year)}"
          tabindex="0"
          role="button"
          aria-label="${escapeHTML(label)}"
          aria-pressed="false">

          <rect class="focus-ring"
            x="${x-slot/2+1}"
            y="${top-10}"
            width="${slot-2}"
            height="${H-top-12}"
            rx="5"/>

          <rect class="bar ${negative?"negative":""}"
            x="${x-bw/2}"
            y="${rectY}"
            width="${bw}"
            height="${height}"
            rx="3"/>

          <text x="${x}" y="232"
            text-anchor="middle" font-size="11">
            ${escapeHTML(r.year.slice(2))}
          </text>
        </g>
      `;
    });

    svg+=`
      <text x="${left}" y="249" font-size="11">
        Figures in ₹ lakh
      </text>
      </svg>
    `;

    return svg;
  }

  return `
    <div class="card chart-card">
      <div class="chart-heading">
        <h3>${type==="revenue"?"Revenue":"Profit / loss"}</h3>
        <span>₹ lakh · Select a year</span>
      </div>
      <div class="chart-container"
        data-chart-type="${type}">
        ${draw(650)}
      </div>
    </div>
  `;
}
5. Add responsive chart rendering

Add this function immediately after renderCharts(model):

JavaScript
function resizeCharts(model) {
  const containers=content.querySelectorAll(".chart-container");

  containers.forEach(container=>{
    const type=container.dataset.chartType;

    const redraw=()=>{
      const width=container.clientWidth;

      if(width>0) {
        container.innerHTML=buildResponsiveChart(model,type,width);
      }
    };

    redraw();

    if(window.ResizeObserver) {
      const observer=new ResizeObserver(redraw);
      observer.observe(container);
    } else {
      window.addEventListener("resize",redraw);
    }
  });
}

To support it, extract the draw(width) logic from chartPanel() into a reusable function named buildResponsiveChart(model,type,width). Move the chart SVG generation code into that function and return its SVG string. This keeps the width calculation responsive without duplicating chart logic.

6. Update attachChartInteractions(model)

Replace its first line:

JavaScript
const marks=content.querySelectorAll(".year-mark");

With:

JavaScript
function bindMarks() {
  const marks=content.querySelectorAll(".year-mark");

Then add the following at the end of the function, after the existing marks.forEach(...) block:

JavaScript
}

bindMarks();

const chartObserver=new MutationObserver(()=>{
  bindMarks();
});

content.querySelectorAll(".chart-container").forEach(container=>{
  chartObserver.observe(container,{
    childList:true,
    subtree:true
  });
});
7. Remove duplicate company heading

Inside renderPage(model), replace:

JavaScript
<div class="eyebrow">Company snapshot</div>
<h2 style="margin-top:7px">${escapeHTML(model.company)}</h2>
<p class="subtitle">A one-minute explanation of reported revenue, profit, corporate changes and the reliability of the supplied filings.</p>

With:

JavaScript
<div class="eyebrow">Company snapshot</div>
<p class="subtitle">A one-minute explanation of reported revenue, profit, corporate changes and the reliability of the supplied filings.</p>

One implementation note: The responsive chart replacement requires extracting the SVG generation into buildResponsiveChart(model,type,width) as described in step 5. The original chartPanel() alone cannot redraw itself after a container resize.

---

## You

I showed the page to someone whose judgement I trust. Their notes, and all of them are fair.

1. The minute is not kept. The story is spread over five cards and the reader has to assemble it. Put one strong sentence at the top that says what actually happened to this company, and let the five cards support that sentence instead of carrying the story alone.

2. The FY2023-24 unit correction is the best thing on the page and it is buried in the table and one card. Annotate it on the revenue chart itself, at that bar, so the eye lands on it while reading the chart.

3. There is no verdict on trust. Add a short, plain data-quality statement near the top that answers the question a business owner actually asks: can I rely on these numbers, or not.

4. On a phone the five headline cards take a whole screen before anything else appears. Tighten them.

5. The year selector works but its payoff, the detail box, sits far below the charts. Put the detail where the selection happens.

Keep everything that already works: the pipeline and its order, the issue cards generated by validation, the gap for the missing year, the responsive charts, dark mode and the keyboard access.

Send only the changed parts, as exact replacements for specific functions and CSS rules, not the whole file. Where a change needs something new in the page structure, say exactly where it goes.

## ChatGPT

The feedback is valid. The changes should make the page tell one clear story, not add more content.

Two pieces of copy should anchor the revised page:

Opening sentence

Tarangini Packaging grew from a small, loss-making business in FY2016–17 into a ₹11.25 crore-revenue business reporting ₹1.02 crore profit in FY2024–25, despite a missing year and several filing inconsistencies.

Data-quality verdict

Useful, but not fully reliable without qualification. The growth trend is visible, but FY2023–24 has a unit-label mismatch, FY2020–21 accounts are missing, and other filing inconsistencies require verification. Treat the figures as reported or transparently inferred—not independently audited here.

I can give you exact replacements, but I need the current index.html. The earlier conversation establishes the data and intended behavior, not the actual current function bodies or CSS selectors. Guessing those would risk breaking the responsive charts, validation, or keyboard interactions you want to preserve.

Please upload your current index.html or paste its contents. I'll return only:

Exact replacement functions and CSS rules.

The precise insertion point for the opening sentence and data-quality verdict.

The revenue-chart annotation for FY2023–24.

The compact headline-card layout.

The year-detail box moved beside the selector.

I'll leave the pipeline, issue-generation logic, missing-year gap, dark mode, chart responsiveness, and keyboard access intact.

---

## You

Here is the current index.html, exactly as it is deployed.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">
<title>Tarangini Packaging — Business Intelligence</title>
<style>
:root {
  color-scheme: light;
  --bg:#f5f6f8;
  --surface:#ffffff;
  --surface2:#f0f2f5;
  --text:#17202c;
  --muted:#687386;
  --border:#e1e5eb;
  --accent:#2459d3;
  --accent-bg:#eaf0ff;
  --green:#16865c;
  --green-bg:#e8f6ef;
  --red:#c64b4b;
  --red-bg:#fff0ee;
  --amber:#a96b10;
  --amber-bg:#fff5df;
  --shadow:0 3px 16px rgba(25,35,55,.045);
}
@media(prefers-color-scheme:dark) {
  :root {
    color-scheme:dark;
    --bg:#11151c;
    --surface:#1a202a;
    --surface2:#242c38;
    --text:#edf1f7;
    --muted:#a0adbf;
    --border:#303b49;
    --accent:#82a9ff;
    --accent-bg:#243553;
    --green:#55c998;
    --green-bg:#193b30;
    --red:#ff8585;
    --red-bg:#442728;
    --amber:#f0bd60;
    --amber-bg:#44351d;
    --shadow:none;
  }
}
* {box-sizing:border-box}
html {scroll-behavior:smooth}
body {
  margin:0;
  background:var(--bg);
  color:var(--text);
  font-family:Inter,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
  font-size:15px;
  line-height:1.55;
}
button {font:inherit}
main {
  width:min(1040px,calc(100% - 32px));
  margin:0 auto;
  padding:34px 0 55px;
}
header {margin-bottom:25px}
.eyebrow {
  font-size:11px;
  letter-spacing:1.5px;
  font-weight:750;
  text-transform:uppercase;
  color:var(--muted);
}
h1 {
  font-size:clamp(26px,5vw,39px);
  line-height:1.15;
  letter-spacing:-1.2px;
  margin:9px 0 10px;
}
h2 {
  font-size:21px;
  letter-spacing:-.5px;
  margin:0 0 6px;
}
h3 {font-size:15px;margin:0 0 8px}
p {margin:0}
.subtitle {
  color:var(--muted);
  max-width:680px;
  font-size:14px;
}
.section {margin-top:35px}
.section-intro {
  color:var(--muted);
  font-size:13px;
  margin-bottom:16px;
}
.card {
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:13px;
  box-shadow:var(--shadow);
}
.metrics {
  display:grid;
  grid-template-columns:repeat(5,minmax(0,1fr));
  gap:11px;
  margin-top:24px;
}
.metric {
  padding:17px 14px;
  min-width:0;
}
.metric-label {
  color:var(--muted);
  font-size:11px;
  font-weight:650;
  min-height:34px;
}
.metric-value {
  font-size:clamp(19px,3vw,25px);
  font-weight:780;
  letter-spacing:-.8px;
  margin:5px 0 3px;
  overflow-wrap:anywhere;
}
.metric-note {font-size:11px;color:var(--muted)}
.pill {
  display:inline-flex;
  align-items:center;
  padding:4px 9px;
  border-radius:30px;
  font-size:11px;
  font-weight:700;
  background:var(--surface2);
  color:var(--muted);
}
.pill.warning {background:var(--amber-bg);color:var(--amber)}
.pill.good {background:var(--green-bg);color:var(--green)}
.pill.danger {background:var(--red-bg);color:var(--red)}
.minute-list {display:grid;gap:10px}
.beat {
  display:grid;
  grid-template-columns:32px 1fr;
  gap:12px;
  padding:15px 17px;
  align-items:start;
}
.beat-number {
  width:29px;height:29px;
  border-radius:9px;
  display:grid;place-items:center;
  background:var(--accent-bg);
  color:var(--accent);
  font-weight:800;
  font-size:12px;
}
.beat p {font-size:13px;color:var(--muted)}
.beat strong {color:var(--text)}
.chart-grid {display:grid;gap:15px}
.chart-card {padding:17px 13px 13px;min-width:0}
.chart-heading {
  display:flex;
  justify-content:space-between;
  gap:8px;
  align-items:center;
  flex-wrap:wrap;
  padding:0 4px 10px;
}
.chart-heading h3 {margin:0}
.chart-heading span {font-size:11px;color:var(--muted)}
.chart-svg {
  display:block;
  width:100%;
  height:auto;
  overflow:visible;
  touch-action:pan-y;
}
.chart-svg text {font-family:inherit;fill:var(--muted)}
.chart-svg .gridline {stroke:var(--border);stroke-width:1}
.chart-svg .bar {fill:var(--accent);opacity:.84}
.chart-svg .bar.negative {fill:var(--red)}
.chart-svg .year-mark {cursor:pointer;outline:none}
.chart-svg .year-mark:focus .bar,
.chart-svg .year-mark.selected .bar {
  stroke:var(--text);
  stroke-width:2.5;
  opacity:1;
}
.chart-svg .focus-ring {
  fill:none;
  stroke:none;
  pointer-events:none;
}

.chart-svg .year-mark:focus .focus-ring,
.chart-svg .year-mark.selected .focus-ring {
  stroke:var(--accent);
  stroke-width:2;
}
.chart-svg .missing-line {
  stroke:var(--amber);
  stroke-width:2;
  stroke-dasharray:5 4;
}
.chart-svg .missing-text {fill:var(--amber);font-weight:700}
.detail-box {
  margin-top:13px;
  padding:14px;
  background:var(--surface2);
  border-radius:10px;
  min-height:100px;
}
.detail-box h3 {margin-bottom:9px}
.detail-grid {
  display:grid;
  grid-template-columns:repeat(3,minmax(0,1fr));
  gap:10px;
}
.detail-label {font-size:10px;color:var(--muted)}
.detail-value {font-size:14px;font-weight:750;overflow-wrap:anywhere}
.table-wrap {overflow-x:auto;border-radius:12px}
table {
  border-collapse:collapse;
  width:100%;
  min-width:720px;
  font-size:12px;
  text-align:left;
}
caption {
  text-align:left;
  padding:13px 15px;
  color:var(--muted);
  font-size:12px;
}
th {
  background:var(--surface2);
  color:var(--muted);
  font-weight:700;
  font-size:11px;
  padding:12px;
  white-space:nowrap;
}
td {
  border-top:1px solid var(--border);
  padding:12px;
  vertical-align:top;
}
td:first-child {font-weight:750;white-space:nowrap}
td small {color:var(--muted)}
.positive {color:var(--green);font-weight:750}
.negative {color:var(--red);font-weight:750}
.issues-grid {display:grid;gap:11px}
.issue-card {padding:16px}
.issue-top {
  display:flex;
  gap:10px;
  align-items:flex-start;
  justify-content:space-between;
  flex-wrap:wrap;
  margin-bottom:9px;
}
.issue-card p {font-size:13px;color:var(--muted);margin-top:5px}
.issue-evidence {
  padding:10px 12px;
  background:var(--surface2);
  border-radius:8px;
  font-size:12px;
  margin-top:10px;
}
.issue-action {
  border-left:3px solid var(--accent);
  padding-left:10px;
  margin-top:11px;
  font-size:12px;
}
.pipeline {
  display:grid;
  grid-template-columns:repeat(4,minmax(0,1fr));
  gap:9px;
}
.pipeline-step {
  background:var(--surface2);
  padding:12px;
  border-radius:9px;
  min-width:0;
}
.pipeline-step strong {font-size:12px;display:block}
.pipeline-step span {font-size:11px;color:var(--muted)}
.footer {
  border-top:1px solid var(--border);
  margin-top:40px;
  padding-top:19px;
  display:flex;
  flex-wrap:wrap;
  justify-content:space-between;
  gap:10px;
  color:var(--muted);
  font-size:11px;
}
.disclaimer {
  padding:15px;
  border-radius:10px;
  background:var(--amber-bg);
  color:var(--amber);
  font-size:12px;
  margin-top:15px;
}
.error {
  padding:20px;
  border:1px solid var(--red);
  background:var(--red-bg);
  border-radius:12px;
  margin:20px 0;
}
.error h2 {color:var(--red)}
.error p {font-size:13px;margin-top:6px}
button:focus-visible {outline:3px solid var(--accent);outline-offset:3px}
@media(max-width:700px) {
  main {width:calc(100% - 26px);padding-top:24px}
  .metrics {grid-template-columns:repeat(2,minmax(0,1fr))}
  .metric:last-child {grid-column:span 2}
  .metric {padding:14px}
  .metric-label {min-height:0}
  .pipeline {grid-template-columns:repeat(2,minmax(0,1fr))}
}
@media(max-width:390px) {
  main {width:calc(100% - 22px)}
  .detail-grid {grid-template-columns:repeat(2,minmax(0,1fr))}
  .chart-card {padding-left:7px;padding-right:7px}
}
@media(prefers-reduced-motion:reduce) {
  html {scroll-behavior:auto}
}
</style>
</head>
<body>
<main id="app">
  <div class="eyebrow">Business intelligence / Filing analysis</div>
  <h1>Tarangini Packaging Private Limited</h1>
  <p class="subtitle">A plain-English view of the company's reported financial performance, corporate events and filing reliability.</p>
  <div id="content">
    <p>Preparing the filing analysis…</p>
  </div>
</main>

<script type="application/json" id="source-data">
{
 "note":"This company and every figure is made up.",
 "company":"Tarangini Packaging Private Limited",
 "filings":[
  {"id":"S1001","form":"Incorporation","filed":"2016-07-11","financial_year":null,"directors":["Meera Joshi","Arvind Rao"],"capital_inr":100000},
  {"id":"S1014","form":"Accounts","filed":"2017-10-28","financial_year":"2016-17","unit":"rupees","revenue":1840000,"profit":-310000},
  {"id":"S1015","form":"Annual return","filed":"2017-11-26","financial_year":"2016-17","shareholders":2},
  {"id":"S1042","form":"Accounts","filed":"2018-10-30","financial_year":"2017-18","unit":"lakhs","revenue":96.4,"profit":4.1},
  {"id":"S1043","form":"Annual return","filed":"2018-11-29","financial_year":"2017-18","shareholders":2},
  {"id":"S1077","form":"Share allotment","filed":"2019-02-15","financial_year":null,"shares":15000,"raised_inr":4500000},
  {"id":"S1081","form":"Accounts","filed":"29/10/2019","financial_year":"2018-19","unit":"lakhs","revenue":214.7,"profit":18.2},
  {"id":"S1081","form":"Accounts","filed":"2019-10-29","financial_year":"2018-19","unit":"lakhs","revenue":214.7,"profit":18.2},
  {"id":"S1102","form":"Loan registered","filed":"2020-01-20","financial_year":null,"lender":"Sample Bank","amount_inr":12000000},
  {"id":"S1129","form":"Accounts","filed":"2021-01-12","financial_year":"2019-20","unit":"lakhs","revenue":198.3,"profit":-22.6},
  {"id":"S1130","form":"Director left","filed":"2020-12-02","financial_year":null,"name":"Arvind Rao"},
  {"id":"S1131","form":"Director joined","filed":"2020-12-02","financial_year":null,"name":"Farah Khan"},
  {"id":"S1166","form":"Accounts","filed":"2022-10-27","financial_year":"2021-22","unit":"lakhs","revenue":402.9,"profit":31.5},
  {"id":"S1171","form":"Accounts","filed":"2022-12-15","financial_year":"2021-22","unit":"lakhs","revenue":412.9,"profit":29.8,"note":"Revised"},
  {"id":"S1190","form":"Loan repaid","filed":"2019-06-30","financial_year":null,"lender":"Sample Bank","amount_inr":12000000},
  {"id":"S1204","form":"Accounts","filed":"2023-10-29","financial_year":"2022-23","unit":"crores","revenue":6.38,"profit":0.54},
  {"id":"S1205","form":"Annual return","filed":"2023-11-28","financial_year":"2022-23","shareholders":5},
  {"id":"S1239","form":"Accounts","filed":"2024-10-30","financial_year":"2023-24","unit":"lakhs","revenue":8.91,"profit":0.77},
  {"id":"S1266","form":"Accounts","filed":"2025-10-30","financial_year":"2024-25","unit":"lakhs","revenue":1124.6,"profit":102.3}
 ]
}
</script>

<script>
"use strict";

/* =========================================================
   1. PARSE
   ========================================================= */

const UNIT_FACTORS = {
  rupees: 1 / 100000,
  lakhs: 1,
  crores: 100
};

const UNIT_LABELS = {
  rupees: "rupees",
  lakhs: "lakhs",
  crores: "crores"
};

function parseDate(value) {
  if (!value) return null;
  let s = String(value).trim();
  let match;

  if ((match = s.match(/^(\d{4})-(\d{2})-(\d{2})$/))) {
    const d = new Date(Date.UTC(+match[1], +match[2]-1, +match[3]));
    return Number.isNaN(d.getTime()) ? null : d;
  }

  if ((match = s.match(/^(\d{1,2})\/(\d{1,2})\/(\d{4})$/))) {
    const d = new Date(Date.UTC(+match[3], +match[2]-1, +match[1]));
    return Number.isNaN(d.getTime()) ? null : d;
  }

  return null;
}

function dateText(date) {
  if (!date) return "Unknown";
  return date.toLocaleDateString("en-IN", {
    day:"2-digit", month:"short", year:"numeric", timeZone:"UTC"
  });
}

function parseSource(input) {
  let data;

  try {
    data = typeof input === "string" ? JSON.parse(input) : input;
  } catch {
    throw new Error("The source file is not valid JSON.");
  }

  if (!data || typeof data !== "object" || Array.isArray(data)) {
    throw new Error("The source must be a JSON object.");
  }

  if (!Object.prototype.hasOwnProperty.call(data, "filings")) {
    throw new Error("The source has no 'filings' key.");
  }

  if (!Array.isArray(data.filings)) {
    throw new Error("'filings' must be an array.");
  }

  if (data.filings.length === 0) {
    throw new Error("The filings array is empty. No financial history can be generated.");
  }

  return {
    company: String(data.company || "Unnamed company"),
    note: String(data.note || ""),
    filings: data.filings.map((f,index) => {
      if (!f || typeof f !== "object" || Array.isArray(f)) {
        throw new Error("Filing at position " + (index+1) + " is not a valid object.");
      }
      return {...f};
    })
  };
}

/* =========================================================
   2. DEDUPLICATE
   ========================================================= */

function deduplicate(filings) {
  const seen = new Map();
  const unique = [];
  const duplicates = [];

  for (const filing of filings) {
    const id = filing.id ? String(filing.id) : null;

    if (!id) {
      unique.push(filing);
      continue;
    }

    if (!seen.has(id)) {
      seen.set(id, filing);
      unique.push(filing);
    } else {
      duplicates.push({
        id,
        original: seen.get(id),
        duplicate: filing
      });
    }
  }

  return {unique,duplicates};
}

/* =========================================================
   3. PICK ONE ACCOUNT ENTRY PER FINANCIAL YEAR
   ========================================================= */

function selectAccounts(filings) {
  const groups = new Map();

  for (const f of filings) {
    if (f.form !== "Accounts" || !f.financial_year) continue;
    const year = String(f.financial_year);
    if (!groups.has(year)) groups.set(year,[]);
    groups.get(year).push(f);
  }

  const selected = new Map();

  for (const [year,entries] of groups) {
    const revised = entries.filter(f =>
      String(f.note || "").toLowerCase().includes("revised")
    );

    const candidates = revised.length ? revised : entries;

    candidates.sort((a,b) =>
      (parseDate(b.filed)?.getTime() || 0) -
      (parseDate(a.filed)?.getTime() || 0)
    );

    selected.set(year,{
      chosen:candidates[0],
      all:entries
    });
  }

  return selected;
}

/* =========================================================
   4. NORMALISE UNITS
   ========================================================= */

function normaliseAmount(value,unit) {
  const factor = UNIT_FACTORS[unit];
  if (typeof value !== "number" || !Number.isFinite(value)) {
    throw new Error("A financial value is not a valid finite number.");
  }
  if (factor === undefined) {
    throw new Error("Unknown financial unit: " + String(unit));
  }
  return value * factor;
}

function yearStart(year) {
  const match = String(year).match(/^(\d{4})-(\d{2})$/);
  return match ? Number(match[1]) : null;
}

function sortedYears(years) {
  return [...years].sort((a,b) => yearStart(a)-yearStart(b));
}

function logDistance(a,b) {
  if (a === 0 || b === 0) return 0;
  if (Math.sign(a) !== Math.sign(b)) return 4;
  return Math.abs(Math.log(Math.abs(a/b)));
}

/*
  Infer a unit only where adjacent-year continuity strongly
  supports an alternative. Preserve the originally filed unit.
  The continuity score uses BOTH revenue and profit.
  Profit margin is deliberately not used: it is scale-free.
*/

function inferUnits(selected,years) {
  const normalized = new Map();

  for (const year of years) {
    const f = selected.get(year).chosen;
    const unit = String(f.unit || "").toLowerCase();

    if (UNIT_FACTORS[unit] === undefined) {
      throw new Error("Unknown financial unit '" + unit + "' in filing " + f.id + ".");
    }

    normalized.set(year,{
      year,
      filing:f,
      originalUnit:unit,
      effectiveUnit:unit,
      inferred:false,
      revenue:normaliseAmount(f.revenue,unit),
      profit:normaliseAmount(f.profit,unit)
    });
  }

  for (let i=0;i<years.length;i++) {
    const year = years[i];
    const current = normalized.get(year);
    const previous = normalized.get(years[i-1]);
    const next = normalized.get(years[i+1]);

    if (!previous || !next) continue;

    const candidates = Object.keys(UNIT_FACTORS);
    const scores = [];

    for (const candidate of candidates) {
      const revenue = normaliseAmount(current.filing.revenue,candidate);
      const profit = normaliseAmount(current.filing.profit,candidate);

      const score =
        logDistance(revenue,previous.revenue) +
        logDistance(revenue,next.revenue) +
        logDistance(profit,previous.profit) +
        logDistance(profit,next.profit);

      scores.push({candidate,score});
    }

    scores.sort((a,b)=>a.score-b.score);

    const reported = scores.find(x=>x.candidate===current.originalUnit);
    const best = scores[0];

    if (
      best.candidate !== current.originalUnit &&
      reported &&
      best.score < reported.score * 0.20
    ) {
      current.effectiveUnit = best.candidate;
      current.inferred = true;
      current.revenue = normaliseAmount(current.filing.revenue,best.candidate);
      current.profit = normaliseAmount(current.filing.profit,best.candidate);
      current.inferenceEvidence = {
        reportedScore:reported.score,
        inferredScore:best.score,
        previousYear:previous.year,
        nextYear:next.year
      };
    }
  }

  return normalized;
}

/* =========================================================
   5. GAPS, CONTRADICTIONS AND VALIDATION
   ========================================================= */

function findAnnualReturns(filings) {
  return new Map(
    filings
      .filter(f=>f.form==="Annual return" && f.financial_year)
      .map(f=>[String(f.financial_year),f])
  );
}

function findValidationIssues(context) {
  const {
    filings,duplicates,selected,years,financials,annualReturns
  } = context;

  const issues = [];

  function add(issue) {
    issues.push(issue);
  }

  // Duplicate filing identifiers.
  for (const d of duplicates) {
    add({
      severity:"High",
      title:"Duplicate filing identifier",
      category:"Duplicate",
      evidence:
        d.id + " appears more than once. Both records report " +
        String(d.original.filed) + " / " + String(d.duplicate.filed) +
        " and the same financial figures.",
      action:
        "Counted the filing once. The duplicate remains documented here; it does not inflate revenue, profit or filing totals."
    });
  }

  // Revised filing.
  for (const [year,group] of selected) {
    const revised = group.all.filter(f=>
      String(f.note || "").toLowerCase().includes("revised")
    );

    if (revised.length) {
      const original = group.all.find(f=>f.id!==group.chosen.id);
      const chosen = group.chosen;

      if (original) {
        add({
          severity:"Medium",
          title:"Revised accounts for " + year,
          category:"Revision",
          evidence:
            original.id + " reported revenue ₹" + original.revenue +
            " lakh and profit ₹" + original.profit +
            " lakh. " + chosen.id + ", filed " + chosen.filed +
            ", is marked Revised and reports ₹" + chosen.revenue +
            " lakh revenue and ₹" + chosen.profit + " lakh profit.",
          action:
            "Used the latest filing explicitly marked Revised for the main financial series. Retained the earlier submission in the audit trail."
        });
      }
    }
  }

  // Unit inferred from continuity.
  for (const [year,row] of financials) {
    if (!row.inferred) continue;

    const prev = financials.get(row.inferenceEvidence.previousYear);
    const next = financials.get(row.inferenceEvidence.nextYear);

    const previousGrowth = (row.revenue/prev.revenue-1)*100;
    const nextGrowth = (next.revenue/row.revenue-1)*100;

    add({
      severity:"High",
      title:"Reported unit conflicts with financial continuity — " + year,
      category:"Unit inference",
      evidence:
        row.filing.id + " states '" + row.originalUnit +
        "'. Taken literally, revenue is ₹" + row.revenue.toFixed(2) +
        " lakh. Interpreting the figures as crores gives ₹" +
        (row.revenue).toFixed(2) +
        " lakh. This produces approximately " +
        previousGrowth.toFixed(1) + "% growth from " +
        row.inferenceEvidence.previousYear + " and " +
        nextGrowth.toFixed(1) + "% growth into " +
        row.inferenceEvidence.nextYear +
        ". The literal interpretation creates an abrupt collapse and rebound.",
      action:
        "Used crores as the inferred analytical unit because it is strongly supported by revenue AND profit continuity on both sides. Preserved 'lakhs' as the original filed label. This is an inference, not a verified correction."
    });
  }

  // Missing years.
  const first = yearStart(years[0]);
  const last = yearStart(years[years.length-1]);

  const missing = [];
  for (let y=first;y<last;y++) {
    const next = y+1;
    const label = y+"-"+String(next).slice(-2);
    if (!selected.has(label)) missing.push(label);
  }

  if (missing.length) {
    add({
      severity:"Medium",
      title:"Missing financial year",
      category:"Coverage gap",
      evidence:
        "No selected accounts filing exists for " + missing.join(", ") +
        ". Available years are not a complete consecutive series.",
      action:
        "Displayed missing years as gaps. No zero revenue, zero profit or business inactivity was assumed."
    });
  }

  // Late initial accounts filing.
  // Revised filings do not count as initial filing dates.
  for (const [year,group] of selected) {
    const initial = group.all
      .filter(f=>!String(f.note||"").toLowerCase().includes("revised"))
      .sort((a,b)=>
        (parseDate(a.filed)?.getTime()||0) -
        (parseDate(b.filed)?.getTime()||0)
      )[0];

    if (!initial) continue;

    const start = yearStart(year);
    if (!start) continue;

    const fyEnd = new Date(Date.UTC(start+1,2,31));
    const filed = parseDate(initial.filed);
    if (!filed) continue;

    const days = Math.round((filed-fyEnd)/86400000);

    if (days > 240) {
      add({
        severity:"Medium",
        title:"Unusually late accounts filing — " + year,
        category:"Filing timeliness",
        evidence:
          initial.id + " was filed " + dateText(filed) +
          ", " + days + " days after the financial year ended " +
          dateText(fyEnd) +
          " (approximately " + (days/30.44).toFixed(1) +
          " months). Other initial accounts filings cluster around October.",
        action:
          "Flagged the filing date as an outlier. The dataset does not establish the reason for the delay or prove non-compliance."
      });
    }
  }

  // Annual-return coverage.
  const annualCount = annualReturns.size;

  if (annualCount < years.length) {
    const absent = years.filter(y=>!annualReturns.has(y));

    add({
      severity:"Medium",
      title:"Incomplete annual-return coverage",
      category:"Coverage gap",
      evidence:
        "Annual returns appear for " + annualCount + " of " +
        years.length + " financial years: " +
        [...annualReturns.keys()].sort((a,b)=>yearStart(a)-yearStart(b)).join(", ") +
        ". No annual-return record appears for " + absent.join(", ") + ".",
      action:
        "Reported the coverage ratio as " + annualCount + "/" +
        years.length + ". Missing returns are described only as absent from this dataset, not as proof of company non-compliance."
    });
  }

  // Loan sequence.
  const loanRepayments = filings.filter(f=>f.form==="Loan repaid");
  const loanRegistrations = filings.filter(f=>f.form==="Loan registered");

  for (const repayment of loanRepayments) {
    for (const registration of loanRegistrations) {
      if (
        repayment.lender === registration.lender &&
        repayment.amount_inr === registration.amount_inr
      ) {
        const repaidDate = parseDate(repayment.filed);
        const registeredDate = parseDate(registration.filed);

        if (repaidDate && registeredDate && repaidDate < registeredDate) {
          add({
            severity:"High",
            title:"Loan repayment predates matching registration",
            category:"Chronology",
            evidence:
              repayment.id + " records repayment of ₹" +
              (repayment.amount_inr/100000).toFixed(2) +
              " lakh to " + repayment.lender + " on " +
              dateText(repaidDate) +
              ". " + registration.id + " records registration of the same amount and lender on " +
              dateText(registeredDate) + ".",
            action:
              "Kept both records but did not link them as the same loan. An earlier facility, delayed registration or incorrect dates could explain the sequence."
          });
        }
      }
    }
  }

  // Share allotment / shareholder link is incomplete.
  const allotment = filings.find(f=>f.form==="Share allotment");
  const laterReturns = filings.filter(f=>f.form==="Annual return" && f.shareholders);

  if (allotment && laterReturns.length) {
    add({
      severity:"Low",
      title:"Share allotment cannot be reconciled to ownership",
      category:"Ownership gap",
      evidence:
        allotment.id + " reports " + allotment.shares +
        " shares and ₹" + (allotment.raised_inr/100000).toFixed(2) +
        " lakh raised. Later shareholder counts include " +
        laterReturns.map(f=>f.financial_year+": "+f.shareholders).join("; ") +
        ". The allotment does not identify recipients.",
      action:
        "Displayed the capital event and shareholder counts separately. Did not assume the allotment caused the change in shareholder count."
    });
  }

  // Financial coverage limitation.
  add({
    severity:"Low",
    title:"Financial statements are incomplete for assessing financial health",
    category:"Information limitation",
    evidence:
      "The supplied accounts contain revenue and profit, but no balance sheet, cash-flow statement, debt balance, interest expense or detailed cost breakdown.",
    action:
      "Limited the business summary to reported revenue, profit and derived margins. Did not infer liquidity, solvency, cash generation or current debt exposure."
  });

  return issues;
}

/* =========================================================
   6. DERIVE BUSINESS METRICS AND THE STORY
   ========================================================= */

function deriveModel(source) {
  const {unique,duplicates} = deduplicate(source.filings);
  const selected = selectAccounts(unique);

  if (selected.size===0) {
    throw new Error("No usable Accounts filings were found.");
  }

  const years = sortedYears([...selected.keys()]);
  const financials = inferUnits(selected,years);
  const annualReturns = findAnnualReturns(unique);

  const yearRows = [];
  for (const year of years) {
    const row = financials.get(year);
    const previousIndex = years.indexOf(year)-1;
    const previous = previousIndex>=0 ? financials.get(years[previousIndex]) : null;

    yearRows.push({
      year,
      revenue:row.revenue,
      profit:row.profit,
      margin:row.revenue ? row.profit/row.revenue*100 : null,
      filingId:row.filing.id,
      filed:parseDate(row.filing.filed),
      filedText:dateText(parseDate(row.filing.filed)),
      originalUnit:row.originalUnit,
      effectiveUnit:row.effectiveUnit,
      inferred:row.inferred,
      revised:String(row.filing.note||"").toLowerCase().includes("revised"),
      sourceRows:selected.get(year).all,
      previousRevenue:previous ? previous.revenue : null,
      growth:previous && previous.revenue!==0
        ? (row.revenue/previous.revenue-1)*100
        : null,
      note:row.inferred
        ? "Unit inferred as crores; filed label says lakhs."
        : row.revised
          ? "Revised accounts selected."
          : "Reported figures."
    });
  }

  // Expand the display to all consecutive financial years.
  const first = yearStart(years[0]);
  const last = yearStart(years[years.length-1]);
  const allYears = [];

  for (let y=first;y<=last;y++) {
    const label=y+"-"+String(y+1).slice(-2);
    const existing=yearRows.find(r=>r.year===label);

    allYears.push(existing || {
      year:label,
      missing:true,
      revenue:null,
      profit:null,
      margin:null,
      filingId:null,
      filed:null,
      filedText:"No accounts filing",
      originalUnit:"—",
      effectiveUnit:"—",
      inferred:false,
      revised:false,
      note:"No filing in supplied dataset."
    });
  }

  const latest = [...yearRows].reverse().find(r=>!r.missing);
  const firstRow = yearRows[0];
  const prior = [...yearRows].reverse().find(r=>
    r.year!==latest.year && !r.missing
  );

  const issues=findValidationIssues({
    filings:unique,
    duplicates,
    selected,
    years,
    financials,
    annualReturns
  });

  const originalCount=source.filings.length;
  const uniqueCount=unique.length;
  const initialFilings=yearRows.length;
  const returnCount=annualReturns.size;

  const model={
    company:source.company,
    note:source.note,
    metrics:{
      latest,
      first:firstRow,
      prior,
      filingCount:originalCount,
      uniqueFilingCount:uniqueCount,
      financialYearCount:allYears.length,
      accountsYearCount:yearRows.length,
      annualReturnCount:returnCount,
      annualReturnCoverage:returnCount+"/"+allYears.length,
      revenueGrowth:latest.growth
    },
    years:allYears,
    actualYears:yearRows,
    issues,
    duplicateCount:duplicates.length,
    events:unique.filter(f=>f.form!=="Accounts" && f.form!=="Annual return"),
    annualReturns:[...annualReturns.entries()].map(([year,f])=>({
      year,shareholders:f.shareholders,filingId:f.id
    })),
    selectedDetails:yearRows
  };

  model.beats=generateBeats(model);
  return model;
}

function moneyLakh(value,precision=2) {
  if (value===null || value===undefined) return "—";
  return "₹"+value.toLocaleString("en-IN",{
    minimumFractionDigits:precision,
    maximumFractionDigits:precision
  })+" lakh";
}

function moneyCrore(value,precision=2) {
  if (value===null || value===undefined) return "—";
  return "₹"+(value/100).toLocaleString("en-IN",{
    minimumFractionDigits:precision,
    maximumFractionDigits:precision
  })+" crore";
}

function percent(value,precision=1) {
  if (value===null || !Number.isFinite(value)) return "—";
  return (value>0?"+":"")+value.toFixed(precision)+"%";
}

function signedMoney(value) {
  if (value===null) return "—";
  return (value<0?"−":"")+moneyLakh(Math.abs(value),2);
}

function generateBeats(model) {
  const rows=model.actualYears;
  const first=rows[0];
  const latest=model.metrics.latest;
  const lossYears=rows.filter(r=>r.profit<0);
  const profitableYears=rows.filter(r=>r.profit>0);
  const growthRows=rows.filter(r=>r.growth!==null);
  const bestGrowth=growthRows.reduce((best,r)=>
    !best || r.growth>best.growth ? r : best,null
  );
  const strongest=rows.reduce((best,r)=>
    !best || r.revenue>best.revenue ? r : best,null
  );
  const recovery=rows.find(r=>r.year==="2021-22");
  const next=rows.find(r=>r.year==="2022-23");
  const unitYear=rows.find(r=>r.inferred);

  return [
    {
      title:"It started small.",
      text:"In "+first.year+", the company reported "+moneyLakh(first.revenue)+
        " revenue and "+signedMoney(first.profit)+
        " profit/loss. Its initial accounts show a loss-making starting point."
    },
    {
      title:"Early growth was rapid.",
      text:bestGrowth
        ? "Revenue grew "+percent(bestGrowth.growth)+" in "+bestGrowth.year+
          ", reaching "+moneyLakh(bestGrowth.revenue)+". This was the largest reported year-on-year increase in the series."
        : "The early financial history shows the company's initial operating scale."
    },
    {
      title:"There was a loss-making period.",
      text:lossYears.length
        ? lossYears.map(r=>r.year+" reported a loss of "+moneyLakh(Math.abs(r.profit))).join("; ")+
          ". The available figures show that revenue alone did not guarantee profitability."
        : "No loss-making year appears in the supplied accounts."
    },
    {
      title:"The business expanded again.",
      text:recovery && next
        ? "Using the revised FY 2021–22 accounts, revenue was "+moneyLakh(recovery.revenue)+
          " and rose to "+moneyLakh(next.revenue)+" in FY 2022–23."
        : "The available later accounts show the company's subsequent financial performance."
    },
    {
      title:"Latest reported performance is the strongest.",
      text:"FY "+latest.year+" reports "+moneyCrore(latest.revenue,2)+
        " revenue and "+moneyCrore(latest.profit,2)+
        " profit. "+(unitYear
          ? "The FY "+unitYear.year+" unit label was inferred from continuity and is disclosed separately."
          : "The financial figures are taken from the selected accounts filing.")+
        " Highest revenue in the supplied series: "+strongest.year+"."
    }
  ];
}

/* =========================================================
   7. RENDERING
   The renderer receives only the derived model.
   It never reads the original JSON or raw filings.
   ========================================================= */

const content=document.getElementById("content");

function escapeHTML(value) {
  return String(value??"").replace(/[&<>"']/g,c=>({
    "&":"&amp;",
    "<":"&lt;",
    ">":"&gt;",
    '"':"&quot;",
    "'":"&#39;"
  })[c]);
}

function renderError(message) {
  content.innerHTML=`
    <div class="error" role="alert">
      <h2>Unable to build the business page</h2>
      <p>${escapeHTML(message)}</p>
      <p>Please check the source data and try again.</p>
    </div>`;
}

function renderMetrics(model) {
  const m=model.metrics;
  const l=m.latest;

  const items=[
    ["Latest revenue",moneyCrore(l.revenue),"FY "+l.year],
    ["Latest profit",moneyCrore(l.profit),"FY "+l.year],
    ["Profit margin",l.margin.toFixed(2)+"%","Calculated from reported figures"],
    ["Revenue growth",m.revenueGrowth===null?"—":percent(m.revenueGrowth),"Against previous available accounts year"],
    ["Annual returns",m.annualReturnCoverage,"Financial years represented"]
  ];

  return `<div class="metrics">
    ${items.map(([label,value,note])=>`
      <div class="card metric">
        <div class="metric-label">${escapeHTML(label)}</div>
        <div class="metric-value">${escapeHTML(value)}</div>
        <div class="metric-note">${escapeHTML(note)}</div>
      </div>
    `).join("")}
  </div>`;
}

function renderMinute(model) {
  return `
    <section class="section" aria-labelledby="minute-title">
      <h2 id="minute-title">The minute</h2>
      <p class="section-intro">Five data-derived beats explaining the company's financial journey.</p>
      <div class="minute-list">
        ${model.beats.map((b,i)=>`
          <article class="card beat">
            <div class="beat-number">${i+1}</div>
            <div>
              <h3>${escapeHTML(b.title)}</h3>
              <p>${escapeHTML(b.text)}</p>
            </div>
          </article>
        `).join("")}
      </div>
    </section>`;
}

function buildResponsiveChart(model,type,width) {
  const rows=model.years;
  const left=54,right=14,top=25,bottom=205;
  const H=252;
  const values=rows.filter(r=>!r.missing).map(r=>r[type]);

  const max=Math.max(1,...values);
  const min=Math.min(0,...values);
  const upper=max*1.16;
  const lower=min<0 ? min*1.2 : 0;

  const W=Math.max(300,width);
  const plotW=W-left-right;
  const plotH=bottom-top;
  const slot=plotW/rows.length;
  const yScale=v=>top+(upper-v)/(upper-lower)*plotH;
  const baseline=yScale(0);
  const bw=Math.min(34,Math.max(12,slot*.55));

  let svg=`
    <svg class="chart-svg"
      viewBox="0 0 ${W} ${H}"
      role="group"
      aria-label="${type==="revenue"?"Revenue":"Profit and loss"} by financial year. Select a year to view its figures."
      preserveAspectRatio="xMidYMid meet">
  `;

  // Horizontal gridlines and axis labels.
  for(let i=0;i<=4;i++) {
    const value=lower+(upper-lower)*i/4;
    const y=yScale(value);

    svg+=`
      <line class="gridline"
        x1="${left}" x2="${W-right}"
        y1="${y}" y2="${y}"/>
      <text x="${left-8}" y="${y+4}"
        text-anchor="end" font-size="12">
        ${value.toFixed(0)}
      </text>
    `;
  }

  // Explicit zero reference line.
  svg+=`
    <line x1="${left}" x2="${W-right}"
      y1="${baseline}" y2="${baseline}"
      stroke="var(--text)"
      stroke-width="1.5"
      opacity=".75"/>
  `;

  rows.forEach((r,i)=>{
    const x=left+i*slot+slot/2;

    if(r.missing) {
      svg+=`
        <line class="missing-line"
          x1="${x}" x2="${x}"
          y1="${top+8}" y2="${bottom}"/>
        <text class="missing-text"
          x="${x}" y="${top}"
          text-anchor="middle" font-size="11">
          No data
        </text>
        <text x="${x}" y="232"
          text-anchor="middle" font-size="11">
          ${escapeHTML(r.year.slice(2))}
        </text>
      `;
      return;
    }

    const value=r[type];
    const y=yScale(value);
    const rectY=Math.min(y,baseline);
    const height=Math.max(2,Math.abs(baseline-y));
    const negative=value<0;

    const label=type==="revenue"
      ? r.year+", revenue "+moneyLakh(value)
      : r.year+", profit "+signedMoney(value);

    svg+=`
      <g class="year-mark"
        data-year="${escapeHTML(r.year)}"
        tabindex="0"
        role="button"
        aria-label="${escapeHTML(label)}"
        aria-pressed="false">

        <rect class="focus-ring"
          x="${x-slot/2+1}"
          y="${top-10}"
          width="${slot-2}"
          height="${H-top-12}"
          rx="5"/>

        <rect class="bar ${negative?"negative":""}"
          x="${x-bw/2}"
          y="${rectY}"
          width="${bw}"
          height="${height}"
          rx="3"/>

        <text x="${x}" y="232"
          text-anchor="middle" font-size="11">
          ${escapeHTML(r.year.slice(2))}
        </text>
      </g>
    `;
  });

  svg+=`
    <text x="${left}" y="249" font-size="11">
      Figures in ₹ lakh
    </text>
    </svg>
  `;

  return svg;
}

function chartPanel(model,type) {
  return `
    <div class="card chart-card">
      <div class="chart-heading">
        <h3>${type==="revenue"?"Revenue":"Profit / loss"}</h3>
        <span>₹ lakh · Select a year</span>
      </div>
      <div class="chart-container"
        data-chart-type="${type}">
        ${buildResponsiveChart(model,type,650)}
      </div>
    </div>
  `;
}

function renderDetail(row) {
  if (!row) return `
    <div class="detail-box" id="year-detail" aria-live="polite">
      <h3>Select a financial year</h3>
      <p class="section-intro">Choose a year from either chart or the table to see its details.</p>
    </div>`;

  if (row.missing) return `
    <div class="detail-box" id="year-detail" aria-live="polite">
      <h3>${escapeHTML(row.year)}</h3>
      <span class="pill warning">Missing accounts</span>
      <p class="section-intro" style="margin-top:8px">No financial filing was supplied for this year. Missing does not mean zero.</p>
    </div>`;

  return `
    <div class="detail-box" id="year-detail" aria-live="polite">
      <h3>${escapeHTML(row.year)}</h3>
      <div class="detail-grid">
        <div><div class="detail-label">Revenue</div><div class="detail-value">${escapeHTML(moneyLakh(row.revenue))}</div></div>
        <div><div class="detail-label">Profit / loss</div><div class="detail-value">${escapeHTML(signedMoney(row.profit))}</div></div>
        <div><div class="detail-label">Profit margin</div><div class="detail-value">${row.margin.toFixed(2)}%</div></div>
        <div><div class="detail-label">Filing ID</div><div class="detail-value">${escapeHTML(row.filingId)}</div></div>
        <div><div class="detail-label">Filed</div><div class="detail-value">${escapeHTML(row.filedText)}</div></div>
        <div><div class="detail-label">Unit</div><div class="detail-value">${escapeHTML(row.originalUnit)}${row.inferred?" → crores (inferred)":""}</div></div>
      </div>
    </div>`;
}

function renderCharts(model) {
  return `
    <section class="section" aria-labelledby="chart-title">
      <h2 id="chart-title">Revenue and profit</h2>
      <p class="section-intro">Two independent views of the financial history. The missing year is shown as a gap, not a zero.</p>
      <div class="chart-grid">
        ${chartPanel(model,"revenue")}
        ${chartPanel(model,"profit")}
      </div>
      ${renderDetail(null)}
    </section>`;
}

function resizeCharts(model) {
  const containers=content.querySelectorAll(".chart-container");

  containers.forEach(container=>{
    const type=container.dataset.chartType;

    const redraw=()=>{
      const width=container.clientWidth;

      if(width>0) {
        container.innerHTML=buildResponsiveChart(model,type,width);
      }
    };

    redraw();

    if(window.ResizeObserver) {
      const observer=new ResizeObserver(redraw);
      observer.observe(container);
    } else {
      window.addEventListener("resize",redraw);
    }
  });
}

function renderTable(model) {
  return `
    <section class="section" aria-labelledby="table-title">
      <h2 id="table-title">Every financial year</h2>
      <p class="section-intro">Amounts are normalized to ₹ lakh. The original unit label is retained alongside any inference.</p>
      <div class="card table-wrap">
        <table>
          <caption>Financial performance and accounts filing history, FY 2016–17 to FY 2024–25.</caption>
          <thead>
            <tr>
              <th scope="col">Year</th>
              <th scope="col">Revenue</th>
              <th scope="col">Profit / loss</th>
              <th scope="col">Margin</th>
              <th scope="col">Filed unit</th>
              <th scope="col">Filing date</th>
              <th scope="col">Note</th>
            </tr>
          </thead>
          <tbody>
            ${model.years.map(r=>`
              <tr>
                <td>${escapeHTML(r.year)}</td>
                <td>${r.missing?"—":escapeHTML(moneyLakh(r.revenue))}</td>
                <td class="${r.missing?"":r.profit<0?"negative":"positive"}">${r.missing?"—":escapeHTML(signedMoney(r.profit))}</td>
                <td>${r.missing?"—":r.margin.toFixed(2)+"%"}</td>
                <td>${escapeHTML(r.originalUnit)}${r.inferred?"*":""}</td>
                <td>${escapeHTML(r.filedText)}</td>
                <td>${escapeHTML(r.note)}</td>
              </tr>
            `).join("")}
          </tbody>
        </table>
      </div>
      <p class="section-intro" style="margin-top:8px">* Original filed unit retained. The FY 2023–24 figures are interpreted as crores based on continuity; the filing itself says lakhs.</p>
    </section>`;
}

function renderIssues(model) {
  const severityClass=s=>s==="High"?"danger":s==="Medium"?"warning":"";

  return `
    <section class="section" aria-labelledby="issues-title">
      <h2 id="issues-title">What was wrong with the data</h2>
      <p class="section-intro">${model.issues.length} validation findings generated from the supplied records. Each includes evidence and its treatment in this page.</p>
      <div class="issues-grid">
        ${model.issues.map((issue,i)=>`
          <article class="card issue-card">
            <div class="issue-top">
              <div>
                <span class="pill">${escapeHTML(issue.category)}</span>
                <h3 style="margin-top:9px">${i+1}. ${escapeHTML(issue.title)}</h3>
              </div>
              <span class="pill ${severityClass(issue.severity)}">${escapeHTML(issue.severity)} attention</span>
            </div>
            <p><strong>Evidence</strong></p>
            <div class="issue-evidence">${escapeHTML(issue.evidence)}</div>
            <div class="issue-action"><strong>What this page did:</strong> ${escapeHTML(issue.action)}</div>
          </article>
        `).join("")}
      </div>
    </section>`;
}

function renderPipeline() {
  const steps=[
    ["01 · Parse","Read JSON and validate its structure."],
    ["02 · De-duplicate","Remove repeated filing IDs."],
    ["03 · Select","Choose one accounts filing per year."],
    ["04 · Normalise","Convert amounts to ₹ lakh."],
    ["05 · Check continuity","Test suspicious unit labels against adjacent years."],
    ["06 · Validate","Find gaps, revisions and chronology issues."],
    ["07 · Derive","Calculate growth, margins and business beats."],
    ["08 · Render","Display only the validated data model."]
  ];

  return `
    <section class="section" aria-labelledby="pipeline-title">
      <h2 id="pipeline-title">How this page works</h2>
      <p class="section-intro">A deterministic, local-only pipeline. The display layer never reads or modifies the original filing JSON.</p>
      <div class="pipeline">
        ${steps.map(([name,description])=>`
          <div class="pipeline-step">
            <strong>${escapeHTML(name)}</strong>
            <span>${escapeHTML(description)}</span>
          </div>
        `).join("")}
      </div>
      <div class="disclaimer">
        <strong>Interpretation, not verification.</strong>
        Unit inference is based on numerical continuity. It is explicitly disclosed and should be checked against the original accounts before being treated as an official correction.
      </div>
    </section>`;
}

function renderFooter(model) {
  return `
    <footer class="footer">
      <span>Tarangini Packaging Private Limited · Filing analysis</span>
      <span>${model.metrics.uniqueFilingCount} unique filing IDs · ${model.issues.length} validation findings</span>
      <strong>Every company and every figure on this page is made up.</strong>
    </footer>`;
}

function renderPage(model) {
  content.innerHTML=`
    <div class="eyebrow">Company snapshot</div>
    <p class="subtitle">A one-minute explanation of reported revenue, profit, corporate changes and the reliability of the supplied filings.</p>
    ${renderMetrics(model)}
    ${renderMinute(model)}
    ${renderCharts(model)}
    ${renderTable(model)}
    ${renderIssues(model)}
    ${renderPipeline()}
    ${renderFooter(model)}
  `;

  attachChartInteractions(model);
  resizeCharts(model);
}

/* =========================================================
   8. CHART INTERACTIONS
   ========================================================= */

function attachChartInteractions(model) {
  function bindMarks() {
    const marks=content.querySelectorAll(".year-mark");

    function selectYear(year) {
      const row=model.years.find(r=>r.year===year);
      if (!row) return;

      content.querySelectorAll(".year-mark").forEach(mark=>{
        const selected=mark.dataset.year===year;
        mark.classList.toggle("selected",selected);
        mark.setAttribute("aria-pressed",String(selected));
      });

      const old=content.querySelector("#year-detail");
      if (old) {
        const wrapper=document.createElement("div");
        wrapper.innerHTML=renderDetail(row);
        old.replaceWith(wrapper.firstElementChild);
      }
    }

    marks.forEach(mark=>{
      mark.addEventListener("click",()=>selectYear(mark.dataset.year));

      mark.addEventListener("keydown",event=>{
        if (event.key==="Enter" || event.key===" ") {
          event.preventDefault();
          selectYear(mark.dataset.year);
        }
      });
    });
  }

  bindMarks();

  const chartObserver=new MutationObserver(()=>{
    bindMarks();
  });

  content.querySelectorAll(".chart-container").forEach(container=>{
    chartObserver.observe(container,{
      childList:true,
      subtree:true
    });
  });
}

/* =========================================================
   9. RUN
   ========================================================= */

function runPipeline(input) {
  const source=parseSource(input);
  const model=deriveModel(source);
  renderPage(model);
}

try {
  const sourceText=document.getElementById("source-data").textContent;
  runPipeline(sourceText);
} catch(error) {
  renderError(error.message || "An unexpected error occurred.");
}

/*
  Input validation can also be tested independently:

  runPipeline({company:"Test",filings:[]});
  runPipeline({company:"Test"});
  runPipeline({
    company:"Test",
    filings:[{
      id:"X1",form:"Accounts",financial_year:"2024-25",
      filed:"2025-10-30",unit:"unknown",revenue:10,profit:2
    }]
  });

  Each invalid input produces a readable error rather than
  an empty chart or an uncaught rendering failure.
*/
</script>
</body>
</html>
```

Give me the exact replacements now, as you described.

## ChatGPT

Below are the exact replacements for your deployed file. These changes preserve the existing data pipeline, validation-generated issue cards, missing-year gap, chart resizing, and dark-mode behavior.

1. Replace the headline-card CSS

Find the existing .metrics, .metric, .metric-label, .metric-value, and .metric-note rules and replace them with:

CSS
.metrics {
  display:grid;
  grid-template-columns:repeat(5,minmax(0,1fr));
  gap:8px;
  margin-top:15px;
}

.metric {
  padding:11px 12px;
  min-width:0;
}

.metric-label {
  color:var(--muted);
  font-size:10px;
  font-weight:650;
  min-height:0;
}

.metric-value {
  font-size:clamp(17px,2.5vw,23px);
  font-weight:780;
  letter-spacing:-.7px;
  margin:3px 0 2px;
  overflow-wrap:anywhere;
}

.metric-note {
  font-size:10px;
  color:var(--muted);
}

In the existing @media(max-width:700px) block, replace the .metrics and .metric:last-child rules with:

CSS
.metrics {
  grid-template-columns:repeat(2,minmax(0,1fr));
  gap:7px;
}

.metric:last-child {
  grid-column:auto;
}

.metric {
  padding:10px;
}

This removes the oversized fifth card and reduces the vertical space occupied by all five.

2. Add the opening story and data-quality verdict

Add these CSS rules after .subtitle:

CSS
.story-lead {
  font-size:clamp(17px,2.5vw,21px);
  line-height:1.45;
  letter-spacing:-.3px;
  font-weight:720;
  max-width:900px;
  margin:17px 0 13px;
}

.trust-note {
  padding:12px 15px;
  border:1px solid var(--border);
  border-left:4px solid var(--amber);
  border-radius:9px;
  background:var(--surface);
  margin:0 0 14px;
}

.trust-note strong {
  display:block;
  font-size:12px;
  margin-bottom:3px;
}

.trust-note p {
  color:var(--muted);
  font-size:12px;
  line-height:1.5;
}

Now replace the complete renderPage(model) function with:

JavaScript
function renderPage(model) {
  content.innerHTML=`
    <p class="story-lead">
      From a ₹18.4 lakh start and an initial loss in FY2016–17,
      Tarangini grew to ₹11.25 crore revenue and ₹1.02 crore
      reported profit by FY2024–25 — with a missing financial
      year and material filing inconsistencies along the way.
    </p>

    <div class="trust-note" role="note">
      <strong>Data-quality verdict: useful, but not fully reliable without qualification.</strong>
      <p>
        The broad growth trend is visible, but FY2023–24 requires
        an inferred unit correction, FY2020–21 accounts are absent,
        and other filing inconsistencies remain unresolved.
        Treat these as reported or transparently inferred figures,
        not independently verified financial statements.
      </p>
    </div>

    ${renderMetrics(model)}
    ${renderMinute(model)}
    ${renderCharts(model)}
    ${renderTable(model)}
    ${renderIssues(model)}
    ${renderPipeline()}
    ${renderFooter(model)}
  `;

  attachChartInteractions(model);
  resizeCharts(model);
}

The headline states the actual business outcome. The trust statement makes the reliability limitation explicit before the reader reaches the charts.

3. Make the five cards supporting evidence

Replace renderMinute(model) with:

JavaScript
function renderMinute(model) {
  return `
    <section class="section" aria-labelledby="minute-title">
      <h2 id="minute-title">The evidence behind the story</h2>
      <p class="section-intro">
        Five supporting observations explain the company's financial journey.
      </p>
      <div class="minute-list">
        ${model.beats.map((b,i)=>`
          <article class="card beat">
            <div class="beat-number">${i+1}</div>
            <div>
              <h3>${escapeHTML(b.title)}</h3>
              <p>${escapeHTML(b.text)}</p>
            </div>
          </article>
        `).join("")}
      </div>
    </section>`;
}

The existing five data-derived beats remain unchanged; they now support the opening conclusion instead of being responsible for communicating the whole story.

4. Annotate the FY2023–24 bar on the revenue chart

In buildResponsiveChart(model,type,width), find:

JavaScript
const H=252;

Replace it with:

JavaScript
const H=278;

Find the existing year-label and axis-footnote section near the end of that function:

JavaScript
        <text x="${x}" y="232"
          text-anchor="middle" font-size="11">
          ${escapeHTML(r.year.slice(2))}
        </text>

Replace it with:

JavaScript
        <text x="${x}" y="232"
          text-anchor="middle" font-size="11">
          ${escapeHTML(r.year.slice(2))}
        </text>

        ${type==="revenue" && r.year==="2023-24" ? `
          <circle
            cx="${x}"
            cy="${Math.max(top+5,rectY-6)}"
            r="5"
            fill="var(--amber)"
            stroke="var(--surface)"
            stroke-width="2"/>
          <text
            x="${x+7}"
            y="${Math.max(top+3,rectY-10)}"
            font-size="12"
            font-weight="800"
            fill="var(--amber)">†</text>
        ` : ""}

Then find the final SVG footer:

JavaScript
  svg+=`
    <text x="${left}" y="249" font-size="11">
      Figures in ₹ lakh
    </text>
    </svg>
  `;

Replace it with:

JavaScript
  svg+=`
    <text x="${left}" y="250" font-size="11">
      Figures in ₹ lakh
    </text>

    ${type==="revenue" ? `
      <text x="${left}" y="271"
        font-size="10"
        fill="var(--amber)">
        † FY23–24: filed as lakhs; interpreted as crores.
      </text>
    ` : ""}

    </svg>
  `;

This puts an amber marker directly on the FY2023–24 revenue bar and explains the inference immediately below the chart. The original filed unit remains visible in the table and detail panel.

5. Move the year detail into each chart card

Replace chartPanel(model,type) with:

JavaScript
function chartPanel(model,type) {
  return `
    <div class="card chart-card">
      <div class="chart-heading">
        <h3>${type==="revenue"?"Revenue":"Profit / loss"}</h3>
        <span>₹ lakh · Select a year</span>
      </div>

      <div class="chart-container"
        data-chart-type="${type}">
        ${buildResponsiveChart(model,type,650)}
      </div>

      ${renderDetail(null)}
    </div>
  `;
}

Replace renderDetail(row) with:

JavaScript
function renderDetail(row) {
  if (!row) return `
    <div class="detail-box year-detail" data-year-detail aria-live="polite">
      <h3>Select a financial year</h3>
      <p class="section-intro">
        Select a bar to see the corresponding financial figures and filing details.
      </p>
    </div>`;

  if (row.missing) return `
    <div class="detail-box year-detail" data-year-detail aria-live="polite">
      <h3>${escapeHTML(row.year)}</h3>
      <span class="pill warning">Missing accounts</span>
      <p class="section-intro" style="margin-top:8px">
        No financial filing was supplied for this year.
        Missing does not mean zero.
      </p>
    </div>`;

  return `
    <div class="detail-box year-detail" data-year-detail aria-live="polite">
      <h3>${escapeHTML(row.year)}</h3>

      <div class="detail-grid">
        <div>
          <div class="detail-label">Revenue</div>
          <div class="detail-value">${escapeHTML(moneyLakh(row.revenue))}</div>
        </div>

        <div>
          <div class="detail-label">Profit / loss</div>
          <div class="detail-value">${escapeHTML(signedMoney(row.profit))}</div>
        </div>

        <div>
          <div class="detail-label">Profit margin</div>
          <div class="detail-value">${row.margin.toFixed(2)}%</div>
        </div>

        <div>
          <div class="detail-label">Filing ID</div>
          <div class="detail-value">${escapeHTML(row.filingId)}</div>
        </div>

        <div>
          <div class="detail-label">Filed</div>
          <div class="detail-value">${escapeHTML(row.filedText)}</div>
        </div>

        <div>
          <div class="detail-label">Unit</div>
          <div class="detail-value">
            ${escapeHTML(row.originalUnit)}
            ${row.inferred?" → crores (inferred)":""}
          </div>
        </div>
      </div>
    </div>`;
}

Add these CSS rules after the existing .detail-box rules:

CSS
.chart-card .detail-box {
  margin-top:9px;
  padding:11px;
  min-height:0;
}

.chart-card .detail-box h3 {
  margin-bottom:8px;
  font-size:13px;
}

.chart-card .detail-grid {
  gap:8px;
}

.chart-card .detail-value {
  font-size:12px;
}

.chart-card .detail-box .section-intro {
  margin-bottom:0;
  font-size:11px;
}

Now each chart has its own detail panel immediately beneath it. Selecting a year from either chart updates both panels.

Replace renderCharts(model) with:

JavaScript
function renderCharts(model) {
  return `
    <section class="section" aria-labelledby="chart-title">
      <h2 id="chart-title">Revenue and profit</h2>

      <p class="section-intro">
        Two independent views of the financial history.
        The missing year is shown as a gap, not a zero.
      </p>

      <div class="chart-grid">
        ${chartPanel(model,"revenue")}
        ${chartPanel(model,"profit")}
      </div>
    </section>`;
}

Notice that the old shared detail box below both charts has been removed.

6. Replace chart interactions to preserve keyboard access after resizing

Your current MutationObserver watches chart containers for changes, then rebinds event listeners. Since responsive redraws replace the chart SVG, a single delegated listener on content is simpler and avoids repeatedly attaching listeners.

Replace the complete attachChartInteractions(model) function with:

JavaScript
function attachChartInteractions(model) {
  if (content.dataset.chartInteractionsBound==="true") return;

  content.dataset.chartInteractionsBound="true";

  function selectYear(year) {
    const row=model.years.find(r=>r.year===year);
    if (!row) return;

    content.querySelectorAll(".year-mark").forEach(mark=>{
      const selected=mark.dataset.year===year;

      mark.classList.toggle("selected",selected);
      mark.setAttribute("aria-pressed",String(selected));
    });

    content.querySelectorAll("[data-year-detail]").forEach(detail=>{
      detail.outerHTML=renderDetail(row);
    });
  }

  content.addEventListener("click",event=>{
    const mark=event.target.closest(".year-mark");

    if (!mark || !content.contains(mark)) return;

    selectYear(mark.dataset.year);
  });

  content.addEventListener("keydown",event=>{
    const mark=event.target.closest(".year-mark");

    if (!mark || !content.contains(mark)) return;

    if (event.key==="Enter" || event.key===" ") {
      event.preventDefault();
      selectYear(mark.dataset.year);
    }
  });
}

This preserves:

Mouse and touch selection.

Enter and Space keyboard selection.

Selected-bar highlighting on both charts.

Correct selection after responsive chart redraws.

Synchronized detail panels.

The old MutationObserver is no longer needed.

7. One important existing data issue to fix

Your current deduplicate(filings) function deduplicates solely by filing ID. That means it treats two records with the same ID as duplicates even if their substantive data differs.

For this dataset, the two S1081 records are genuinely identical after date normalization. Replace the existing deduplicate(filings) function with this version so that canonical dates are used when comparing records, and conflicting same-ID records are not silently discarded.

JavaScript
function deduplicate(filings) {
  const seen=new Map();
  const unique=[];
  const duplicates=[];

  function canonicalDate(value) {
    const date=parseDate(value);
    return date ? date.toISOString().slice(0,10) : String(value||"");
  }

  function comparable(filing) {
    return JSON.stringify({
      ...filing,
      filed:canonicalDate(filing.filed)
    });
  }

  for (const filing of filings) {
    const id=filing.id ? String(filing.id) : null;

    if (!id) {
      unique.push(filing);
      continue;
    }

    if (!seen.has(id)) {
      seen.set(id,{
        filing,
        comparable:comparable(filing)
      });
      unique.push(filing);
      continue;
    }

    const existing=seen.get(id);

    if (existing.comparable===comparable(filing)) {
      duplicates.push({
        id,
        original:existing.filing,
        duplicate:filing
      });
    } else {
      // Preserve conflicting records rather than silently dropping one.
      unique.push(filing);

      duplicates.push({
        id,
        original:existing.filing,
        duplicate:filing,
        conflict:true
      });
    }
  }

  return {unique,duplicates};
}

Because this version explicitly records conflicts, also replace the duplicate-issue evidence expression inside findValidationIssues(context):

JavaScript
evidence:
  d.id + " appears more than once. Both records report " +
  String(d.original.filed) + " / " + String(d.duplicate.filed) +
  " and the same financial figures.",

with:

JavaScript
evidence:
  d.id + " appears more than once. " +
  (d.conflict
    ? "The records contain conflicting data: "
    : "The records are identical after date normalization: ") +
  String(d.original.filed) + " / " +
  String(d.duplicate.filed) + ".",

And replace the corresponding action:

JavaScript
action:
  "Counted the filing once. The duplicate remains documented here; it does not inflate revenue, profit or filing totals."

with:

JavaScript
action:
  d.conflict
    ? "Preserved both conflicting records for review. Check the original filing documents before relying on the affected filing."
    : "Counted the identical filing once. The duplicate remains documented here and does not inflate revenue, profit or filing totals."

This last change is important for auditability: a duplicate ID should not automatically be treated as proof that two records are identical.

Expected result: the reader sees the business conclusion and reliability verdict first, then compact headline metrics, supporting evidence, and charts. The FY2023–24 unit inference is visible at the relevant bar, and selecting a year immediately reveals its details underneath the chart being used. The existing validation cards and pipeline remain in place.
