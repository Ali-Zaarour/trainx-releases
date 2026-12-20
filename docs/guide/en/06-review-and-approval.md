# Review and approval

When the assessor submits a plan, the supervisor of the plan reviews the result and either approves it or sends specifications back. This chapter shows how to read the result summary, approve or return a result, tell a final result from a partial one, and create the PDF report of a person. Approving needs the permission to approve results and is open only to the supervisor of the plan (or an administrator). Reading the result needs the **Plans** page permission; the PDF report needs the reports permission. The examples use the demo supervisor `hala.daher` (Hala Daher).

## Open a result to review

1. On the **Plans** page, set the **Status** filter to **Awaiting approval**, or choose the reminder **Awaiting your approval** in the bell.
2. Select the plan and choose **Open**. A plan that is not open for your entry opens in the result summary. When you open a submitted plan, its status becomes **Under review**.

## Read the result summary

1. The ring at the top shows the **Final score** of a completed plan, or the **Provisional score** of a plan that is not approved yet.
2. Next to it you see the **Base score**, the **كمال bonus** and the **Cap** (the final score is never above 100).
3. The status shows **ناجح · Passed**, **راسب · Failed** or **مُستبعد · Disqualified**. Under **Rules**, TrainX explains why: for example whether all قبول minimums are met and whether a لاغي condition is met.
4. The **Domains** table shows the **Weight**, the **Base score** and the **Band** of each domain. Open any row to see its dimensions, elements and specifications, down to each tool result. A tool with a report shows **Open report**.
5. The **كمال bonus** table lists each كمال specification with its **Result**, **Max points** and **Earned** points.

![The result summary](../images/en/result-summary.png)

## Final and partial results

1. A result is final only after the supervisor approves it. It then shows **نهائية · Final** and can no longer change.
2. Before that, the score is provisional. If some tools are not entered, the score is partial: it uses only the scored items, and a missing score is never counted as 0. The summary shows, for example, **Entered 20 of 27 tools**.

## Approve a result

1. In the result summary, choose **Approve…**. The review dialog opens with the name of the person in its title.
2. Choose **Approve and lock**. The result becomes نهائية · Final and can no longer change.
3. The page reloads read only, and the plan is **Completed**.

## Send specifications back

1. In the result summary, choose **Approve…**.
2. Choose **Send back specifications**.
3. Tick the specifications that must be checked again. Choose at least one.
4. Write the **Note to the assessor**. A note is required.
5. Choose **Send back**. The plan returns to the assessor with your note; only the chosen specifications reopen, and their tools show **sent back to check**.

## Create the PDF report of a person

1. In the result summary, choose **Export PDF**. The **Person report** preview opens.
2. Choose the **Language** (English or العربية). Arabic reports are right to left.
3. Choose the **Report type**: **Summary** (domains and the strongest and weakest specifications) or **Full report** (the whole tree).
4. If you wish, tick **Add dimensions and elements**, **Include assessor notes** and **Signature lines**. The preview is drawn again after each change.
5. Choose **Save PDF…** to save the file, or **Print…** to print it. A partial result prints with a “Partial — not final” watermark.
6. Choose **‹ Back to the result** to return.

## Common errors

- **You do not have permission for this action.** — Only the supervisor of the plan, with the permission to approve results, can approve or send back. Ask an administrator.
- **This field is required.** — When you send back, write the note to the assessor and choose at least one specification.
- **The plan has changed meanwhile. Open it again.** — Someone else changed the plan. Close it and open it again from the **Plans** page.
- **This plan does not exist, or you may not open it.** — The plan is outside your scope. Ask an administrator to assign you to the person.
- **No program on this PC opens this report.** — Install a program that opens this kind of file, or ask your IT person.
