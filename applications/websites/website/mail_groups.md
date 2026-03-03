> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/mail_groups.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/mail_groups.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/mail_groups.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/mail_groups.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/mail_groups.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/mail_groups.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/mail_groups.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/mail_groups.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/mail_groups.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/mail_groups.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/mail_groups.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/mail_groups.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/mail_groups.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/mail_groups.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/mail_groups.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/mail_groups.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/mail_groups.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/mail_groups.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/mail_groups.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/mail_groups.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/mail_groups.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../ecommerce.html)|
- [previous](reporting/link_tracker.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [Website](../website.html)»
- [Mail groups]()

# Mail groups[](#mail-groups)

The** mail groups** feature allows website visitors to have a public discussion by email. They can join a group to receive emails from other group members (i.e., website users who have subscribed to the group) and send new ones to all group members.

To activate the feature,[install](../../general/apps_modules.html#general-install)the Website Mail Group(`website_mail_group`) module.

Note

 The** mail groups** feature is not to be confused with the[ Mailing lists](../../marketing/email_marketing/mailing_lists.html)in the Email Marketing app.

## Configuring mail groups[](#configuring-mail-groups)

To configure mail groups, proceed as follows:

- 

Configure a custom email alias domain by accessing the** General settings**, scrolling down to the Discuss section, enabling the Custom Email Server feature, and entering the Alias domain(e.g.,`@mycompany.com`).

- 

Go to Website ‣ Configuration ‣ Mailing Lists, then click New.

- 

Specify a Group Name, the Email Alias, and a Description.

- 

Enable Moderate this group and specify the Moderators if you wish to[ moderate messages](#website-mailing-lists-moderate)from this group. Alternatively, if the group is not moderated, you can define Responsible Users who can manage the messages in the group.

- 

In the Privacy tab, define who can subscribe to the mail group:

  - 

Everyone: to make the mail group public so anyone can subscribe to it;

  - 

Members only: to only allow users defined as members to subscribe to the mail group;

  - 

Selected group of users: to only allow users from the Authorized group to subscribe to the mail group.

- 

If the mail group is moderated, you can automatically notify authors when their message is pending moderation by enabling Automatic notification in the Notify Members tab and writing the Notification message.

- 

If you wish to send out guidelines to new subscribers, enable Send guidelines to new subscribers and write them in the Guidelines tab. This is particularly useful when the mail group is moderated.

## Using mail groups[](#using-mail-groups)

### Subscribing/unsubscribing[](#subscribing-unsubscribing)

Based on the[ configuration of the mail group](#website-mailing-lists-configure-groups), users can subscribe to and unsubscribe from mail groups from the website page (`/groups` by default).

Internal users can also do this from Website ‣ Configuration ‣ Mailing Lists, using the Join and Leave buttons.

### Sending messages[](#sending-messages)

To send messages to a mail group, website users can email the[ mail group’s email address](#website-mailing-lists-configure-groups). Internal users can also create messages directly from Odoo. To do so, go to Website ‣ Configuration ‣ Mailing Lists, select the mail group, click the Emails smart button, and click New. Then, fill in the fields and click Send.

Tip

- 

 The list of messages can also be accessed by selecting the group from the`/groups` website page.

- 

Group members can also unsubscribe from the group, access the mail group page, and send emails to the group using the URLs in the footer of any group email they have received.

## Moderating mail group messages[](#moderating-mail-group-messages)

If the Moderate this group feature has been enabled for the[ mail group](#website-mailing-lists-configure-groups), one of the Moderators must approve the group’s messages before they are dispatched to the other members.

To moderate messages, go to Website ‣ Configuration ‣ Mailing Lists, select the mail group, and click the To review smart button. You can moderate messages using the buttons at the end of the message line or select a message to view its content and moderate it accordingly.

The following actions are available:

- 

Accept: to accept the email and send it to the mail group members.

- 

Reject: to reject the email. In the pop-up window that opens, click Reject Silently to reject the email without notifying the author, or specify an explanation for rejecting the message, then click Send & Reject to reject the message and send the explanation to the author.

- 

Whitelist: to whitelist the author, i.e. automatically accept all of their emails. As a result, a[ moderation rule](#website-mailing-lists-moderate)is created for the author’s email address with the status Always allow.

- 

Ban: to blacklist the author, i.e. automatically discard all their emails. In the pop-up window that opens, click Ban to ban the author without notifying them, or specify an explanation, then click Send & Ban to ban the author and send them the explanation. As a result, a[ moderation rule](#website-mailing-lists-moderate)is created for the author’s email address with the status Permanent ban.

Note

 Messages can also be moderated from the group’s list of messages. Go to Website ‣ Groups ‣ Mailing List Groups, select the mail group and click the Emails smart button.

## Whitelisting/Blacklisting authors[](#whitelisting-blacklisting-authors)

You can whitelist or blacklist an author either directly[ from a mail group message](#website-mailing-lists-moderate), or by creating a moderation rule. To do so, go to Website ‣ Configuration ‣ Moderation Rules and click New. Then, select the Group, specify the author’s Email and set the Status field.

Tip

 You can also access the mail group’s moderation rules by going to Website ‣ Configuration ‣ Mailing Lists, selecting the group, then clicking the Moderations smart button.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/mail_groups.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../ecommerce.html)|
- [previous](reporting/link_tracker.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [Website](../website.html)»
- [Mail groups]()