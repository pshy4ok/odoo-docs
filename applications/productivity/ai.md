> Source: https://www.odoo.com/documentation/19.0/applications/productivity/ai.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/ai.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/ai.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/ai.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/ai.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/ai.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/ai.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/ai.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/ai.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/ai.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/ai.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/ai.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/ai.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/ai.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/ai.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/ai.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/ai.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/ai.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/ai.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/ai.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/ai.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](ai/apikeys.html)|
- [previous](to_do.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Productivity](../productivity.html)»
- [AI]()

# AI[](#ai)

Artificial intelligence (AI) in Odoo enhances productivity across all apps by providing intelligent, context-aware assistance. It helps users work faster, make better decisions, and automate routine tasks, all while staying within the familiar Odoo interface.

## Ask AI[](#ask-ai)

The Ask AI feature allows users to receive assistance anywhere in an Odoo database. It understands natural language and can answer questions, open views, and improve content.

To enter a prompt from anywhere in the database, enter Ctrl+k to open the command palette. From here, type in a prompt, then click the AI icon or hit enter. This opens a conversation window with the* Ask AI* agent.

Important

 The* Ask AI* agent is instructed not to display an error to a user. If it is unable to complete the requested query, it responds that it is unable to complete the request at that time.

After the agent has responded, hover over the response to do one of the following:

- 

Send as Message: opens an email pop-up with the contents of the response in the body of the message. The message can be edited before it is sent.

- 

Log as Note: opens a chatter pop-up with the contents of the response. The note can be edited before it is logged as a note.

- 

**(Copy): copies the contents of the response to the clipboard.

Note

 These options are pre-configured* Default Prompts*. The default prompts can be edited, and new prompts can be added through the** AI** application.

Tip

 To open the conversation with the agent in the** Discuss** app, click on the header of the conversation window, then click** Open in Discuss.

### AI button[](#ai-button)

In addition to the command palette, the AI button can be utilized to open a conversation with the* Ask AI* agent as well. The AI button is located in the top-right corner of the screen and is available throughout the database regardless of what app the user is currently using.

After clicking the AI button, a conversation window opens with the* Ask AI* agent. Either type a request in the message field or click one of the preconfigured message prompts.

The AI button opens a window that includes suggested conversation prompts. The prompts vary based on where in the database the button was clicked.[](#id1)

## Common requests[](#common-requests)

Below are some common requests that the* Ask AI* agent can assist with:

- 

Translation:*Translate the most recent chatter message*

- 

 Summarize:*Summarize this chatter thread*

- 

 Text generation:*Generate a follow-up message*

- 

 Improve:*Improve this message draft*

- 

 Suggest:*Suggest next steps for the sales rep/support agent*

 Important

 The standard* Ask AI* agent** cannot** make changes to the database. As such, it can open views and display reports, but it cannot create leads or alter data. For more information on customizing agents to complete tasks, see[ Topics](ai/agents.html#ai-topics).

- [AI API keys](ai/apikeys.html)
- [AI agents](ai/agents.html)
- [AI default prompts](ai/default_prompts.html)
- [AI document sort](ai/document_sort.html)
- [AI fields](ai/fields.html)
- [AI webpage generator](ai/webpage.html)
- [AI live chat](ai/live-chat.html)
- [AI server actions](ai/server-actions.html)
- [AI in email templates](ai/email-templates.html)
- [AI voice transcription](ai/voice.html)
- [Write and improve text with AI](ai/improve_text.html)
- [AI in support workflows](ai/support_operations.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/ai.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](ai/apikeys.html)|
- [previous](to_do.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Productivity](../productivity.html)»
- [AI]()