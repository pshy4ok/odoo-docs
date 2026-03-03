> Source: https://www.odoo.com/documentation/19.0/administration/on_premise/email_gateway.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/administration/on_premise/email_gateway.html)
- [ES](https://www.odoo.com/documentation/19.0/es/administration/on_premise/email_gateway.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/administration/on_premise/email_gateway.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/administration/on_premise/email_gateway.html)
- [ID](https://www.odoo.com/documentation/19.0/id/administration/on_premise/email_gateway.html)
- [IT](https://www.odoo.com/documentation/19.0/it/administration/on_premise/email_gateway.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/administration/on_premise/email_gateway.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/administration/on_premise/email_gateway.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/administration/on_premise/email_gateway.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/administration/on_premise/email_gateway.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/administration/on_premise/email_gateway.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/administration/on_premise/email_gateway.html)
- [TH](https://www.odoo.com/documentation/19.0/th/administration/on_premise/email_gateway.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/administration/on_premise/email_gateway.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/administration/on_premise/email_gateway.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/administration/on_premise/email_gateway.html)

- [Master](https://www.odoo.com/documentation/master/administration/on_premise/email_gateway.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/administration/on_premise/email_gateway.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/administration/on_premise/email_gateway.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/administration/on_premise/email_gateway.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](geo_ip.html)|
- [previous](deploy.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Database management](../../administration.html)»
- [On-premise](../on_premise.html)»
- [Email gateway]()

# Email gateway[](#email-gateway)

The Odoo mail gateway allows you to inject directly all the received emails in Odoo.

Its principle is straightforward: your SMTP server executes the “mailgate” script for every new incoming email.

The script takes care of connecting to your Odoo database through XML-RPC, and send the emails via the` MailThread.message_process()`feature.

## Prerequisites[](#prerequisites)

- 

Administrator access to the Odoo database.

- 

Your own mail server such as Postfix or Exim.

- 

Technical knowledge on how to configure an email server.

## For Postfix[](#for-postfix)

In you alias config (`/etc/aliases`):

```
email@address: "|/odoo-directory/addons/mail/static/scripts/odoo-mailgate.py -d <database-name> -u <userid> -p <password>"

```

Note

 Resources

- 

[ Postfix](http://www.postfix.org/documentation.html)

- 

[Postfix aliases](http://www.postfix.org/aliases.5.html)

- 

[Postfix virtual](http://www.postfix.org/virtual.8.html)

## For Exim[](#for-exim)

```
*: |/odoo-directory/addons/mail/static/scripts/odoo-mailgate.py -d <database-name> -u <userid> -p <password>

```

Note

 Resources

- 

[ Exim](https://www.exim.org/docs.html)

Tip

 If you do not have access/manage your email server, use[ incoming mail servers](../../applications/general/email_communication/email_servers_inbound.html#email-inbound-custom-domain-incoming-server).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/administration/on_premise/email_gateway.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](geo_ip.html)|
- [previous](deploy.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Database management](../../administration.html)»
- [On-premise](../on_premise.html)»
- [Email gateway]()