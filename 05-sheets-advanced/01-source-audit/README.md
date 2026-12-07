# 01 - Audit the Source Register

Seri Maju Projects runs three small projects, PJ-A, PJ-B and PJ-C, and every item they buy goes on one procurement register. Aina Rahman, the coordinator, wants a spending analysis from it by Friday: totals by project and status, lookups against the rate list, a pivot and a dashboard. She's been caught out before by an analysis built on a register nobody checked, so before anyone writes a SUMIFS she wants to know the data can be trusted. Six more order lines have also come in by email from the teams since the register was exported, and a couple of them look odd. In this lab you check the register, keep an untouched copy of it, write down the rules every row must follow, and decide what should happen to each of the six new lines.

<!-- Timing split is a written target, not yet piloted with learners. Validation state lives in planning/VALIDATION-STATUS.md. -->

**Estimated time:** 45 minutes, planned as 5 explanation, 25 guided build and 15 independent practice.

**Your result:** `GW - Sheets Advanced - Analysis` with the 24 supplied orders untouched on **Orders**, a protected **Source Snapshot**, a **Data Contract** tab with the rules and live checks, an **Audit Intake** tab with a decision for each new line, and an empty **Analysis** tab ready for Lab 02.

> **You'll practise:** saving an Excel file as Google Sheets, duplicating and protecting a tab, checking a dataset with COUNTA, COUNTUNIQUE, COUNT and COUNTIF, testing values with ISNUMBER, and deciding what to do with a doubtful record.

---

## What You Will Learn

- Say what one row of a dataset represents and which field identifies it
- Check a register for blanks, duplicates, text in number columns and unknown codes
- Keep the supplied data safe before you start analysing it
- Decide, with a reason, whether a doubtful record goes in, gets fixed or waits for an answer

## Before You Begin

> **Download:** [ProcurementRegister.xlsx](../../shared/sample-files/ProcurementRegister.xlsx) and save it on your computer. It has two tabs: **Orders**, with 24 fictional order lines in rows 2 to 25, and **Rates**, with six item codes and their unit costs in rows 2 to 7.

**How the workbook comes together:**

**Orders** (the supplied register) > **Rates** (the price list) > **Source Snapshot** (an untouched copy) > **Data Contract** (the rules and checks) > **Audit Intake** (the six new lines) > **Analysis** (empty, for Lab 02)

You don't change a single value on **Orders** or **Rates** in this lab. Every later lab counts on those 24 lines being exactly as supplied.

## Topics

**What one row is.** Before you total anything, you need to know what a row stands for. On **Orders**, one row is one order line: one item code, ordered for one project, in one practice week. It isn't a project subtotal and it isn't a real purchase. If you don't know what a row is, you can't tell whether a total double-counts.

