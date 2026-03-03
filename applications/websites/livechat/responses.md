> Source: https://www.odoo.com/documentation/19.0/applications/websites/livechat/responses.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/livechat/responses.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/livechat/responses.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/livechat/responses.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/livechat/responses.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/livechat/responses.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/livechat/responses.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/livechat/responses.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/livechat/responses.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/livechat/responses.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/livechat/responses.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/livechat/responses.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/livechat/responses.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/livechat/responses.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/livechat/responses.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/livechat/responses.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/livechat/responses.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/livechat/responses.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/livechat/responses.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/livechat/responses.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/livechat/responses.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](chatbots.html)|
- [previous](ratings.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [Live Chat](../livechat.html)»
- [Commands and canned responses]()

# Commands and canned responses[](#commands-and-canned-responses)

In the Odoo** Live Chat** application,*commands* allow the user to perform specific actions both inside the chat window, and through other Odoo applications. The** Live Chat** app also includes* canned responses*. These are customized, preconfigured substitutions that allow users to replace shortcut entries in place of longer, well-thought out responses to some of the most common questions and comments.

Both commands and canned responses save time, and allow users to maintain a level of consistency throughout their conversations.

## Execute a command[](#execute-a-command)

Live chat* commands* are keywords that trigger preconfigured actions. When a live chat* operator* is participating in a conversation with a customer or website visitor, they can execute a command by typing`/`, followed by the command.

Commands, and the resulting actions, are only visible in the conversation window for the live chat operator. A customer does not see any commands that an operator uses in a conversation from their view of the chat.

Example

 During a conversation with a customer, a live chat operator executes the command to[ create a ticket](#live-chat-ticket). After entering the command,`/ticket`, the system automatically creates a ticket with the information from the conversation. It also includes a link to the new ticket, so the operator can go there directly to add any additional information, if necessary.

More information about each available command can be found below.

### Help[](#help)

If an operator types`/help` in the chat window, an informative message that includes the potential entry types an operator can make is displayed.

- 

Type`@username` to mention a user in the conversation. A notification will be sent to that user’s inbox or email, depending on their notification settings.

- 

Type`/command` to execute a command.

- 

Type`:shortcut` to insert a[ canned response](#live-chat-canned-responses).

See also

- 

[ Discuss](../../productivity/discuss.html)

- 

[Use channels for team communication](../../productivity/discuss/team_communication.html)

### Ticket & search tickets[](#ticket-search-tickets)

The`/ticket` and`/search_tickets` commands allow operators to create helpdesk tickets directly from a conversation, and search through existing tickets by keyword or ticket number.

Important

 The`/ticket` and`/search_tickets` commands can** only** be used if the** Helpdesk** app has been installed, and* Live Chat* has been activated on a* Helpdesk* team. To activate* Live Chat*, go to Helpdesk app ‣ Configuration ‣ Helpdesk Teams, and select a team. Scroll to the Channels section, and check the box labeled,Live Chat.

#### Create a ticket from a live chat[](#create-a-ticket-from-a-live-chat)

If an operator types`/ticket` in the chat window, the conversation is used to create a* Helpdesk* ticket.

After entering the`/ticket` command, type a title for the ticket into the chat window, then press` Enter`.

The newly created ticket will be added to the* Helpdesk* team that has live chat enabled. If more than one team has live chat enabled, the ticket will automatically be assigned based on the team’s priority.

The transcript from the conversation will be added to the new ticket, under the Description tab.

To access the new ticket, click on the link in the chat window, or go to the Helpdesk app and click the Tickets button on the Kanban card for the appropriate team.

#### Search for a ticket from a live chat[](#search-for-a-ticket-from-a-live-chat)

If an operator types`/search_tickets` in the chat window, they can search through* Helpdesk* tickets, either by ticket number or keyword.

After entering the`/search_tickets` command, type a keyword or ticket number, then press Enter. If one or more related tickets are found, a list of links is generated in the conversation window.

Note

 Results from the search command will only be seen by the operator, not the customer.

### History[](#history)

If an operator types`/history` in the chat window, it generates a list of the most recent pages the visitor has viewed on the website (up to 15).

### Lead[](#lead)

By typing`/lead` in the chat window, an operator can create a* lead* in the** CRM** application.

Important

 The`/lead` command can only be used if the** CRM** app has been installed.

After typing`/lead`, create a title for this new lead, then press` Enter`. A link with the lead title appears. Click the link, or navigate to the CRM app to view the Pipeline.

Note

 The link to the new lead can only be seen and accessed by the operator, not the customer.

The transcript of that specific live chat conversation (where the lead was created) is added to the Internal Notes tab of the lead form.

On the Extra Information tab of the lead form, the Source will be listed as Livechat.

### Leave[](#leave)

If an operator types`/leave` in the chat window, they can automatically exit the conversation. This command does not cause the customer to be removed from the conversation, nor does it automatically end the conversation.

See also

- 

[ Acquire leads](../../sales/crm/acquire_leads.html)

- 

[Helpdesk](../../services/helpdesk.html)

## Canned responses[](#canned-responses)

*Canned responses* are customizable inputs where a* shortcut* stands in for a longer response. An operator will enter the shortcut, and it is automatically replaced by the expanded* substitution* response in the conversation.

### Create canned responses[](#create-canned-responses)

To create a new canned response, go to Live Chat app ‣ Configuration ‣ Canned Responses ‣ New.

Type a shortcut command in the Shortcut field. Next, click the Substitution field, and type the message that should replace the shortcut.

Tip

 Try to connect the shortcut to the topic of the substitution. The easier it is for the operators to remember, the easier it is to use the canned responses in conversations.

#### Authorized groups[](#authorized-groups)

When a new canned response is created, it can** only** be utilized by the operator that created it. To allow the response to be used by other operators, select one or more[ groups](../../general/users/access_rights.html#access-rights-groups)from the Authorized Groups drop-down list.

### Use canned responses in a live chat conversation[](#use-canned-responses-in-a-live-chat-conversation)

To use a canned response in a conversation, click the**(plus)icon in the message window. Then, click Insert a Canned Response. This opens a list of available canned responses. Either select a response from the list, or type the appropriate shortcut, then click the**(send)icon or hit Enter.

Tip

 Typing`::`into a chat window on its own generates a list of available canned responses. Responses can be manually selected from the list, in addition to the use of shortcuts.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/livechat/responses.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](chatbots.html)|
- [previous](ratings.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [Live Chat](../livechat.html)»
- [Commands and canned responses]()