> Source: https://www.odoo.com/documentation/19.0/applications/general/email_communication.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/email_communication.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/email_communication.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/email_communication.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/email_communication.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/email_communication.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/email_communication.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/email_communication.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/email_communication.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/email_communication.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/email_communication.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/email_communication.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/email_communication.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/email_communication.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/email_communication.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/email_communication.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/email_communication.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/email_communication.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/email_communication.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/email_communication.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/email_communication.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](email_communication/email_servers_inbound.html)|
- [previous](iot/devices/footswitch.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [General settings](../general.html)»
- [Communication in Odoo by email]()

# Communication in Odoo by email[](#communication-in-odoo-by-email)

Communication in Odoo related to records such as CRM opportunities, sales orders, invoices, … have a discussion thread called** chatter**, often displayed on the right side of the record.

On the chatter, you can send direct emails or Odoo notifications to the followers of a document (depending on their notification preferences), log internal notes, send WhatsApp messages or SMSes, and schedule activities.

If a follower replies to a message, the reply updates the chatter, and Odoo relays it to the followers as a notification. All emails - outgoing and incoming - appear in the same chatter.

## Odoo Online and Odoo.sh users[](#odoo-online-and-odoo-sh-users)

On Odoo Online and Odoo.sh, outgoing and incoming emails work out of the box,**nothing needs to be done**. Everything is already configured on your subdomain.

By default, outgoing emails use the following[ notification email address](email_communication/email_servers_outbound.html#email-outbound-notifications)`notifications@company-name.odoo.com`.

### Using another domain[](#using-another-domain)

If you prefer not to have outgoing emails sent from Odoo’s subdomain`@company-name.odoo.com` but instead[ from your own domain](email_communication/email_servers_outbound.html#email-outbound-custom-domain),**additional configuration will be necessary** on the domain and within Odoo. This introduces an extra layer of complexity and necessitates technical knowledge (mainly regarding DNS and mail protocols).

By adding a domain and configuring the administration access rights, you can also access the[ new domain alias](email_communication/email_servers_outbound.html#email-outbound-alias-domain)page to configure the alias of your companies. If only one domain is configured, this domain will be shared by all companies on the database.

If you want to keep using Odoo’s mail server, you will have to[ configure the SPF and DKIM](email_communication/email_domain.html#email-domain-spf).

If[ you want to use your own mail server](email_communication/email_servers_outbound.html#email-outbound-custom-domain-smtp-server), you will have to follow the mail server provider’s specific documentation.

For incoming emails, after adding your own domain,[replies from customers will come back to your domain](email_communication/email_servers_inbound.html#email-inbound-custom-domain), and you will need to use one of the three possible ways to get the emails back into Odoo (using either[ incoming mail server](email_communication/email_servers_inbound.html#email-inbound-custom-domain-incoming-server),[redirection/forwarding](email_communication/email_servers_inbound.html#email-inbound-custom-domain-redirections)or[ DNS MX record](email_communication/email_servers_inbound.html#email-inbound-custom-domain-mx)). Everything is covered in the[ Manage inbound messages documentation](email_communication/email_servers_inbound.html).

## On-premise users[](#on-premise-users)

If you are on-premise, you will have to completely configure your outgoing and incoming emails:

- 

For outgoing emails, you will need[ to use an SMTP server and a custom domain](email_communication/email_servers_outbound.html#email-outbound-custom-domain-odoo-server).

- 

For incoming emails, set the frequency at which you fetch new emails low enough for responsiveness but high enough in order not to stress your system or provider. Due to this reason and the simplicity of this configuration, we usually advise on using incoming mail servers. To use an SMTP server, check out the[“Use a custom domain for inbound messages” documentation](email_communication/email_servers_inbound.html#email-inbound-custom-domain).

## Using a third-party provider’s mail server[](#using-a-third-party-provider-s-mail-server)

Odoo’s documentation also covers several popular mail servers. As they require specific authorizations and configuration, they add a layer of complexity. For this reason, using Odoo’s outgoing mail server is recommended.

- 

[Outlook documentation](email_communication/azure_oauth.html)

- 

[Gmail documentation](email_communication/google_oauth.html)

- 

[Mailjet documentation](email_communication/mailjet_api.html)

Note

 Every provider has its own limitations. Research the desired provider* before* configuring it. For example, Outlook and Gmail might not be suitable for large marketing campaigns.

See also

- 

[ Activities](../essentials/activities.html)

- 

[Discuss app](../productivity/discuss.html)

- 

[Digest emails](companies/digest_emails.html)

- 

[Email Marketing app](../marketing/email_marketing.html)

- 

[Email templates](companies/email_template.html)

- 

[Expense creation using an email alias](../finance/expenses/log_expenses.html#expenses-email-expense)

- 

[Helpdesk ticket creation using an email alias](../services/helpdesk/overview/receiving_tickets.html#helpdesk-receiving-tickets-email-alias)

- 

[Lead creation using an email alias](../sales/crm/acquire_leads/email_manual.html#crm-configure-email-alias)

- 

[Project task creation using an email alias](../services/project/tasks/task_creation.html#task-creation-email-alias)

- 

[Technical mail gateway for on-premise users](../../administration/on_premise/email_gateway.html)

- 

[Technical start of Odoo database with an outgoing mail server configured from the command-line interface](../../developer/reference/cli.html#reference-cmdline-server-emails)

- [Manage inbound messages](email_communication/email_servers_inbound.html)
- [Manage outbound messages](email_communication/email_servers_outbound.html)
- [Configure DNS records to send emails in Odoo](email_communication/email_domain.html)
- [Connect Microsoft Outlook 365 to Odoo using Azure OAuth](email_communication/azure_oauth.html)
- [Connect Gmail to Odoo using Google OAuth](email_communication/google_oauth.html)
- [Mailjet API](email_communication/mailjet_api.html)
- [Common emailing issues and solutions](email_communication/faq.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/email_communication.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](email_communication/email_servers_inbound.html)|
- [previous](iot/devices/footswitch.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [General settings](../general.html)»
- [Communication in Odoo by email]()