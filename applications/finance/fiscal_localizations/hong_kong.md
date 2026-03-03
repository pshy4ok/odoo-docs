> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/hong_kong.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/hong_kong.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/hong_kong.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/hong_kong.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/hong_kong.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/hong_kong.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/hong_kong.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/hong_kong.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/hong_kong.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/hong_kong.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/hong_kong.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/hong_kong.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/hong_kong.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/hong_kong.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/hong_kong.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/hong_kong.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/hong_kong.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/hong_kong.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/hong_kong.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/hong_kong.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/hong_kong.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](india.html)|
- [previous](guatemala.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Hong Kong]()

# Hong Kong[](#hong-kong)

## Configuration[](#configuration)

[Install](../../general/apps_modules.html#general-install)the following modules to get the latest features of the Hong Kong localization:
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 Hong Kong - Accounting
 | 

` l10n_hk`
 | 

 The base module to manage chart of accounting and localization for Hong Kong.
 | 

Hong Kong - Payroll
 | 

` l10n_hk_hr_payroll`
 | 

 Enables[ payroll](../../hr/payroll/payroll_localizations/hong_kong.html#payroll-l10n-hk-payroll)specific localization features for Odoo* Payroll* app. This module also installs Hong Kong - Payroll with Accounting and Documents - Hong Kong Payroll.
 | 

Hong Kong - Payroll with Accounting
 | 

` l10n_hk_hr_payroll_account`
 | 

 Installs the link between Hong Kong payroll and accounting.
 | 

Documents - Hong Kong Payroll
 | 

` documents_l10n_hk_hr_payroll`
 | 

 Integrates employee ir56 forms in the Odoo* Documents* app.

## FPS QR codes on invoices[](#fps-qr-codes-on-invoices)

FPS is a payment service platform that allows customers to make instant domestic payments to individuals and merchants in Hong Kong dollars or Renminbi via online and mobile banking.

### Activate QR codes[](#activate-qr-codes)

Go to Accounting app ‣ Configuration ‣ Settings. Under the Customer Payments section, tick the checkbox beside the QR Codes feature. Then, click Save.

### FPS bank account configuration[](#fps-bank-account-configuration)

Go to Contacts app ‣ Configuration ‣ Bank Accounts section ‣ Bank Accounts. Then select the bank account for FPS activation. Proceed to set the Proxy Type and fill in the Proxy Value field, depending on the type chosen.

Remember to include the invoice number in the QR code, by ticking the Include Reference checkbox.

Important

- 

 The account holder’s country must be set to` Hong Kong` on its contact form.

- 

The account holder’s city is mandatory.

- 

You could also include the invoice number in the QR code by checking the Include Reference checkbox.

See also

[ Bank and cash accounts](../accounting/bank.html)

### Bank journal configuration[](#bank-journal-configuration)

Go to Accounting app ‣ Configuration ‣ Journals and open the bank journal. Then, fill out the Account Number and Bank fields, located in the Journal Entries tab.

### Issue invoices with FPS QR codes[](#issue-invoices-with-fps-qr-codes)

When creating a new invoice, open the Other Info tab and set the Payment QR-code option to EMV Merchant-Presented QR-code.

Ensure that the Recipient Bank is configured, as Odoo uses this field to generate the FPS QR code.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/hong_kong.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](india.html)|
- [previous](guatemala.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Hong Kong]()