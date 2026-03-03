> Source: https://www.odoo.com/documentation/19.0/applications/productivity/ai/default_prompts.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/ai/default_prompts.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/ai/default_prompts.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/ai/default_prompts.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/ai/default_prompts.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/ai/default_prompts.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/ai/default_prompts.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/ai/default_prompts.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/ai/default_prompts.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/ai/default_prompts.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/ai/default_prompts.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/ai/default_prompts.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/ai/default_prompts.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/ai/default_prompts.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/ai/default_prompts.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/ai/default_prompts.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/ai/default_prompts.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/ai/default_prompts.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/ai/default_prompts.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/ai/default_prompts.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/ai/default_prompts.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](document_sort.html)|
- [previous](agents.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [AI](../ai.html)»
- [AI default prompts]()

# AI default prompts[](#ai-default-prompts)

*Default prompts* define how AI behaves when a user opens a conversation from a specific model in Odoo. They allow users to:

- 

Automatically call a specific AI agent

- 

 Apply contextual instructions

- 

 Display predefined action buttons

- 

 Adapt AI behavior depending on the model

 Default prompts are model-specific, though they can be applied to all models. This means the AI can behave differently depending on where it is launched in the system.

When a user opens an AI conversation from a record, Odoo provides the full context of that record to the AI agent. This includes field values and relevant metadata.

Each conversation is context-bound. When opened from a lead, the AI receives information about that Lead. When opened from an invoice, the AI receives accounting context. The conversation is isolated and reset once closed.

## Configuration[](#configuration)

Before configuring a default prompt, create or configure the AI[ agent](agents.html#ai-create-agent)in the** AI** application.

Note

 The** AI** application comes with pre-configured agents, and default prompts. These vary based on the other applications installed on the database.

Navigate to AI app ‣ Configuration ‣ Default Prompts and click New. Create a Rule Name, then select an action in the When users need to field.

Next, select a model in the On the Model field. This controls what records this rule applies to. For example, if the rule is specific to* Helpdesk* tickets, select* Helpdesk Tickets* from the drop-down menu. Multiple selections can be made in this field. To allow this rule to be used by any model, leave the field blank.

In the Call the Agent field, select which agent this rule should apply to. Next, add the Instructions for the rule.

Note

 While the agent may already have an existing prompt that defines their behavior, the instructions in the default prompt define the actions in the context of the current model. See[ Understanding AI prompt structure](#ai-prompt-structure)below for additional information.

### Buttons[](#buttons)

Within each default prompt, buttons can be configured with predefined prompts. While users have the option to write out a prompt, they can also click one of the buttons to begin the conversation.

On the* Buttons* tab, click Add a line, then enter a prompt in the AI Prompt field.

These prompts are then available for a user to select in a conversation.

## Understanding AI prompt structure[](#understanding-ai-prompt-structure)

AI conversations in Odoo are structured using multiple configuration layers.

- 

Each[ agent](agents.html#ai-agents-prompts-in-odoo)has a prompt that defines the global identity and behavior of an AI agent. It is configured directly on the AI agent record and applies wherever the agent is used. The Agent Prompt defines who the AI is.

- 

A default prompt configures how an AI agent behaves when launched from a specific model. Default prompt instructions adapt the agent’s behavior to the functional context of the model. The default prompt defines how the AI should behave in this specific context.

- 

Button prompts represent predefined user requests within an AI chat window. They appear as clickable buttons when a conversation is opened. Button prompts do** not** redefine the agent’s identity or contextual behavior. Instead, they specify what the AI should do at that moment.

See also

[ AI agents](agents.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/ai/default_prompts.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](document_sort.html)|
- [previous](agents.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [AI](../ai.html)»
- [AI default prompts]()