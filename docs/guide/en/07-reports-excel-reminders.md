# Reports, Excel and reminders

This chapter shows how to follow progress on the progress board, compare people on the comparison board, export to Excel and PDF, use the Excel import templates, and read your reminders in the bell. The progress board on **Home** needs the board permission, the **Reports** page needs the reports permission, and each import needs its own permission. Only people and plans you may see are counted. The examples use the demo user `omar.khalil` (Omar Khalil, Management) and the demo framework Field operations.

## Follow progress on the progress board

1. In the navigation bar, choose **Home**. With the board permission, Home shows the **Progress board**.
2. Use the filters **Framework**, **Department** and **Period** (**This month**, **This quarter**, **This year**, **Last year** or **All**).
3. The tiles show **Open plans**, **Overdue**, **Awaiting approval** and the completed plans of the period with their average final score. Choose a tile to open the **Plans** page with the matching filter.
4. The table **By department** shows the **People**, **Open**, **Done** and **Average** of each department. The list **Due soon** shows the open plans with the nearest due dates; choose a row to open the plan.
5. The board refreshes when you open it and every 5 minutes while it is visible.

## Export the progress board to Excel

1. On the progress board, choose **Export Excel**.
2. Choose the folder and the file name, then save. TrainX tells you where the board was saved.

## Compare people on the comparison board

1. In the navigation bar, choose **Reports**. The **Comparison board** opens.
2. Choose the **Framework** and its published version. The board compares only completed plans, one framework version at a time.
3. Choose the **Level** (**Domains**, **Dimensions** or **Elements**) and, if you wish, a **Department**.
4. Each row is a person with the score of every item, then **Base**, **Bonus**, **Final** and **Status**. Point at a column header to see its weight.
5. Double-click a person, or select the row and press `Enter`, to open their result. From there, **Export PDF** creates the person report (see chapter 6).

![The comparison board on the Reports page](../images/en/reports.png)

## Export the comparison to Excel or PDF

1. On the comparison board, choose **Export Excel** or **Export PDF**.
2. Choose the folder and the file name, then save. TrainX tells you where the comparison was saved.

## Import with Excel templates

TrainX has two imports. Both use a template that you download from TrainX, and both check every row before anything is saved.

1. To import people, choose **Import…** on the **Profiles** page (see chapter 3).
2. To import the results of one plan, choose **Import results…** in result entry (see chapter 5).
3. In the wizard, follow the steps **1 File**, **2 Check** and **3 Import**. Use **‹ Back** to return to a step and **Cancel** to stop.

## Read your reminders

The bell at the top of the main window shows how many reminders you have not read. It is hidden when you have no reminders at all.

1. Choose the bell. The **Reminders** list opens.
2. Each reminder has a kind: **Overdue**, **Due in 2 days** (for example), **Awaiting your approval**, **Sent back to you** or **Document expiring**.
3. Choose a reminder to open the plan or the profile. The reminder is marked as read.
4. Choose **Mark all as read** to clear the count.
5. Reminders are checked at start-up and every 30 minutes. The administrator sets how many days ahead they warn in **System settings** › **Reminders** (see chapter 2).

## Common errors

- **No completed plans on this version yet.** — The comparison board shows only completed plans. Choose another version, or wait until plans are approved.
- **No framework version is published yet: there is nothing to compare.** — Publish a version of the framework first.
- **No plans in this period.** — Choose a longer **Period** or another **Framework** or **Department**.
- **This file is not a TrainX template for this import. Download the template and fill it in.** — Download the template again from the wizard and keep its columns.
- **The file has no filled rows.** — Fill in at least one row of the template, save it and choose it again.