**The key.** **OrderID** is the field that names a row, the same way a TaskID named a task in the Foundation course. It has to be filled in and it has to be unique. Two rows with the same OrderID come in two kinds: a *repeat* (every field identical, so someone sent it twice) and a *conflict* (same ID, different values, so you don't know which one is right). A repeat is harmless to leave out. A conflict needs a question.

**Valid isn't the same as counted.** A cancelled order is perfectly good data: it really was cancelled. Whether it counts in a total depends on the question you're asking, and that's Lab 02's job. So you never delete a cancelled row to "clean" the register.

**Week isn't a date.** **Week** is a practice index from 1 to 4. The pilot start date hasn't been agreed, so don't turn weeks into dates.

---

## 1.1 Upload the Register and Save It as Google Sheets

1. Open [Google Drive](https://drive.google.com). Click **New**, then **New folder**. Type `GW - Sheets Advanced - Practice` and click **Create**.
2. Double-click the folder to open it. Click **New**, then **File upload**, choose `ProcurementRegister.xlsx` and click **Open**.
3. When the upload finishes, double-click **ProcurementRegister.xlsx**. It opens in Sheets with a **.XLSX** badge next to its name.
4. Click **File**, then **Save as Google Sheets**. A new file opens without the badge.
5. Click the file name at the top left, type `GW - Sheets Advanced - Analysis` and press **Enter**.

<!-- CAPTURE: c05-01-01-native-copy-orders-and-rates-tabs.png - full window, renamed native file, Orders tab open, Orders and Rates tabs visible. -->

**Check:** the file is called **GW - Sheets Advanced - Analysis**, there's no **.XLSX** badge, and there are two tabs at the bottom, **Orders** and **Rates**. The Excel original is still in the folder, unchanged.

---

## 1.2 Look at What You've Been Given

1. On **Orders**, click the name box (top left, above column **A**), type `A1:I1` and press **Enter**. These are the nine headings: **OrderID**, **Project**, **Team**, **ItemCode**, **Quantity**, **UnitCost**, **Status**, **Week** and **Description**.
2. Click **A1**, then press **Ctrl+Down arrow** (on a Mac, **Cmd+Down arrow**). The cursor stops at **A25**, the last order, **PO024**.
3. Read across row 2: **PO001** is two **IT01** display adapters at 45 each for **PJ-A**, delivered in week 1. That's one order line.
4. Click the **Rates** tab. Column **A** holds the six item codes, **IT01** to **IT06**, with each item's name, unit cost and category beside it.
5. Click back on the **Orders** tab.

<!-- CAPTURE: c05-01-02-orders-headings-and-last-row.png - full window, Orders with A1:I1 selected and A25 visible. -->

Columns **J** and **K** are empty apart from a "Fictional training data" note in **K1**. Leave them for now: Lab 02 builds its calculations there.

**Check:** you can say what row 2 means in plain words, and which column names each row.

---

## 1.3 Keep an Untouched Copy

Once you start adding calculations, it gets harder to tell what was supplied and what you changed. A copy made now, before anything changes, settles that later.

1. Right-click the **Orders** tab at the bottom of the screen and choose **Duplicate**. A tab called **Copy of Orders** appears.
2. Right-click **Copy of Orders**, choose **Rename**, type `Source Snapshot` and press **Enter**.
3. Right-click **Source Snapshot** again and choose **Protect sheet**. The **Protected sheets and ranges** panel opens on the right.
4. Click **Set permissions**. Choose **Show a warning when editing this range** and click **Done**. Close the panel.
5. Click **+** (Add sheet, at the bottom left). Rename the new tab `Analysis`. Leave it empty: Lab 02 builds its summaries there.

<!-- CAPTURE: c05-01-03-source-snapshot-protected-and-analysis-tab.png - full window, Source Snapshot open with the protection panel or lock icon on the tab, Analysis tab visible. -->

> **Tip:** a warning doesn't stop you editing, it just asks "are you sure?". That's enough to stop an accidental change, and you can still restore from the snapshot later if you need to.

**Check:** the tabs read **Orders**, **Rates**, **Source Snapshot** and **Analysis**. Typing in any cell on **Source Snapshot** brings up a warning (click **Cancel**).

---

## 1.4 Write the Data Contract

A data contract is a short list of rules that every row must follow. Writing it down turns "this looks fine" into something you can check.

1. Click **+** (Add sheet) and rename the new tab `Data Contract`.
2. Copy the block below, click **A1** on **Data Contract** and press **Ctrl+V**. It fills **A1:B9**: a heading, two column labels and seven rules.

```text
Data Contract	Orders A1:I25
Field	Rule
One row	One order line: one item code ordered for one project in one practice week
OrderID	Filled in on every row, and no two rows share it
ItemCode	Must be one of the codes in Rates column A
Quantity	A number, 0 or more. 0 is allowed: a line kept open with nothing ordered yet
UnitCost	A number
Status	Delivered, Pending or Cancelled. Cancelled rows stay in the register
Week	A practice week from 1 to 4, not a calendar date
```

3. Select **A2:B2** and press **Ctrl+B** for bold.
4. Select **B3:B9**, click **Format**, then **Wrapping**, then **Wrap**, so each rule is readable.

<!-- CAPTURE: c05-01-04-data-contract-rules.png - full window, Data Contract with A1:B9 filled and wrapped. -->

**Check:** **Data Contract** has seven rules in **A3:B9**, starting with **One row** and ending with **Week**.

---

## 1.5 Check Orders Against the Contract

Now you test each rule with a formula. If a rule fails, the number shows it straight away, and it keeps showing it if someone changes the data later.

1. Copy the block below, click **A11** on **Data Contract** and press **Ctrl+V**. It fills **A11:B20**: a heading row, nine check labels, and the result you expect for each in column **B**. Column **C** is where your formulas go.

```text
Baseline checks	Expected	Result
Order lines	24
Unique OrderIDs	24
Blank OrderIDs	0
Numeric quantities	24
Numeric unit costs	24
Item codes not in Rates	0
Status outside the list	0
Unique codes in Rates	6
Cancelled orders	6
```

2. Click **C12** and type the first formula below, then press **Enter**. The cursor moves to **C13**: type the next one, and so on down to **C20**.

```text
=COUNTA(Orders!A2:A25)
```

```text
=COUNTUNIQUE(Orders!A2:A25)
```

```text
=COUNTBLANK(Orders!A2:A25)
```

```text
=COUNT(Orders!E2:E25)
```

```text
=COUNT(Orders!F2:F25)
```

```text
=SUMPRODUCT(--(COUNTIF(Rates!A2:A7,Orders!D2:D25)=0))
```

```text
=COUNTA(Orders!G2:G25)-COUNTIF(Orders!G2:G25,"Delivered")-COUNTIF(Orders!G2:G25,"Pending")-COUNTIF(Orders!G2:G25,"Cancelled")
```

```text
=COUNTUNIQUE(Rates!A2:A7)
```

```text
=COUNTIF(Orders!G2:G25,"Cancelled")
```

3. Compare column **C** with column **B**, row by row.

**How the less obvious ones work.** **COUNT** counts only numbers, so a quantity typed as text would make **C15** smaller than 24. In **C17**, `COUNTIF(Rates!A2:A7, ...)` looks up each order's item code in **Rates**; any code it can't find scores 0, and **SUMPRODUCT** adds up how many did. **C18** takes the three allowed statuses away from the total, so anything spelt differently (such as `Canceled`) is what's left.

<!-- CAPTURE: c05-01-05-baseline-checks-all-match.png - full window, Data Contract with A11:C20 and the nine results in C12:C20. -->

<details markdown="1">
<summary>What should you see?</summary>

Every result in **C12:C20** matches column **B**: 24, 24, 0, 24, 24, 0, 0, 6 and 6. The register follows every rule in the contract. **C20** also tells you the six cancelled orders are still there, which is what the contract says should happen.

</details>

**Check:** all nine results in column **C** match column **B**.

---

## 1.6 Bring In the Six New Lines

The six lines that arrived by email go on their own tab, not into **Orders**. That way the 24-line baseline stays exactly as supplied, and you can still see what each team actually sent.

1. Click **+** (Add sheet) and rename the new tab `Audit Intake`.
2. Copy the block below, click **A1** on **Audit Intake** and press **Ctrl+V**. It fills **A1:O7**. Column **A** numbers the lines 1 to 6, so you can talk about line 2 even though it has no OrderID. Columns **K** to **O** have headings only; you fill them in.

```text
Line	OrderID	Project	Team	ItemCode	Quantity	UnitCost	Status	Week	Description	ID already in Orders	Item in Rates	Quantity is a number	Issue	Decision
1	PO001	PJ-A	Planning	IT01	3	45	Delivered	1	Display adapter for briefing
2		PJ-B	Procurement	IT02	5	12	Pending	2	Training notebook for pilot team
3	PO025	PJ-C	Planning	IT99	2	20	Pending	4	Projector stand for briefing
4	PO026	PJ-B	Site Coordination	IT03	four	30	Pending	3	Cable pack for review session
5	PO027	PJ-A	Procurement	IT06	0	8	Pending	2	Quick guide, reprint not needed yet
6	PO028	PJ-C	Procurement	IT05	4	25	Cancelled	4	Desk sign for pilot team
```

3. Click **K2** and type `=COUNTIF(Orders!$A$2:$A$25,B2)`. Press **Tab**.
4. In **L2**, type `=COUNTIF(Rates!$A$2:$A$7,E2)`. Press **Tab**.
5. In **M2**, type `=ISNUMBER(F2)`. Press **Enter**.
6. Click the name box, type `K2:M7` and press **Enter**. Press **Ctrl+D** (on a Mac, **Cmd+D**) to fill the three formulas down to row 7.

The **$** signs keep the **Orders** and **Rates** ranges fixed as the formulas fill down, while **B2**, **E2** and **F2** move to each new row.

<!-- CAPTURE: c05-01-06-audit-intake-check-columns.png - full window, Audit Intake with A1:O7, K2:M7 filled, N and O empty. -->

<details markdown="1">
<summary>What should you see?</summary>

<div data-no-copy></div>

| Line | ID already in Orders | Item in Rates | Quantity is a number |
|---|---|---|---|
| 1 | 1 | 1 | TRUE |
| 2 | 0 | 1 | TRUE |
| 3 | 0 | 0 | TRUE |
| 4 | 0 | 1 | FALSE |
| 5 | 0 | 1 | TRUE |
| 6 | 0 | 1 | TRUE |

Line 1's ID is already used in **Orders**. Line 3's item code isn't in **Rates**. Line 4's quantity is text, and sits on the left of its cell. Line 2 shows 0 in column **K**, but that's because it has no ID at all, which the formula can't tell you: you can see it in **B3**.

</details>

**Check:** **K2:M7** match the table above.

---

## 1.7 Decide What Happens to Each Line

The formulas found the problems. Deciding what to do about them is your job, and it's the part of the lab that matters most. For each line, use one of three decisions:

- **Ready to add**: it follows the contract as it stands
- **Ready after a fix**: the right value is obvious from the line itself; say what you'd change
- **Hold: ask the team**: you can't tell what's right without asking; say what you'd ask

1. Click the **Orders** tab, click the name box, type `A2` and press **Enter**. Compare **PO001** on **Orders** with line 1 on **Audit Intake**. Note which field is different.
2. Click back on the **Audit Intake** tab. In **N2:N7**, type a short issue for each line in your own words, such as `Same ID as PO001 on Orders, but quantity 3 instead of 2`. Write `None` if the line follows every rule.
3. In **O2:O7**, type a decision for each line, followed by a few words of reason, such as `Hold: ask Planning which quantity is right`.
4. Select **N2:O7** and turn on **Format**, **Wrapping**, **Wrap**.

<!-- CAPTURE: c05-01-07-audit-intake-decisions.png - full window, Audit Intake with an issue and decision on each line. Wording will vary from the participant's. -->

<details markdown="1">
<summary>What should you see?</summary>

Your wording will be different. The decisions should land like this:

<div data-no-copy></div>

| Line | Issue | Decision |
|---|---|---|
| 1 | Same OrderID as PO001, but quantity 3, not 2: a conflict, not a repeat | **Hold: ask the team.** You can't tell which quantity is right, and the ID can't be used twice. |
| 2 | No OrderID | **Hold: ask the team.** Every row needs an ID; don't make one up. |
| 3 | IT99 isn't in Rates | **Hold: ask the team.** Ask Planning what a projector stand is and whether it needs a rate. |
| 4 | Quantity typed as the word "four" | **Ready after a fix.** Retype it as the number 4 and note the change. The meaning is clear from the line. |
| 5 | None. Quantity 0 is allowed by the contract | **Ready to add.** |
| 6 | None. Cancelled is an allowed status | **Ready to add.** A cancelled order stays in the register. |

Lines 5 and 6 are the ones people most often get wrong. A zero or a cancellation can look like a mistake, but both follow the rules you wrote in 1.4.

</details>

**Check:** every line in **N2:O7** has an issue (or `None`) and a decision with a reason, and **Data Contract** **C12:C20** still match column **B**. Nothing from **Audit Intake** has gone into **Orders**.

---

## Independent Practice

A second email arrives from Procurement with three more lines, sent the same afternoon. Try this without looking back at the steps.

1. On **Audit Intake**, copy the block below, click **A9** and press **Ctrl+V**. It fills **A9:J11** with lines 7 to 9.

```text
7	PO029	PJ-A	Planning	IT04	6	18	Pending	2	Marker set for briefing
8	PO024	PJ-C	Site Coordination	IT06	8	8	Delivered	4	Quick guide for review session
9	PO030	PJ-B	Procurement	IT02	5	15	Pending	3	Training notebook for pilot team
```

2. Select **K7:M7** and press **Ctrl+C**. Select **K9:M11** and press **Ctrl+V**. Then fill in **Issue** and **Decision** for lines 7 to 9.
3. Line 9 passes all three formula checks. Look at it against the **Rates** tab anyway, and decide whether you'd add it.
4. On **Data Contract**, click **A23** and type `Ready for analysis when`. Underneath, in **A24** to **A26**, write three conditions that must be true before Aina's Lab 02 totals can be trusted.
5. Swap screens with a partner. Ask them to challenge one of your decisions on lines 1 to 9. Either change it, with a reason, or explain why it stands. Type what you agreed in column **P** on that line.

<details markdown="1">
<summary>What should you see?</summary>

**Line 7** passes every rule: **Ready to add**. **Line 8** has the same ID as **PO024** and every field is identical, so it's a repeat, not a conflict: leave it out, because **PO024** is already on **Orders**. **Line 9** is the trap: its unit cost is 15, but **Rates** lists **IT02** at 12. The contract only says UnitCost must be a number, so the checks pass, but the two sources disagree: **Hold: ask the team** which price is right.

Your three conditions might read something like: all nine baseline checks in **C12:C20** match column **B**; no line marked *Hold* has been added to **Orders**; and **Source Snapshot** still matches **Orders**. Any condition you can check is a good one. "The data looks clean" isn't.

</details>

### Evidence to Hand Over

- **Orders** and **Rates** exactly as supplied, with a protected **Source Snapshot** beside them and an empty **Analysis** tab
- **Data Contract** with the seven rules in **A3:B9** and nine baseline checks in **C12:C20**, all matching column **B**
- **Audit Intake** with an issue and decision for lines 1 to 9, your three conditions on **Data Contract**, and the decision your partner challenged

## Troubleshooting

| Problem | What to try |
|---|---|
| The paste landed in one column | Copy the block with the **Copy** button, not by selecting the text, and paste into a single cell (**A1** or **A11**), not a selected range. |
| A check shows `#REF!` or `#NAME?` | Check the tab name in the formula is spelt exactly `Orders` or `Rates`, and that the formula starts with `=`. |
| **C17** or **C18** isn't 0 | You may have typed in **Orders** by accident. Press **Ctrl+Z**, or compare the cell with **Source Snapshot**. |
| **K3** shows a number other than 0 | Check **B3** is empty. If it holds a space, click it and press **Delete**. |
| **Protect sheet** isn't in the tab menu | Use **Data** > **Protect sheets and ranges** instead, then click **Sheet** and choose **Source Snapshot**. |
| You can't find **Copy of Orders** | It appears to the right of **Orders**. Scroll the tab bar or click the **All sheets** button (four lines, bottom left). |

## Lesson Summary

You turned an Excel register into a Google Sheets workbook, kept an untouched copy of it, and wrote down what one row means and the rules every row must follow. Nine live checks proved the 24 supplied orders follow those rules. Then you used COUNTIF and ISNUMBER to sort six new lines into ones that can go in, one that needs a small fix and three that need an answer from the team, keeping cancelled and zero-quantity lines because they follow the rules. In Lab 02 you start calculating from **Orders**.

**Check yourself:** what does one row on **Orders** represent, and which field identifies it?
