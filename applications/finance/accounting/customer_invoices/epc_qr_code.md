> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/customer_invoices/epc_qr_code.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/customer_invoices/epc_qr_code.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/customer_invoices/epc_qr_code.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/customer_invoices/epc_qr_code.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](incoterms.html)|
- [previous](snailmail.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [EPC QR codes]()

# EPC QR codes[](#epc-qr-codes)

European Payments Council quick response codes, or** EPC QR codes**, are two-dimensional barcodes that customers can scan with their** mobile banking applications** to initiate a** SEPA credit transfer (SCT)**and pay their invoices instantly.

In addition to bringing ease of use and speed, it greatly reduces typing errors that would potentially make for payment issues.

Note

 This feature is only available for companies in several European countries such as Austria, Belgium, Finland, Germany, and the Netherlands.

See also

- 

[ Bank and cash accounts](../bank.html)

## Configuration[](#configuration)

Go to Accounting ‣ Configuration ‣ Settings and activate the QR Codes feature in the Customer Payments section.

### Configure your bank account’s journal[](#configure-your-bank-account-s-journal)

Make sure that your Bank Account is correctly configured in Odoo with your IBAN and BIC.

To do so, go to Accounting ‣ Configuration ‣ Journals, open your bank journal, then fill out the Account Number and Bank under the Bank Account Number column.

## Issue invoices with EPC QR codes[](#issue-invoices-with-epc-qr-codes)

EPC QR codes are added automatically to your invoices. Customers whose bank supports making payments via EPC QR codes will be able to scan the code and pay the invoice.

Go to Accounting ‣ Customers ‣ Invoices, and create a new invoice.

Before posting it, open the Other Info tab. Odoo automatically fills out the Recipient Bank field with your IBAN.

Note

 In the Other Info tab, the account indicated in the Recipient Bank field is used to receive your customer’s payment. Odoo automatically populates this field with your IBAN by default and uses it to generate the EPC QR code.

When the invoice is printed or previewed, the QR code is included at the bottom.

Tip

 If you want to issue an invoice without an EPC QR code, remove the IBAN indicated in the Recipient Bank field, under the Other Info tab of the invoice.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/customer_invoices/epc_qr_code.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](incoterms.html)|
- [previous](snailmail.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [EPC QR codes]()