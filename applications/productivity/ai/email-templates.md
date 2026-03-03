> Source: https://www.odoo.com/documentation/19.0/applications/productivity/ai/email-templates.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/ai/email-templates.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/ai/email-templates.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/ai/email-templates.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/ai/email-templates.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/ai/email-templates.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/ai/email-templates.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/ai/email-templates.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/ai/email-templates.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/ai/email-templates.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/ai/email-templates.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/ai/email-templates.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/ai/email-templates.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/ai/email-templates.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/ai/email-templates.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/ai/email-templates.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/ai/email-templates.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/ai/email-templates.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/ai/email-templates.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/ai/email-templates.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/ai/email-templates.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](voice.html)|
- [previous](server-actions.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [AI](../ai.html)»
- [AI in email templates]()

# AI in email templates[](#ai-in-email-templates)

Odoo allows AI prompts to be embedded directly into email templates.

When an email is sent, the prompt is evaluated in context, and the generated content is inserted into the message automatically. This feature makes it possible to create dynamic, personalized emails at scale, while keeping templates concise and reusable.

An AI-enabled email template contains one or more AI prompts that are evaluated at send time. Unlike static templates, AI prompts:

- 

Adapt the message content to the current record

- 

 Use available context such as customer data, document content, or related records

- 

 Generate natural language text automatically

##  How AI prompts are evaluated in email templates[](#how-ai-prompts-are-evaluated-in-email-templates)

When the database creates an email based on a template with an AI prompt, the prompt uses the current record as context to complete the prompt’s objective. If the email is sent in bulk, the prompt is evaluated separately for each record. This allows a single template to produce personalized content for multiple recipients.

## Adding an AI prompt to an email template[](#adding-an-ai-prompt-to-an-email-template)

First, navigate to Settings ‣ Technical ‣ Email Templates.

Note

[ Developer mode](../../general/developer_mode.html#developer-mode-activation)needs to be activated to view the* Technical* menu.

Select an existing template, or click New to create a new one. In the body of the template, type`/`, to open the[ powerbox](../../essentials/html_editor.html#essentials-html-editor-commands). Select Prompt from the drop-down menu. This adds a banner to the template. In the banner, enter a prompt describing the expected output.

To utilize[ dynamic placeholders](../../general/companies/email_template.html#email-template-dynamic-placeholders)within the prompt, type`/`, then select Dynamic Placeholder from the drop-down menu.

Note

 Dynamic placeholders reference specific fields within the database to produce unique data in the template. Adding these placeholders is what allows the database to customize the email based on the record referenced.

## Example use cases[](#example-use-cases)

- 

Sales follow-ups: Automatically generate tailored follow-up emails based on opportunity stage, customer activity, or recent communication.

- 

HR communication: Generate personalized onboarding or interview emails based on application or employee data.

- 

Project updates: Create progress summaries using task descriptions and recent activity.

See also

[ Email templates](../../general/companies/email_template.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/ai/email-templates.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](voice.html)|
- [previous](server-actions.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [AI](../ai.html)»
- [AI in email templates]()