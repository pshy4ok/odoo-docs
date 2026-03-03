> Source: https://www.odoo.com/documentation/19.0/applications/productivity/ai/live-chat.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/ai/live-chat.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/ai/live-chat.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/ai/live-chat.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/ai/live-chat.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/ai/live-chat.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/ai/live-chat.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/ai/live-chat.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/ai/live-chat.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/ai/live-chat.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/ai/live-chat.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/ai/live-chat.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/ai/live-chat.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/ai/live-chat.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/ai/live-chat.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/ai/live-chat.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/ai/live-chat.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/ai/live-chat.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/ai/live-chat.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/ai/live-chat.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/ai/live-chat.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](server-actions.html)|
- [previous](webpage.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [AI](../ai.html)»
- [AI live chat]()

# AI live chat[](#ai-live-chat)

Odoo’s** AI** application can be integrated with** Live Chat** to enable agents to automatically respond to customer inquiries, qualify conversations, and generate leads. When connected to a live chat channel, an AI agent can answer common questions, request additional information, and determine when a conversation needs to be escalated to a human operator.

AI responses are generated in real-time and follow the rules and instructions defined in the assigned agent and topics.

## Connecting an agent to live chat[](#connecting-an-agent-to-live-chat)

First, confirm that both the** Live Chat** and** AI** applications are installed.

Note

 When both the** AI** and** Live Chat** apps are installed, a* Livechat AI Agent* is added to the** AI** app. Other agents can be created and used for live chat conversations, if desired.

Navigate to the** Live Chat** application and select a live chat channel. On the channel card, click the**(vertical ellipsis)icon, then click Configure Channel.

On the channel page, click on the Rules tab. Click on an existing rule, or click Add a line to add a new rule. On the* Open: Rules* pop-up, click in the AI Agent field, and select an agent from the drop-down.

Note

 If a channel has both a chatbot and an AI Agent assigned, the priority is given to the AI agent workflow.

## Configuring AI behavior in live chat[](#configuring-ai-behavior-in-live-chat)

The behavior and actions of the AI agent during a live chat conversation are controlled through the agent’s settings. To configure the[ agent](agents.html), navigate to the AI app ‣ Agents. On the agent card, click the**(vertical ellipsis)icon, then click Configuration.

As the default* Livechat AI Agent* is configured to work with live chat, this section lays out how the agent’s prompt is used in a live chat conversation.

### Agent identity and goals[](#agent-identity-and-goals)

The* Livechat AI Agent* identity helps define the agent’s communication style and conversation goals. At a high level, the agent is focused on answering customer questions accurately, while also being responsible for initiating lead creation when a request cannot be handled confidently.

Rather than reacting message-by-message, the agent evaluates each interaction against its defined priorities.

### How the agent answers questions[](#how-the-agent-answers-questions)

During a conversation, each incoming message is evaluated against the agent’s decision rules. When sufficient information is available, the agent responds directly with a clear and concise answer.

If the available information is incomplete or uncertain, the agent does not guess or fabricate a response. Instead, it acknowledges the limitation and prepares to transition the conversation toward human follow-up.

This ensures that automated responses remain accurate and trustworthy.

### How escalation is triggered[](#how-escalation-is-triggered)

Escalation to human follow-up is defined explicitly in the agent’s prompt and delegated to a dedicated topic.

Conversations are escalated when one of the following occurs:

- 

The request requires custom pricing, contracts, or implementation work.

- 

The request involves account changes or troubleshooting.

- 

The user explicitly asks to be contacted or requests a demo.

- 

The agent cannot respond with high confidence.

When one of these conditions is met, the agent activates the* Lead Creation*[ topic](agents.html#ai-topics).

#### Lead creation topic[](#lead-creation-topic)

The Lead creation topic defines a structured, multi-step workflow that governs how contact information is collected and how a lead is created.

This topic specifies:

- 

when lead creation is appropriate

- 

 what information must be collected

- 

 how the conversation should progress

- 

 what language the agent may and may not use

 Rather than immediately creating a lead, the agent completes the following steps:

- 

Suggests human follow-up when appropriate

- 

 Collects missing contact details one at a time

- 

 Confirms known details before proceeding

- 

 Calls the lead creation tool exactly once

 The topic also enforces strict constraints to prevent system-centric language, duplicate lead creation, or premature promises of follow-up.

To view the detailed instructions for the lead creation topic, navigate to the AI app ‣ Agents ‣ Topics, and click Create Leads.

See also

[ AI Agents](agents.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/ai/live-chat.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](server-actions.html)|
- [previous](webpage.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [AI](../ai.html)»
- [AI live chat]()