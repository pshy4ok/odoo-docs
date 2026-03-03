> Source: https://www.odoo.com/documentation/19.0/applications/productivity/discuss/canned_responses.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/discuss/canned_responses.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/discuss/canned_responses.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/discuss/canned_responses.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/discuss/canned_responses.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/discuss/canned_responses.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/discuss/canned_responses.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/discuss/canned_responses.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/discuss/canned_responses.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/discuss/canned_responses.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/discuss/canned_responses.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/discuss/canned_responses.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/discuss/canned_responses.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/discuss/canned_responses.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/discuss/canned_responses.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/discuss/canned_responses.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/discuss/canned_responses.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/discuss/canned_responses.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/discuss/canned_responses.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/discuss/canned_responses.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/discuss/canned_responses.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../data_cleaning.html)|
- [previous](chatter.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Discuss](../discuss.html)»
- [Canned responses]()

# Canned responses[](#canned-responses)

*Canned responses* are customizable inputs where a typed shortcut populates a longer response. A user enters a keyword shortcut, which is then automatically replaced by the expanded substitution response. Canned responses save time by allowing users to use shorthand phrases to populate longer messages. This also limits the possibility of errors when typing out longer messages because these are pre-set messages. This maintains consistency throughout customer interactions.

Canned responses consist of two main components: the* shortcut* and the* substitution*. The shortcut is the keyword or key phrase that is to be replaced. The substitution is the longer message that replaces the shortcut.

Canned responses are available[ to use](#discuss-use-cases)in** Live Chat** conversations, the** Discuss** app, and the* Chatter*. Canned responses are also available in direct message conversations, channel conversations, and* WhatsApp* messages.

## Creating canned responses[](#creating-canned-responses)

Canned responses are managed through the** Discuss** application. To create a new canned response, or manage the list of existing responses, navigate to Discuss app ‣ Configuration ‣ Canned Responses.

Then, to create a new canned response, click New at the top-left of the list. Doing so reveals a new blank line in the list.

Canned responses consist of two main components, a* shortcut* the user enters, and the* substitution* that replaces the shortcut.

Type a shortcut command in the Shortcut field. Next, click on the Substitution field, and type the message that will replace the shortcut.

Tip

 Try to connect the shortcut to the topic of the substitution. Not only does this make it easier to use the responses, it prevents the list of responses from becoming disorganized and overwhelming.

The Created by field automatically populates with the name of the user that creates a new response. This field cannot be edited.

To[ share](#discuss-sharing-responses)this response with other users, select one or more groups in the Authorized Group field that should have access.

Warning

 If the Authorized Group field is left blank, the response can** only** be used by the user that created it.

Canned responses created by the database are automatically credited as created by* OdooBot*. They must be assigned to an* authorized group* before they can be used by** any** users. To view the responses created by* OdooBot*, navigate to Discuss app ‣ Configuration ‣ Canned Responses.

Lastly, the Last Used field keeps track of the date and time each response was most recently used. This field cannot be edited.

## Share responses[](#share-responses)

Canned responses, by default, are made available** only** to the user who creates them. To make a canned response available for others to use, they need to be shared.

Note

 Users with* Administrator* access rights can view and edit canned responses created by other users through the** Discuss** app. However, they are** only** able to use them if they are included in an authorized group that has been designated on that canned responses item line, located on the Canned Responses page.

Access to shared responses is granted on the[ groups](../../general/users/access_rights.html#access-rights-groups)level.

To view the* Groups* a user is a member of, first enable[ Developer mode](../../general/developer_mode.html#developer-mode), then navigate to Settings app ‣ Users & Companies ‣ Users. Select a user from the list, and click to open their User Record. Then, click the Groups smart button at the top of the page.

Tip

 To view a list of users in a specific group, first enable[ Developer mode](../../general/developer_mode.html). Next, navigate to Settings app ‣ Users & Companies ‣ Groups. Select a group from the list, then click to open the Group Record. A list of users is included on the Users tab.

After determining what groups should have access to a response, they** must**[ be added](#discuss-created-canned-response)to the Authorized Groups field for each canned response.

Note

 The user who created the response can use it, even if they are not a member of one of the* Authorized Groups*.

## Use a canned response[](#use-a-canned-response)

To use a canned response in a conversation, click the**(plus)icon in the message window. Then, click Insert a Canned Response. This opens a list of available canned responses. Either select a response from the list, or type the appropriate shortcut, then click the**(send)icon or hit Enter.

Tip

 Typing`::`in the* Chatter* composer, or chat window, on its own generates a drop-down list of available canned responses. A response can be selected from the list, in addition to the use of shortcuts.

To search through the list of available responses, type`::`, followed by the first few letters of the shortcut.

See also

- 

[ Chatter](chatter.html)

- 

[Discuss](../discuss.html)

- 

[Commands and Canned Responses](../../websites/livechat/responses.html#live-chat-canned-responses)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/discuss/canned_responses.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../data_cleaning.html)|
- [previous](chatter.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Discuss](../discuss.html)»
- [Canned responses]()