# Plans and result entry

A plan is one published framework version for one person. Scores are 0 to 100. This chapter shows how to find plans, assign a plan, enter results, attach reports, import results from Excel and submit the plan for review. You need the **Plans** page permission. Assigning and cancelling plans need their own permissions, and only the assessor of a plan (with the permission to enter results) can enter its results. The examples use the demo assessor `fadi.rizk` (Fadi Rizk) and the demo framework Field operations.

## Find a plan

1. In the navigation bar, choose **Plans**.
2. Type a person or a framework in **Search person or framework**.
3. Use the **Status** filter: **Open**, **All**, **Overdue** or **Awaiting approval**. Tick **Only mine** to see only your own plans.
4. The list shows **Person**, **Framework**, **Assessor**, **Due**, **Progress**, **Score** and **Status**. Overdue due dates are shown in amber.
5. Open plans show a **partial** score from what is entered. A missing score is never counted as 0.

![The Plans page](../images/en/plans.png)

A plan moves through these statuses: **Assigned**, **In progress** (after the first result), **Submitted**, **Under review** (when the supervisor opens it), and **Completed**. A plan can also be **Cancelled**, or **Expired** when its due date passes before it is submitted.

## Assign a plan

1. On the **Plans** page, choose **Assign plan**.
2. Choose the **Person** and the **Framework**. Only frameworks with a published version are listed; the **Version** is the current published one.
3. Choose the **Assessor** and the **Supervisor (approves)**. The same user may be both.
4. Enter the **Due date** as YYYY-MM-DD.
5. If a لاغي condition already applies to this person, TrainX shows an early warning that the person would be مُستبعد · Disqualified. You can still assign the plan; the result will show this rule.
6. Choose **Assign plan**. The plan keeps this version and the current rating bands even if they change later. The assessor and the supervisor are assigned to the person automatically.

## Re-assess a person

1. Open the person's profile and choose the **Plans** tab.
2. Choose the framework, then select a completed plan and choose **Re-assess…**. This works only when the person has no open plan on that framework.
3. Check the choices in the dialog (by default they are the same as before), then choose **Create plan**. The new plan uses the current published version.

## Enter results

1. On the **Plans** page, select the plan and choose **Open**. An open plan opens in result entry.
2. The header shows the person, the **Provisional score** and how much is entered. The specifications are listed on one side; choose one to see its tools beside it.
3. Type the result of each tool in the **Result** column. The value must fit the tool's scale; a mapping tool gives a list to choose from.
4. Press `Enter` to go to the next input.
5. If you wish, write an **Assessor note**.
6. Choose **Save** (or press `Ctrl+S`) to save this specification, or **Save and next ›** (or press `Ctrl+Enter`) to save and go to the next specification. The header score is refreshed after each save.
7. To empty the results of the specification, choose **Clear scores**.
8. لاغي specifications have no input. They are evaluated automatically and show their condition.

![The result entry page](../images/en/result-entry.png)

## Attach a report to a result

Only a tool of the category **External report** takes a report file.

1. Enter the result of the tool first.
2. In the **Report file** column, choose **+ Attach report** and pick the file.

## Import results from Excel

1. In result entry, choose **Import results…**. The wizard **Import results from Excel** opens.
2. Choose **Download template** and save the file. It lists the specifications and tools of this plan with their **Allowed values**.
3. Fill in the **Result** column. Leave a cell empty for a tool you did not measure; empty cells are skipped, never counted as 0.
4. Choose **Choose file…** and pick the filled template. In step **2 Check**, TrainX checks every row; nothing is saved yet.
5. If rows have errors, choose **Download error report**, correct the file and choose it again.
6. Choose how to import (**Import the ready rows** or **Import nothing until all rows are ready**), choose the import button, then choose **Done**.

## Submit the plan for review

1. When every result is entered, the bar shows all tools as entered.
2. Choose **Submit for review**. The plan goes to the supervisor and is no longer open for changes.
3. If the supervisor sends specifications back, the plan returns to you with a note, and only those specifications open again.

## Cancel a plan

1. On the **Plans** page, select the plan and choose **Cancel plan**.
2. Enter the **Reason** and confirm. The results are kept, but the plan cannot be opened for entry again.

## Common errors

- **This person already has an open plan for this framework.** — Finish or cancel the open plan before you assign a new one.
- **This framework has no published version. Publish one first.** — Publish a version in the framework builder.
- **The value does not fit the scale of this tool.** — Enter a value inside the tool's range, for example from 0 to 100 for a percent tool.
- **Enter the result first, then attach its report.** — Type and save the result of the tool before you attach the report file.
- **Enter every result of the plan first.** — Some tools have no result yet. Enter them all, then submit.
- **This plan is not open for changes.** — The plan was submitted, completed, cancelled or expired, so results cannot change.
