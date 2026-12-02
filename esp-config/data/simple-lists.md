---
layout: article-toc
---
# Simple Lists

A Simple List is a reusable set of choices for fields such as dropdowns, radio buttons, and checkbox groups. Use one when several forms need the same options or when you want administrators to manage the options and their translations in one place.

## Open Simple Lists

1. Open **Configuration**.
2. To manage platform lists, select **Platform Configuration**, then go to **Data** > **Simple Lists**. To manage Service Manager lists, select **Service Manager**, then go to **Service Manager Setup** > **Simple Lists**.
3. Use **Filter by name** to find a list, then select its name to open the editor.

## Create a Simple List

1. Open **Simple Lists** in the platform or application configuration where you want the list to be managed.
2. Select **Create New List**.
3. Enter a descriptive **List Name**, such as **Equipment Delivery**.
4. Enter the first item in the row provided. In **Value**, enter a unique identifier such as `collect`. In **Default Display**, enter the label users will see, such as **Collect from the office**.
5. Select **Create List**.
6. In the list editor, select **Add New List Item** for each additional option. Enter its value and display label, then select the save icon on that row.

For example, an **Equipment Delivery** list could have these two items:

| Value | Default Display |
| --- | --- |
| `collect` | Collect from the office |
| `ship` | Ship to my address |

Use stable values if workflows, integrations, or field mappings rely on them. You can revise the wording users see by editing **Default Display**. Before changing or removing a value, check the forms and workflows that use the list.

## Edit and translate list items

1. Open the list and select the edit icon on the item’s row.
2. Update **Default Display** to change the standard label. To add a translation, select the language above the table and enter the label in **Translated Display**.
3. Select the save icon on the row. The editor also provides **Automatically save list items when editing** for ongoing edits.

Repeat these steps for each language you support.

## Upload a Simple List from CSV

1. From the **Simple Lists** page, select **Upload Simple List** (the upload icon).
2. Select **Download Template File** to get a CSV with the expected structure.
3. Fill in the template and save it as a CSV file.
4. Select **Select CSV File to Upload** and choose the completed file. After the upload, open the list and check its values and display labels.

For data held in a database or accessible through ODBC, see the [Simple List Import Utility](/data-imports-guide/simple-lists/simple-list-import).

## Export list contents

For a Service Manager chatbot integration, the documented `chatbotGetSimpleList` operation retrieves a list as a JSON array. Supply the list ID as `simpleListName`. See [chatbotGetSimpleList](/servicemanager-api-api/flowcodes/espflowcodeoperation/content/chatbotgetsimplelist) for the required permissions and request format.

<!-- Editorial note: Verify the direct export controls in the intended product build before publishing UI steps. The Platform Configuration list index, selected-list actions, and the Platform and Service Manager editors checked for this draft did not expose an export action. The CSV template download supplies an import template. -->

## Examples of where to use Simple Lists

| Where | Example |
| --- | --- |
| Equipment and onboarding requests | Reuse **Equipment Delivery** in both Intelligent Capture flows so employees get the same collection and shipping options. |
| Change requests | The Service Manager list `changeRequestType` supplies the choices on the **Change Type** Intelligent Capture form, such as **Emergency**, **Normal**, and **Standard**. |
| Canceling a request | The Service Manager list `CancelationReasons` supplies the reasons available from the **Cancel** request action. |
| Company and location records | Use the supplied platform lists to classify companies by industry or region and locations by type. |

### Use a Simple List in Intelligent Capture

1. In the Intelligent Capture designer, open the capture and add or edit a customized form.
2. Add a field and select **Dynamic drop down select box**, **Dynamic radioset**, or **Dynamic checkbox group**. Use a dropdown or radio buttons for one answer and a checkbox group when users can select multiple answers.
3. Set the data provider to **Simple List** and choose the list.
4. Save the capture and test the form to check that the expected options appear.

For more on field settings, see [Customized Forms](/esp-config/automation/customized-forms).

## Default Lists

Hornbill provides lists that are already used by platform forms and workflow operations.

| List name | Where it is used |
| --- | --- |
| `com.hornbill.core.bpmAuthorisationType` | Supplies authorization types for the **Get Authorizers By Group** and **Get Authorizers By Role** workflow nodes. |
| `ExternalOrganisationRegions` | Supplies region options for company records. The region field is hidden by default and can be enabled in the form designer. |
| `Industry` | Supplies industry options for company records. |
| `siteTypes` | Supplies type options for locations. |

For application-specific lists and guidance on which values you can change, see [Service Manager Simple Lists](/servicemanager-config/setup/service-manager-simple-lists).
