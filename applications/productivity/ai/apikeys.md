> Source: https://www.odoo.com/documentation/19.0/applications/productivity/ai/apikeys.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/ai/apikeys.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/ai/apikeys.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/ai/apikeys.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/ai/apikeys.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/ai/apikeys.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/ai/apikeys.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/ai/apikeys.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/ai/apikeys.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/ai/apikeys.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/ai/apikeys.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/ai/apikeys.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/ai/apikeys.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/ai/apikeys.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/ai/apikeys.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/ai/apikeys.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/ai/apikeys.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/ai/apikeys.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/ai/apikeys.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/ai/apikeys.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/ai/apikeys.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](agents.html)|
- [previous](../ai.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [AI](../ai.html)»
- [AI API keys]()

# AI API keys[](#ai-api-keys)

Odoo’s** AI** application settings contain options to control which AI provider the app utilizes, manage API credentials, and define the default prompts. Odoo supports both Gemini and OpenAI (ChatGPT) as providers in the** AI** application.

Some AI features can be used without the** AI** app installed. However, to use custom API credentials or to alter the AI provider used for a specific agent, the app** must** be installed.

Important

 API keys are required for[ Odoo.sh](../../../administration/odoo_sh.html)or[ On-premise](../../../administration/on_premise.html)databases to use AI features.

While[ Odoo Online](../../../administration/odoo_online.html)users can add their own API keys, it is not required. However, some organizations may prefer to use their own keys for greater control over permissions, version updates, or internal policy compliance.

## Create API key for ChatGPT[](#create-api-key-for-chatgpt)

To create an API key for ChatGPT, visit[ API Key Page](https://platform.openai.com/api-keys). Click Login and enter the login information for the OpenAI account.

On the* API Keys* page, click Create new secret key.

This opens the Create new secret key pop-up. Select the owner of the new key:

- 

You: the new key is tied to the user account and can make requests against the selected project. If the user is removed from the organization or project, this key is disabled.

- 

Service account: creates a new bot member, or service account, of the project. The key is attached to the bot member.

Next, enter a Name for this key. This is optional, but recommended. Then, select the Project from the drop-down menu. Finally, select the appropriate Permissions.

Note

 Setting the Permissions to Restricted requires setting the read and write permissions to multiple resources individually. For more information, see[ OpenAI Platform Docs](https://platform.openai.com/docs/overview).

Click Create secret key. On the resulting pop-up, click Copy to copy the new key.

Warning

 Once this pop-up closes, the key** cannot** be viewed again. If it is lost, a new key will need to be created.

Return to Odoo, and navigate to AI app ‣ Configuration ‣ Settings. Under* Providers*, tick the checkbox for Use your own ChatGPT account, and paste the new key in the Key field. Click Save when finished.

## Create an API key for Google Gemini[](#create-an-api-key-for-google-gemini)

To create an API key for Google Gemini, visit[ API Keys](https://aistudio.google.com/app/api-keys). Enter the login information for the Google account, and click Next to open Google AI Studio. In the top right corner, click Create API Key.

On the* Create a new key* pop-up, enter a title in the Name your key field. Next, use the Choose an imported project drop-down to select a project, or import a new one. Click Create key.

On the* API Keys* page, find the appropriate key and click the copy icon.

Return to Odoo, and navigate to AI app ‣ Configuration ‣ Settings. Under* Providers*, tick the checkbox for Use your own Google Gemini account, and paste the new key in the Key field. Click Save when finished.

## Pricing[](#pricing)

Utilizing API keys for AI may require additional fees through the provider. The exact costs depend on the AI model used and the account type with each provider.

For additional information on[ ChatGPT](#ai-apikeys-chatgpt)pricing, visit[ OpenAI API Pricing](https://openai.com/api/pricing/).

For additional information on[ Google Gemini](#ai-apikeys-gemini)pricing, visit[ Gemini API Pricing](https://ai.google.dev/gemini-api/docs/pricing).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/ai/apikeys.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](agents.html)|
- [previous](../ai.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [AI](../ai.html)»
- [AI API keys]()