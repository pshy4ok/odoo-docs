> Source: https://www.odoo.com/documentation/19.0/applications/marketing/email_marketing/unsubscriptions.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/marketing/email_marketing/unsubscriptions.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/marketing/email_marketing/unsubscriptions.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/marketing/email_marketing/unsubscriptions.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/marketing/email_marketing/unsubscriptions.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/marketing/email_marketing/unsubscriptions.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/marketing/email_marketing/unsubscriptions.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/marketing/email_marketing/unsubscriptions.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/marketing/email_marketing/unsubscriptions.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/marketing/email_marketing/unsubscriptions.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/marketing/email_marketing/unsubscriptions.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/marketing/email_marketing/unsubscriptions.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/marketing/email_marketing/unsubscriptions.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/marketing/email_marketing/unsubscriptions.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/marketing/email_marketing/unsubscriptions.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/marketing/email_marketing/unsubscriptions.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/marketing/email_marketing/unsubscriptions.html)

- [Master](https://www.odoo.com/documentation/master/applications/marketing/email_marketing/unsubscriptions.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/marketing/email_marketing/unsubscriptions.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/marketing/email_marketing/unsubscriptions.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/marketing/email_marketing/unsubscriptions.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](lost_leads_email.html)|
- [previous](mailing_lists.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Marketing](../../marketing.html)»
- [Email Marketing](../email_marketing.html)»
- [Manage unsubscriptions (blacklist)]()

# Manage unsubscriptions (blacklist)[](#manage-unsubscriptions-blacklist)

Providing recipients with the power to unsubscribe from mailing lists is not only a smart business practice, it’s often a legal requirement. Allowing recipients to unsubscribe from a mailing list establishes a sense of trust and control with an audience. It also helps companies appear more genuine, and less* spammy*.

## Unsubscribe and blacklist[](#unsubscribe-and-blacklist)

In addition to having the option to unsubscribe from specific mailing lists, the recipient can also* blacklist* themselves during the unsubscription process, meaning they will not receive* any* more marketing emails from the Odoo database.

In order to provide recipients with the ability to blacklist themselves, a specific feature** must** be enabled in the* Email Marketing* application.

Navigate to Email Marketing app ‣ Configuration ‣ Settings, and tick the checkbox next to the Blacklist Option when Unsubscribing feature. Then, click Save in the upper-left corner of the Settings page.

### Unsubscribe[](#unsubscribe)

By default, an* Unsubscribe* link appears at the bottom of all mailing templates.

Warning

 The* Unsubscribe* link does** not** appear by default if the* Start From Scratch* template is used to create a mailing. The user** must** manually add the specific unsubscribe link`/unsubscribe_from_list` in the body of the email, or use a block from the* Footers* section of the email builder, which includes the unsubscribe link.

If a recipient clicks the* Unsubscribe* link in a mailing, Odoo instantly unsubscribes them from the mailing list, presents them with a Mailing Subscriptions page where they can directly manage their subscriptions, and informs them that they’ve been Successfully Unsubscribed.

Beneath that, Odoo asks the former subscriber to Please let us know why you updated your subscription, and the user can proceed to choose the appropriate opt-out reason from a series of options presented to them.

Note

 The opt-out answer options can be created and modified by navigating to Email Marketing app ‣ Configuration ‣ Optout Reasons.

Once they’ve chosen the appropriate opt-out reason from the options presented to them, they can click the Send button. Odoo then logs their reasoning for unsubscribing in the* Email Marketing* app for future analysis.

### Blacklist[](#blacklist)

For a recipient to remove (i.e. blacklist) themselves from** all** marketing emails during the unsubscription process, on the Mailing Subscriptions page, they must click Exclude Me.

Upon clicking Exclude Me, Odoo informs the recipient they have been successfully blacklisted, with a message reading:✔️ Email added to our blocklist.

Beneath that, Odoo asks the former subscriber to Please let us know why you want to be added to our blocklist, and the user can proceed to choose the appropriate reason from a series of options presented to them.

Once they’ve chosen the appropriate reason from the options presented to them, they can click the Send button. Odoo then logs their reasoning for blacklisting themselves in the* Email Marketing* app for future analysis.

## Blacklisted email addresses[](#blacklisted-email-addresses)

To view a complete list of all blacklisted email addresses, navigate to Email Marketing app ‣ Configuration ‣ Blacklisted Email Addresses.

When a blacklisted record is selected from this list, Odoo reveals a separate page with the recipient’s contact information, along with the provided Reason why they chose to blacklist themselves.

In the* chatter* of the blacklisted record page, there’s a time-stamped message, informing the user when the recipient blacklisted themselves (via a Mail Blacklist created log note).

Note

 Blacklisted emails are excluded from all marketing mailings, however, these emails can still receive transactional emails, such as order confirmations, shipping notifications, etc.

## Unblacklist contacts[](#unblacklist-contacts)

To* Unblacklist* contacts, click the Unblacklist button in the upper-left corner of a blacklisted record’s page to remove the contact from the blacklist, allowing them to receive mailings once again.

When Unblacklist is clicked, an Are you sure you want to unblacklist this Email Address?pop-up window appears.

In this pop-up window, the email address of the selected blacklisted record is shown, and there’s a Reason field, in which a reason can be entered, explaining why this particular contact was removed from the blacklist.

After filling in the fields, click Confirm to officially remove that particular contact from the blacklist.

See also

- 

[ Email Marketing](../email_marketing.html)

- 

[Mailing lists](mailing_lists.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/marketing/email_marketing/unsubscriptions.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](lost_leads_email.html)|
- [previous](mailing_lists.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Marketing](../../marketing.html)»
- [Email Marketing](../email_marketing.html)»
- [Manage unsubscriptions (blacklist)]()