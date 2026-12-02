# Workflow List

Use the **Workflow** list to find, create, and manage workflow designs for an application. Select a workflow name to open it in the [Workflow Designer](/esp-config/automation/workflow-designer).

> **Note:** The Workflow list is available in any Hornbill application that uses workflows. Open it from the configuration area for the application whose workflows you want to manage. In Service Manager, go to **Configuration → Service Manager → Customize → Workflows**.

## Browse and filter workflows

- **Filter** searches the workflow name, category, **Created By**, and **Updated By** columns.
- Use the status list to choose **Show All Workflows**, **Show Active Workflows**, or **Show De-Activated Workflows**.
- Select a column heading such as **Workflow** or **Updated On** to sort the list. Use **Published Version** and **Active State** to check which version has been published and whether the workflow is active.

The **Entity** and **Category** columns show the values assigned to the workflow, where applicable. **Created By**, **Created On**, **Updated By**, and **Updated On** show who created or last updated the workflow and when.

If workflow access controls are enabled, the list shows the workflows you have access to. See [Access Granted to](/esp-config/automation/workflow-designer#access-granted-to).

## Search workflow properties by value

Use this search to find where a value is used in workflow configuration. For example, before replacing an approver, search for their user ID to find workflows that may need updating.

1. In the list toolbar, select the magnifying glass icon. Its tooltip is **Search workflows for a set value**.
2. In **Search Workflow Properties By Value**, enter a value such as a user ID, team ID, or full email address in **Search for text…**.
3. Choose **Show All Processes**, **Show Active Processes**, or **Show De-Activated Processes**.
4. Select **Search**.

The results show the workflow name, its **Active State**, and the number of **Matches**. Select a workflow name to open it in the designer and review its configuration. The same text can appear in multiple properties. For example, `firstlinesupport` could match a team ID, a group ID, an email address, or text in an email template. Use a specific value and confirm what it refers to before making changes.

## Create a workflow

1. Select **Create New** in the list toolbar.
2. In **Create Workflow**, enter a name that is unique within the application.
3. Select **Apply**.
4. Open the new workflow by selecting its name in the list, then configure it in the [Workflow Designer](/esp-config/automation/workflow-designer).

## Manage an individual workflow

Use the buttons in the **Actions** column of the workflow’s row.

| Action | What it does |
| --- | --- |
| **Process Publishing & Activation** | Opens the version manager. You can publish the current draft, activate a previous version, or copy a previous version back to the draft. |
| **Copy workflow** | Creates a separate copy. Enter a name for the copy and select **Apply**. |
| **Rename workflow** | Changes the workflow name. Check the linked **Application Documentation** for any follow-up steps, then enter the new name and select **Apply**. |
| **Delete workflow** | Removes the workflow in that row. Check the workflow name before selecting this action. |

You can rename or delete a workflow only when it has no active or suspended instances. Use **Manage Executed Workflows** in the application to check for these instances.

## Delete selected workflows

1. Select the checkbox beside each workflow you want to delete.
2. Select **Delete Selected** in the list toolbar. This action is available once you select at least one workflow.
3. If prompted, review your selection and confirm the deletion.
