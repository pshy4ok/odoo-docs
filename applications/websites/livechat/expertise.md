> Source: https://www.odoo.com/documentation/19.0/applications/websites/livechat/expertise.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/livechat/expertise.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/livechat/expertise.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/livechat/expertise.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/livechat/expertise.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/livechat/expertise.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/livechat/expertise.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/livechat/expertise.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/livechat/expertise.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/livechat/expertise.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/livechat/expertise.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/livechat/expertise.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/livechat/expertise.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/livechat/expertise.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/livechat/expertise.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/livechat/expertise.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/livechat/expertise.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/livechat/expertise.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/livechat/expertise.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/livechat/expertise.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/livechat/expertise.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../../inventory_and_mrp.html)|
- [previous](information.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [Live Chat](../livechat.html)»
- [Expertise]()

# Expertise[](#expertise)

In Odoo’s** Live Chat**, agents can designate* expertise* in one or more areas. This allows conversations to be assigned to them based on their scope of knowledge.

When a visitor requests help on a specific topic, Odoo can automatically assign the conversation to an available agent with that expertise. Expertise improves routing efficiency, reduces wait time, and ensures customers speak to the most qualified person available.

## Create a new expertise[](#create-a-new-expertise)

To create a new expertise, navigate to Live Chat app ‣ Configuration ‣ Expertise and click New. Enter a Name for the area of focus.

Under Operators, select one or more users from the drop-down to assign this expertise.

Note

* Administrator* level[ access](../../general/users/access_rights.html)is required in the** Live Chat** application to create or edit expertise. Those with* User* level access can view the expertise menu and see which users are assigned to each expertise, but they cannot make changes.

## Set live chat expertise[](#set-live-chat-expertise)

To set a user’s live chat expertise, click on the user avatar in the top-right corner of any page in the database. Select My Preferences from the drop-down menu to open the profile page. On the right side of the Preferences tab, select one or more options from the Live Chat Expertise drop-down list.

## Forward conversations based on expertise[](#forward-conversations-based-on-expertise)

Once an expertise has been assigned to one or more operators, they can be used to forward conversations. This allows a chatbot to identify the operator who is best suited to handle a customer request.

### Forward via chatbot[](#forward-via-chatbot)

[Chatbots](chatbots.html)are designed to mimic a conversation with a live human, and operate based on a pre-written script of steps to follow. The[ Forward to Operator](chatbots.html#chatbot-forward-to-operator)step type is used to send a conversation from a chatbot to an active live chat agent who can then continue the conversation based on where the chatbot left off. By adding expertise to this step, the chatbot will first look for an agent with matching expertise, to ensure the agent is the best person for the situation.

To add expertise to a chatbot conversation, navigate to Live Chat app ‣ Configuration ‣ Chatbots. Click on an existing chatbot to open it, or click New to[ create a new one](chatbots.html#chatbot-build-a-chatbot).

On the Script tab, if there is an existing* Forward to Operator* step, click on it. If not, click Add a line, then select* Forward to Operator* in the Step Type field.

In the Operator Expertise field, select one or more expertise for the chatbot to consider when prioritizing users for conversations on the related channel. Click Save when finished.

Tip

 When making selections in this field, consider the use case for the chatbot. A* Support* chatbot will cover different topics than a* Recruitment* chatbot.

### Add users to a conversation[](#add-users-to-a-conversation)

Users can add other live chat agents to an ongoing conversation directly from the chat window. Open an active live chat conversation through the Discuss app. At the top-right of the chat, click the**(user plus)icon to open the* Invite People* menu. The user’s expertise is listed next to the**(graduation cap)icon.

To add a user to the conversation, tick the checkbox to the right of the user’s name, then click Invite.

Note

* Expertise* only appear on the* Invite People* pop-up for live chat conversations, not direct messages.

## Looking for help conversations[](#looking-for-help-conversations)

In an active livechat conversation, the[ Status](information.html#information-status)can be set to allow agents to identify conversations that require immediate action, and inform other agents which conversations require their expertise at any given time. If a conversation is marked with the status* Looking for help*, other agents have the opportunity to join.

To view* Looking for help* conversations, navigate to the Discuss app. Conversations with the status appear under the* Looking for help* heading.

If an agent has a matching expertise, the conversation is marked with a**(star)icon.

Tip

* Looking for help* conversations can also be viewed by navigating to Live Chat app ‣ Sessions ‣ Looking for Help.

To join a conversation in progress, click the**(sign in)icon at the top of the information panel. Doing so moves the conversation back to the channel heading and reverts the status to* In progress*. The customer is also informed that a new user has joined the chat.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/livechat/expertise.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../../inventory_and_mrp.html)|
- [previous](information.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [Live Chat](../livechat.html)»
- [Expertise]()