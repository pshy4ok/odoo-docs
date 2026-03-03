> Source: https://www.odoo.com/documentation/19.0/applications/productivity/ai/fields.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/ai/fields.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/ai/fields.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/ai/fields.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/ai/fields.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/ai/fields.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/ai/fields.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/ai/fields.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/ai/fields.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/ai/fields.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/ai/fields.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/ai/fields.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/ai/fields.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/ai/fields.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/ai/fields.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/ai/fields.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/ai/fields.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/ai/fields.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/ai/fields.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/ai/fields.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/ai/fields.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](webpage.html)|
- [previous](document_sort.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [AI](../ai.html)»
- [AI fields]()

# AI fields[](#ai-fields)

AI fields allow users to utilize Odoo’s built-in AI capabilities directly in forms and records. When an AI field is configured, the system can generate or suggest values automatically based on the record’s context, existing data, or external information.

This feature is especially useful for creating product descriptions, summarizing notes, or generating structured content from unstructured data.

## Adding a new AI field[](#adding-a-new-ai-field)

AI fields can be added to a record through the Studio app or property field.

Warning

[ Installing Studio](../../general/apps_modules.html#general-install)may impact the current pricing plan for a database. For more information, refer to[ Odoo’s pricing page](https://www.odoo.com/pricing-plan)or contact your account manager.

First, navigate to the page in the database where a new field is needed. Then, click on the** studio icon to open the app. On the left sidebar, click and drag the AI Field option and place it in the desired location on the record.

After the field is placed, an Add an AI Field pop-up opens. Use the Field Type drop-down menu to select a[ field type](../../studio/fields.html):

- 

Text

- 

 Multiline Text

- 

 HTML

- 

 Integer

- 

 Decimal

- 

 Monetary

- 

 Date

- 

 Datetime

- 

 Checkbox

- 

 Many2one

- 

 Tags

 Next is the Prompt field. In Odoo,[prompts](agents.html#ai-agents-prompts-in-odoo)define the instructions that guide the AI when generating or improving the content of the AI field. The prompt tells the system what kind of information to produce, how to format it, and what tone or style to use.

When creating a prompt, use the`/field` command to reference specific fields in the database. For example, to reference the Company field on a record, enter`/field`, and click the Field Selector option. Type` Company` in the search bar, and select Company from the list.

Once the prompt is complete, click Add Field. Before closing** Studio**, click on the left sidebar and update the Label field with a title for the new AI field. Then click Close to exit** Studio**.

After the field is added, click the AI icon to refresh the field value.

Tip

 If the AI is unable to complete the request, a warning message is generated. This could mean that the prompt is asking for information that is not available, in the given context, or that the prompt is providing unclear instructions. Use this as an indication to revisit the prompt and add additional context or instructions.

### Add via edit properties[](#add-via-edit-properties)

AI fields can also be added as property fields without opening the** Studio** app. Click on the** Actions icon and select** Edit Properties. Tick the AI checkbox, confirm the field should be AI-enabled, then follow the steps[ above](#ai-add-a-new-field)to define the field type and enter the prompt.

Note

[ Property fields](../../essentials/property_fields.html#property-field-add)can only be added to form views.

## Computing AI fields[](#computing-ai-fields)

To compute, or refresh, an AI field, click on the AI icon next to the field. Clicking the button updates the field based on the prompt.

Additionally, a scheduled action runs once a day to fill text and property AI fields that are currently empty. This action is active by default.

Tip

 To run the scheduled action manually, navigate to Settings app ‣ Technical ‣ Automation ‣ Scheduled Actions. Click on AI Fields:Compute AI fields to open it, then click Run Manually.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/ai/fields.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](webpage.html)|
- [previous](document_sort.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [AI](../ai.html)»
- [AI fields]()