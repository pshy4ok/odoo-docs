> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/customer_invoices/snailmail.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/customer_invoices/snailmail.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/customer_invoices/snailmail.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/customer_invoices/snailmail.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/customer_invoices/snailmail.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/customer_invoices/snailmail.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/customer_invoices/snailmail.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/customer_invoices/snailmail.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/customer_invoices/snailmail.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/customer_invoices/snailmail.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/customer_invoices/snailmail.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/customer_invoices/snailmail.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/customer_invoices/snailmail.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/customer_invoices/snailmail.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/customer_invoices/snailmail.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/customer_invoices/snailmail.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/customer_invoices/snailmail.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/customer_invoices/snailmail.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/customer_invoices/snailmail.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/customer_invoices/snailmail.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/customer_invoices/snailmail.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](epc_qr_code.html)|
- [previous](sequence.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Snailmail]()

# Snailmail[](#snailmail)

Sending direct mail can be an effective strategy for grabbing people’s attention, especially when their email inboxes are overflowing. With Odoo, you have the ability to send invoices and follow-up reports through postal mail worldwide, all from within your database.

## Configuration[](#configuration)

Go to Accounting ‣ Configuration ‣ Settings and scroll down to the Customer Invoices section to activate Snailmail.

Tip

 Set a preferred[ invoice sending](../customer_invoices.html#accounting-invoice-sending)method in the Accounting tab of a contact to use it by default.

## Sending invoices by post[](#sending-invoices-by-post)

In the invoice form view, ensure the Customer address is correct and has the country set. Click Send, select by Post, then Send the letter.

Important

 Documents sent via snailmail must respect the following rules:

- 

The paper format must be** A4**.

- 

Margins must be at least** 5 mm** on all sides. To configure margins, activate the[ developer mode](../../../general/developer_mode.html#developer-mode)and go to Settings ‣ Technical ‣ Paper Format.

- 

A square of** 15mm by 15mm** on the bottom left corner must remain clear.

- 

Odoo fills these areas with white before sending the letter; any overflowing content will be cut.

- 

The** postage area** must remain clear (download the[` snailmail PDF template`](../../../../_downloads/5b14d01e129cc51a32303602599b291f/snailmail-template.pdf)for details).

- 

Pingen (Odoo’s snailmail service provider) scans the** address area** to obtain the address. Any text outside the address area is not considered part of the address.

## Pricing[](#pricing)

Snailmail is an[ In-app purchases (IAP)](../../../essentials/in_app_purchase.html)service that requires prepaid stamps (credits) to work. Sending one document consumes one stamp.

To buy stamps, go to Accounting ‣ Configuration ‣ Settings, scroll down to the Snailmail section, and click Buy credits.

See also

- 

[ Invoice sending](../customer_invoices.html#accounting-invoice-sending)

- 

[Odoo’s IAP Privacy Policy](https://iap.odoo.com/privacy#header_4)

- 

[Pingen’s layout requirements](https://help.pingen.com/en/templates-and-postal-requirements/letter-standards)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/customer_invoices/snailmail.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](epc_qr_code.html)|
- [previous](sequence.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Snailmail]()