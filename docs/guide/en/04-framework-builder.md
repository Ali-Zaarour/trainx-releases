# Framework builder

A framework is a weighted tree of four levels: Domain › Dimension › Element › Specification. Plans use published versions only. This chapter shows how to create a framework, build its tree, set weights, specifications and measurement tools, copy parts from another framework, and publish a version. You need the **Frameworks** page permission; editing and publishing need their own permissions, which only the System administrator role has at first. The examples use the demo framework Field operations (v3 published, v4 draft).

## Find a framework and its versions

1. In the navigation bar, choose **Frameworks**.
2. Type in **Search frameworks**, and tick **Show archived** to include archived frameworks.
3. Select a framework. The panel **Versions of Field operations** lists every version with its **State**: **Draft**, **Published**, **Superseded** or **Archived**.

![The Frameworks page](../images/en/frameworks.png)

## Create a framework

1. Choose **+ New framework**.
2. Enter **Name (English)** and **Name (Arabic)**, and if you wish **Description (English)** and **Description (Arabic)**.
3. Choose **Create**. The framework starts with an empty draft v1.

## Open the builder

1. Select the framework and choose **Open builder**, or select a version and choose **Open draft v4**.
2. A published version opens read only. To change it, start a new draft (see below).
3. The tree is on one side and the editor of the chosen item on the other. Every change is saved at once; the header shows **Saved 10:42** (for example). There is no global Save.
4. To get more room, choose **Maximize** or press `F11`. Choose **Restore**, or press `F11` or `Esc`, to bring the navigation bar back.

![The framework builder](../images/en/builder.png)

## Build the tree

1. To add a domain, make sure no item is chosen in the tree, then choose **+ Child** or press `Insert`.
2. To add an item under another one, choose the parent and choose **+ Child** or press `Insert`. A domain gets a dimension, a dimension gets an element, and an element gets a specification.
3. In the editor, enter **Name (English)** and **Name (Arabic)**. The descriptions are optional and can hold up to 2,000 characters each.
4. To move an item up or down among its siblings, press `Alt+↑` or `Alt+↓`.
5. To delete an item and everything under it, choose **Delete** (or press `Delete`) and confirm. This cannot be undone.

## Set the weights

The weights of siblings must add up to 100 %. In an element, only قبول specifications carry weights.

1. Choose a domain, dimension or element. The editor shows its own weight (**Weight in framework**, **Weight in Domain** or **Weight in Dimension**) and a table of its children.
2. Type the weight of each child in the **Weight** column. The sum is shown under the table.
3. To split 100 % equally, choose **Share 100 % evenly**.
4. While you edit, a sum that is not 100 % is a warning. You cannot publish until every sum is 100 %.

## Add a specification and choose its type

1. Choose an element and choose **+ Child**.
2. Enter the names, then choose the type of the specification and fill in its fields (see the list below).
3. If you change the type later, TrainX asks you to confirm when values would be cleared; choose **Change type** to go on.

The three types of specification:

- **قبول · Required** — weighted; enter **Weight in Element** and **Minimum to pass (default 70)**. Below the minimum, the person fails whatever the total.
- **كمال · Bonus** — adds points on top of the score, capped at 100; enter **Maximum points**.
- **لاغي · Disqualifying** — a condition that rules the person out; set the condition as shown below.

## Add measurement tools

Every قبول and كمال specification needs at least one measurement tool, and the tool weights must add up to 100 %.

1. Choose the specification and, under **Measurement tools**, choose **+ Add tool**.
2. In the **New measurement tool** dialog, enter **Name (English)**, **Name (Arabic)** and the **Weight in specification**.
3. Choose the **Category**: **External report** or **Internal test**.
4. Choose the **Result scale**: **Percent: 0–100 as entered**, **Range: raw minimum to maximum** (enter **Raw minimum** and **Raw maximum**), or **Mapping: each value has a score** (use **+ Add value** to list each **Value** with its **Score**).
5. Choose **Save**. Use **Edit** and **Remove** in the tools table to change a tool.

## Set a disqualifying condition

1. Choose the لاغي specification.
2. Under **Disqualifying condition**, choose the **Field**: a profile field (age, gender, nationality, department, job title) or the score of a tool in this framework.
3. Choose the **Operator** and enter the **Value** (or **Values**, or **From** and **To** for between).
4. Read the sentence after **Reads as:** to check the condition. Conditions on profile fields are checked again when a plan is assigned, so the assessor is warned early.

## Copy from another framework

1. In a draft, choose **Copy…**.
2. In **Copy from another framework**, choose the **Framework** and the **Version**.
3. Under **What to copy**, choose a domain, dimension or element.
4. Under **Paste under**, choose the new parent. A domain goes to the top; anything else goes under an item one level above it.
5. Choose the copy button (for example **Copy domain**). Codes are renumbered and weights are kept; check the weights after copying.

## Check and publish a version

1. Choose **Check** at any time. Problems are marked in the tree with a red dot.
2. When the header says **No problems**, choose **Publish v4…** (the number of your draft).
3. The dialog shows each check. If a problem is listed, choose **Go to** to jump to the item and correct it.
4. Choose **Publish v4** and confirm with **Publish**. After publishing the version is locked; new plans get it, and older plans keep their version.

## Start a new draft or archive a framework

1. On the **Frameworks** page, select the framework and choose **New draft from v3** (the published version). Only one draft can be open at a time.
2. To stop a framework from being used in new plans, choose **Archive** and confirm. Its plans keep their version. Choose **Restore** to use it again.

## Common errors

- **This version is published and can no longer change. Create a new draft to change it.** — Published versions are locked. Use **New draft from v3** on the **Frameworks** page.
- **This framework already has a draft. Open it, or discard it first.** — Only one draft is allowed. Open the existing draft.
- **This draft cannot be published yet. Correct the problems in the list.** — Use **Go to** on each problem, correct it, then publish again.
- **The weights here add up to 90 %; they must make 100 %.** — Change the weights of the siblings, or choose **Share 100 % evenly**.
- **This specification has no measurement tool.** — Add at least one tool to every قبول and كمال specification.
- **Another framework already has this English name.** — Choose a different English name.
