> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/philippines.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/philippines.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/philippines.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/philippines.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/philippines.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/philippines.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/philippines.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/philippines.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/philippines.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/philippines.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/philippines.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/philippines.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/philippines.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/philippines.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/philippines.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/philippines.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/philippines.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/philippines.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/philippines.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/philippines.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/philippines.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](romania.html)|
- [previous](peru.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Philippines]()

# Philippines[](#philippines)

## Modules[](#modules)

[Install](../../general/apps_modules.html#general-install)the following modules to get all the features of the Philippines localization:
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 Philippines - Accounting
 | 

` l10n_ph`
 | 

 This module includes the default[ fiscal localization package](../fiscal_localizations.html#fiscal-localizations-packages).
 | 

Philippines - Accounting Reports
 | 

` l10n_ph_reports`
 | 

 This module includes the accounting reports for the Philippines.
 | 

Philippines Checks Layout
 | 

` l10n_ph_check_printing`
 | 

 This module includes the features required to enable the PCHC check format.

Note

 In some cases, such as when upgrading to a version with additional modules, modules may not be installed automatically. Any missing modules can be manually[ installed](../../general/apps_modules.html#general-install).

## Localization overview[](#localization-overview)

The Philippine localization package ensures compliance with Philippine fiscal and accounting regulations. It includes tools for managing taxes, fiscal positions, reporting, and a predefined chart of accounts tailored to the Philippines’ standards.

The Philippine localization package provides the following key features to ensure compliance with local fiscal and accounting regulations:

- 

[Chart of accounts](../accounting/get_started/chart_of_accounts.html): a predefined structure tailored to Philippine accounting standards

- 

[ Taxes](#localizations-philippines-taxes): pre-configured tax rates, including standard VAT, zero-rated, and exempt options

- 

[ Fiscal positions (tax and account mapping)](../accounting/taxes/fiscal_positions.html): automated tax adjustments based on customer or supplier registration status

- 

[ Tax reporting](#localizations-philippines-tax-reporting): detailed overview of your net tax liability

###  Taxes[](#taxes)

Installing the Philippines - Accounting(`l10n_ph`) and Philippines - Accounting Reports(`l10n_ph_reports`) modules automatically creates default[ taxes](../accounting/taxes.html)for[ tax reports](#localizations-philippines-tax-reporting)generation. The following categories are linked to the relevant accounts:

- 

Sales and Purchase VAT: 12%

- 

Sales and Purchase VAT Zero-Rated: 0%

- 

Sales and Purchase VAT Exempt: Exempt

- 

 Withholding Tax: Expanded Withholding Tax (EWHT), Final Withholding Tax (FWHT), and Withholding VAT (WVAT).

Tip

 Default taxes are pre-configured and mapped to the relevant reports. To create a new tax, it is recommended to** duplicate** an existing one to preserve this configuration. To do so, select the tax, click** Actions, and select Duplicate.

#### ATC codes[](#atc-codes)

ATC codes are essential for generating[ BIR 2307](#localizations-philippines-reports-bir2307),[SAWT and QAP](#localizations-philippines-reports-sawt-qap)reports. These codes ensure compliance with regulatory requirements.

To configure a withholding tax, go to Accounting ‣ Configuration ‣ Taxes, select the tax, and fill in the Philippines ATC(Alphanumeric Tax Code) field under the Philippines tab.

### Reports[](#reports)

#### 2550Q[](#q)

The** BIR Form 2550Q** summarizes sales, purchases, output VAT, input VAT, and the resulting VAT payable or refundable for the period.

To access it, navigate to Accounting ‣ Reporting ‣ Tax Report, click** Report, and select 2550Q (PH).

#### SAWT and QAP[](#sawt-and-qap)

To access these reports, navigate to Accounting ‣ Reporting ‣ Tax Report, click** Report, and select SAWT & QAP (PH).

- 

**Summary of Alphalist of Withholding Taxes (SAWT)**: Displays all customer invoices that have sales withholding taxes applied. This export is used as a supporting document for forms** 1701Q**,**1701**,**1702Q**, and** 1702**.

- 

**Quarterly Alphalist of Payees (QAP)**: Includes all vendor bills that have purchase withholding taxes applied. This export is used as a supporting document for forms** 1601EQ** and** 1604E**.

Note

 The generated file is based on the specific** period** selected in the calendar report filter. For example, while the** 1601EQ** is a quarterly report,`.DAT` files are submitted monthly. Make sure to filter by Month and select the appropriate month before exporting.

Both SAWT and QAP reports can be exported in`.DAT` format, which is compatible with the BIR Alpha module. To do so, follow these steps:

- 

Make sure to filter by the appropriate month.

- 

On the report page, click the**(gear)icon and select Export SAWT & QAP.

- 

In the DAT Export Options window, choose the relevant Attachment For (e.g., 1601EQ)and click Export.

#### SLSP[](#slsp)

The** SLSP (Summary lists of sales and purchases)**is an electronic schedule required from VAT‑registered taxpayers listing sales and purchase transactions.

To access it, navigate to Accounting ‣ Reporting ‣ Summary Lists of Sales and Purchases.

- 

**Summary List of Sales (SLS)**: Detailed sales per customer with amounts and output VAT.

- 

**Summary List of Purchases (SLP)**: Detailed purchases per supplier with amounts and input VAT.

Note

- 

 The Summary List of Purchases report excludes imports by default. To include import transactions, click** Posted Entries and select Including Importations.

- 

The generated file is based on the specific** period** selected in the calendar report filter. For example, while the** 2550Q** is a quarterly report,`.DAT` files are submitted monthly. Make sure to filter by Month and select the appropriate month before exporting.

SLS and SLP reports can be exported in`.DAT` format, which is compatible with the ReLiEf module. To do so, follow these steps:

- 

Make sure to filter by the appropriate month.

- 

On the report page, click the**(gear)icon and select Export SLSP.

- 

In the DAT Export Options window, click Export.

#### BIR 2307[](#bir-2307)

The** BIR 2307**, or* Certificate of Creditable Tax Withheld at Source*, can be generated for vendor bills that include expanded withholding taxes.

To generate a BIR 2307 report:

- 

Go to Accounting ‣ Vendors ‣ Bills and select one or multiple vendor bills from the list view.

- 

Click** Actions, and select Download BIR 2307 XLS.

- 

In the BIR 2307 Report window, review the selection and click Generate.

Note

 The XLS file generates records** only** for bill lines with** expanded withholding taxes** applied.

Important

 Odoo does not generate the BIR 2307 PDF report natively. The exported` Form_2307.xls` file must be converted to BIR DAT or PDF format.

## Company information[](#company-information)

To use all the features of this fiscal localization, the following fields are required on the[ company record](../../general/companies.html):

- 

Name

- 

 Address, including the City,State,Zip Code, and Country.

  - 

In the Street field, enter the street name, number, and any additional address information.

  - 

In the Street 2 field, enter the barangay.

- 

Tax ID: Taxpayer Identification Number (TIN) should follow the` NNN-NNN-NNN-NNNNN` format

- 

 Company Branch code uses the last 3 to 5 digits of the Tax ID, or defaults to` 000` if not provided.

- 

RDO: Revenue District Office code.

- 

Phone

- 

 Email

##  Contacts[](#contacts)

The Philippine localization utilizes specific fields on contact forms to generate BIR reports and files used for submission.

The Tax ID field is used to register the TIN for both companies and individuals. Filling in this field is recommended to ensure the accuracy of[ tax reports](#localizations-philippines-reports-slsp).

For individuals not associated with a company, use the following additional fields to identify them:

- 

First Name

- 

 Middle Name

- 

 Last Name

##  Accounting[](#accounting)

### Payments by check[](#payments-by-check)

The Philippines check print layout adheres to the** New Check Design Standards and Specifications**(CICS OM No. 23-040).

To use check payments,[activate the check payment option](../accounting/payments/pay_checks.html#accounting-pay-checks-activate-methods), then, in the Check Layout field, select Print Check - PH.

When[ paying a vendor bill by check](../accounting/payments/pay_checks.html#accounting-pay-checks-pay-bill-check), enter the check number manually during the printing process to match the physical check stock.

See also

[ Pay by checks](../accounting/payments/pay_checks.html)

### Payment providers[](#payment-providers)

Odoo supports two payment providers available for the Philippines:[Xendit](../payment_providers/xendit.html)and[ AsiaPay](../payment_providers/asiapay.html).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/philippines.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](romania.html)|
- [previous](peru.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Philippines]()