> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/singapore.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/singapore.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/singapore.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/singapore.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/singapore.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/singapore.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/singapore.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/singapore.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/singapore.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/singapore.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/singapore.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/singapore.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/singapore.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/singapore.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/singapore.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/singapore.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/singapore.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/singapore.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/singapore.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/singapore.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/singapore.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](spain.html)|
- [previous](saudi_arabia.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Singapore]()

# Singapore[](#singapore)

## Add PayNow QR codes to invoices[](#add-paynow-qr-codes-to-invoices)

PayNow is a payment service platform that allows customers to make instant domestic payments to individuals and merchants in Singapore dollars via online and mobile banking.

### Activate QR codes[](#activate-qr-codes)

Go to Accounting ‣ Configuration ‣ Settings. Under the Customer Payments section, activate the QR Codes feature.

### PayNow bank account configuration[](#paynow-bank-account-configuration)

Go to Contacts ‣ Configuration ‣ Bank Accounts and select the bank account to activate PayNow. Set the Proxy Type and fill in the Proxy Value field depending on the chosen type.

Important

- 

 The account holder’s country must be set to` Singapore` on its contact form.

- 

The account holder’s city is mandatory.

- 

You could also include the invoice number in the QR code by checking the Include Reference checkbox.

See also

[ Bank and cash accounts](../accounting/bank.html)

### Bank journal configuration[](#bank-journal-configuration)

Go to Accounting ‣ Configuration ‣ Journals, open the bank journal, then fill out the Account Number and Bank under the Journal Entries tab.

### Issue invoices with PayNow QR codes[](#issue-invoices-with-paynow-qr-codes)

When creating a new invoice, open the Other Info tab and set the Payment QR-code option to* EMV Merchant-Presented QR-code*.

Ensure that the Recipient Bank is the one you configured, as Odoo uses this field to generate the PayNow QR code.

## Employment Hero payroll[](#employment-hero-payroll)

If your business is already up and running with[ Employment Hero](../../hr/payroll/payroll_localizations/employment_hero.html), you can use our connector as an alternative payroll solution.

Important

 To[ configure the Employment Hero API](../../hr/payroll/payroll_localizations/employment_hero.html#employment-hero-configuration)for** Singapore**, use the following value as Payroll URL:`HTTPS://apisg.yourpayroll.io/`.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/singapore.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](spain.html)|
- [previous](saudi_arabia.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Singapore]()