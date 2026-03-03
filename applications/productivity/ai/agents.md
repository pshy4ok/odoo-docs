> Source: https://www.odoo.com/documentation/19.0/applications/productivity/ai/agents.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/ai/agents.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/ai/agents.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/ai/agents.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/ai/agents.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/ai/agents.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/ai/agents.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/ai/agents.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/ai/agents.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/ai/agents.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/ai/agents.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/ai/agents.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/ai/agents.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/ai/agents.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/ai/agents.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/ai/agents.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/ai/agents.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/ai/agents.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/ai/agents.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/ai/agents.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/ai/agents.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](default_prompts.html)|
- [previous](apikeys.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [AI](../ai.html)»
- [AI agents]()

# AI agents[](#ai-agents)

An AI agent is a smart assistant in Odoo that can understand natural language, perform tasks, and assist users by interacting with Odoo tools. Agents are a core component of the AI structure in Odoo. Each agent has a defined purpose, prompt, and a set of topics and tools that guide its behavior.

Agents are formed of two main components,*Topics* and* Sources*.

- 

*Topics* are the instructions and roles that inform the agent of what tasks they need to complete.*Tools* are assigned to topics, and are the actual functions the agent can utilize to perform tasks.

- 

*Sources* provide the agent with the information they need to complete their tasks.

Important

 While many AI features can be used in Odoo without the** AI** application, creating and customizing agents requires that the** AI** application is installed.

## AI prompts in Odoo[](#ai-prompts-in-odoo)

Before working with AI agents, it is important to understand some basics concepts regarding AI prompts.

An AI prompt is a set of written instructions or context given to an AI model that tells it how to respond to a request, or what role to take. Prompts can define:

- 

the tone, style, and persona of the AI model

- 

 the scope of what the model can do

- 

 the type of output expected from the request

 In Odoo, each AI agent is assigned a System Prompt, which defines the agent’s overall role, purpose, and behavior. It acts as the core mission statement of the agent, and drives all interactions.

Each[ Topic](#ai-topics)also includes its own prompt-like component, called Instructions. Instructions are topic-specific guidelines that refine how the agent behaves within a certain context or workflow, and how it interacts within the Odoo framework.

Instructions often include:

- 

A purpose, or what the topic covers

- 

 Rules or constraints for the agent to follow when assigned this topic

- 

 Step-by-step workflows for how to complete a specific action

- 

 Technical details needed to complete any actions

##  Agent structure[](#agent-structure)

### Topics[](#topics)

*Topics* are a collection of instructions and[ tools](#ai-tools)that define how an agent behaves within a specific context. Essentially, the topics define what an agent can do within the database. Topics guide conversations, telling the agent what it can do, how it can do it, and when it should do it.

Important

 If an agent is not assigned any Topics, it is only able to provide information, not complete tasks or make changes to the database.

Within each topic includes a detailed prompt, which provides the agent with more in-depth instructions on how to perform the tasks associated with that topic, define the boundaries of its behavior, and determine how it should interpret user intent. These prompts ensure that the agent follows a consistent reasoning pattern and uses the appropriate tools to generate accurate, context-aware responses.

The following topics are preconfigured in the** AI** app:

- 

Natural Language Search: supports the interpretation of a user query to open the appropriate Odoo view with a set of tools necessary to perform the search.

- 

Information retrieval: a collection of tools to retrieve information about the models.

- 

Create Leads: a collection of tools to support automated lead creation. This topic is** only** available if the** CRM** app is installed.

Within each topic is a set of Instructions, which act as a prompt and provide guidance for the structure of the interaction, and one or more[ AI Tools](#ai-tools), which indicate the functions the agent can perform.

#### Tools[](#tools)

*Tools* are the functions the agent can perform in Odoo. These include actions like creating a lead or opening a view. Tools extend the purpose of the agent beyond conversations, they enable real actions. The available tools in a database vary based on the applications installed. Multiple AI Tools can be assigned to a single topic.

### Sources[](#sources)

Sources are the data the agent can refer to when generating responses or completing tasks. Sources are indexed so the agent can retrieve relevant information when a user asks a question.

Example

 An agent designed to answer customer support questions has** Knowledge** articles included as sources, which include frequently asked questions.

Sources can be in the following formats:

- 

PDFs

- 

 Weblinks

- 

 Documents (uploaded in the** Documents** application)

- 

**Knowledge** app articles

 Important

 If the Restrict to Sources option is enabled on an agent, the agent can** only** utilize information from the uploaded and active sources.

## Create a new agent[](#create-a-new-agent)

To create a new AI agent, navigate to the AI app ‣ New. Enter an Agent Name, then add a short description, if desired.

Tip

 Before creating a new agent, it is recommended to have a clear use case in mind. This helps when writing out the System Prompt, and assigning the Topics and AI Tools.

Select an LLM Model from the drop-down menu.

Important

 Odoo supports multiple versions of both ChatGPT and Gemini.

Next, select a Response Style. This manages the overall tone the agent uses when responding to an inquiry. Choose from one of the following options:

- 

Analytical: more mathematical, this option is more likely to give the same answer to the same question. This option is recommended for situations where accuracy is more important than diplomacy.

- 

Balanced: a mix of both* Analytical* and* Creative*. This is an excellent option for situations with outside customers who would benefit from** both** accuracy and diplomacy.

- 

Creative: approaches questions in a more human way, changes answers every time to react to the conversation. This option works best for times when the solutions often vary based on the situation.

Tick the Restrict to Sources checkbox to limit the agent to** only** respond based on the provided resources.

Next, select one or more Topics for the agent. As explained above,[Topics](#ai-topics)include both instructions and tools that guide the agent in helping users complete a task.

Enter a System Prompt with detailed instructions for the agent as to their role and responsibilities.

Tip

 The specificity and length of the System Prompt can vary, depending on the use case for the agent. Use the preconfigured agents as an example of the possible information.

If* Sources* are needed for the agent, scroll to the Sources tab, then click Add a source.

Select a format:

- 

PDFs: Select the appropriate file from the explorer window, and click Open

- 

 Weblinks: paste the URL. Multiple links can be added at once, paste one link per line. Click Save.

- 

Documents (uploaded in the** Documents** application): Tick the checkbox next to one or more documents, then click Select.

- 

**Knowledge** app articles: Tick the checkbox next to one or more articles, then click Select.

Once a source is added, the Status field updates to reflect its current status. The source is ready when the status changes from* Processing* to* Indexed*. Slide the Active toggle to activate the source.

Important

 If a source fails to upload, it could be the result of a conflict with the selected LLM model.

Click the Test button to open a conversation window and test the new agent.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/ai/agents.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](default_prompts.html)|
- [previous](apikeys.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [AI](../ai.html)»
- [AI agents]()