> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/jordan.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/jordan.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/jordan.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/jordan.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/jordan.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/jordan.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/jordan.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/jordan.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/jordan.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/jordan.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/jordan.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/jordan.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/jordan.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/jordan.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/jordan.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/jordan.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/jordan.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/jordan.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/jordan.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/jordan.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/jordan.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](kenya.html)|
- [previous](italy.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Jordan]()

# Jordan[](#jordan)

## Modules[](#modules)

The following modules are installed automatically with the Jordanian localization:
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 Jordan - Accounting
 | 

` l10n_jo`
 | 

 Jordanian[ fiscal localization package](../fiscal_localizations.html#fiscal-localizations-packages), complete with the Jordanian chart of accounts, taxes, tax report, and fiscal positions
 | 

 Jordan E-Invoicing
 | 

` l10n_jo_edi`
 | 

 Integration module for JoFotara to support Jordanian e-invoicing requirements

 Note

 In some cases, such as when upgrading to a version with additional modules, it is possible that modules may not be installed automatically. Any missing modules can be manually[ installed](../../general/apps_modules.html#general-install).

See also

[ Jordan Payroll localization documentation](../../hr/payroll/payroll_localizations/jordan.html)

## Localization overview[](#localization-overview)

The Jordanian localization package ensures compliance with Jordanian fiscal and accounting regulations. It includes tools for managing taxes, fiscal positions, reporting, and a predefined chart of accounts tailored to Jordan’s standards.

The Jordanian localization package provides the following key features to ensure compliance with local fiscal and accounting regulations:

- 

[Chart of accounts](../accounting/get_started/chart_of_accounts.html): a predefined structure tailored to Jordanian accounting standards

- 

[ Taxes](#localizations-jordan-taxes): pre-configured tax rates, including standard VAT, zero-rated, and exempt options

- 

[ Fiscal positions (tax and account mapping)](../accounting/taxes/fiscal_positions.html): automated tax adjustments based on customer or supplier registration status

- 

[ Tax reporting](#localizations-jordan-tax-reporting): detailed overview of your net tax liability

- 

[ E-invoicing (JoFotara)](#localizations-jordan-jofotara): integration for electronic invoicing in line with Jordanian government requirements

###  Taxes[](#taxes)

The following[ taxes](../accounting/taxes.html)are available by default with the Jordanian localization package:

- 

standard sales tax (16%): applied to most goods and services within Jordan.

- 

exempt transactions: for sales and services not subject to VAT, such as financial services or healthcare.

- 

export tax (0%): zero-rated tax applied to goods and services exported outside Jordan.

### Tax reporting[](#tax-reporting)

The[ VAT summary](../accounting/reporting/tax_returns.html)provides a detailed breakdown of taxable, zero-rated, and exempt transactions. Like other[ financial reports](../accounting/reporting.html), the VAT summary can be filtered by period, compared against other periods, and exported in Excel and PDF formats, ensuring compliance with Jordanian tax laws.

## E-invoicing with JoFotara[](#e-invoicing-with-jofotara)

E-invoicing with JoFotara is integrated with Odoo, ensuring compliance with Jordanian government’s technical and legal requirements for electronic invoicing. The JoFotara integration in Odoo directly connects with the Jordanian e-invoicing platform, allowing companies to:

- 

generate compliant electronic invoices

- 

 submit invoices in real time for validation

- 

 track invoice statuses directly within Odoo

 The integration requires first creating an account with JoFotara, then generating API credentials, and finally entering those credentials in your Odoo database to link the two.

[Government manuals](https://istd.gov.jo/EN/List/Electronic_billing_User_Manual)provide instructions for creating an account and generating the API credentials.

### Configuration[](#configuration)

#### Link Odoo to JoFotara[](#link-odoo-to-jofotara)

- 

If you don’t already have an account, create one by going to the[ government manuals](https://istd.gov.jo/EN/List/Electronic_billing_User_Manual)page and following the steps in the** Procedure Manual for Joining the Jordanian National Electronic Invoicing System**.

- 

Generate API credentials (Activity Number, Secret Key, and Client ID) by going to the[ government manuals](https://istd.gov.jo/EN/List/Electronic_billing_User_Manual)page and following the steps in** Procedure Manual for Linking to the Jordanian National Electronic Invoicing System**.

- 

In your Odoo database, go to Accounting ‣ Configuration ‣ Settings. In the Electronic Invoicing (Jordan)section, enter the API credentials generated previously:

  - 

Activity Number(income source sequence)

  - 

JoFotara Secret Key

  - 

 JoFotara Client ID

- 

 Enter the Taxpayer type:

  - 

Unregistered in the sales tax: for businesses not registered for sales tax. No tax on the invoice line is required.

  - 

Registered in the sales tax: for businesses registered under the standard sales tax system. One tax computed as a percentage is required per invoice line.

  - 

Registered in the special sales tax: for businesses subject to special sales tax regulations. One tax computed as a percentage and one fixed tax per invoice line are required per invoice.

- 

Click Save.

Tip

 If the Electronic Invoicing (Jordan)section is missing from the Settings, make sure the Jordan E-Invoicing module is[ installed](../../general/apps_modules.html#general-install).

#### Company and customers[](#company-and-customers)

The JoFotara invoicing workflow requires address information related to the company that sends the invoices and the customers who receive them:

- 

Go to Settings ‣ Users & Companies ‣ Companies and select the company that will use JoFotara.

- 

Fill in the Company Name,Tax ID(TIN), and Country. If desired, fill in additional optional fields such as Street,City,State, and ZIP.

Important

  - 

 The Country must be set to Jordan.

  - 

The Company Name must match the name that is registered with the Income and Sales Tax Department (ISTD).

  - 

The company’s Currency must be set to JOD.

- 

Go to Accounting ‣ Customers ‣ Customers.

- 

For each customer whose invoices will be sent to JoFotara, click on the customer to open the form view, and complete the Country and Tax ID. If desired, fill in additional optional fields such as Street,City,State, and ZIP.

### Sending invoices to JoFotara via Odoo[](#sending-invoices-to-jofotara-via-odoo)

Once the company has been[ linked with JoFotara](#localizations-jordan-linking-jofotara)and the[ company and customers have been properly configured](#localizations-jordan-company-and-contacts), invoices can be sent to JoFotara via Odoo:

- 

Go to Accounting ‣ Customers ‣ Invoices and open a confirmed (posted) invoice.

- 

Click Send.

- 

In the Send window, select JoFotara (Jordan EDI)and click Send.

When an invoice is sent to JoFotara, Odoo does the following:

- 

generates the invoice in the required format (UBL 1.2)

- 

submits the invoice to JoFotara for validation

- 

 receives the QR code from JoFotara on the invoice’s PDF

 Tip

- 

 Multiple invoices can be[ sent at once](../accounting/customer_invoices.html#accounting-invoice-sending)to JoFotara.

- 

From the Invoices list view, filter the invoices by their[ JoFotara State](#localizations-jordan-jofotara-state)to see the invoices that have either been sent or not been sent to JoFotara.

- 

In the**(adjust settings) menu, add the JoFotara State and JoFotara Error fields to see the sending state and any errors in the list view, respectively.

Important

 There is an inherent difference in how values are approximated in Odoo and ISTD due to the differing system architectures. JOD values in Odoo are stored and approximated to three decimals, whereas ISTD expects values to have nine decimals. As a result, an insignificant difference is inevitable and arises between the values stores in Odoo and the values reported to ISTD, which can have an error margin of <0.001.

#### JoFotara State[](#jofotara-state)

The JoFotara State field in the Other Info tab of confirmed invoices reflects the current state of the document in JoFotara. It can be changed manually to reflect the actual state of the invoices in cases where a technical error or timeout prevents Odoo from updating it automatically.

#### Validating QR codes (Sanad app)[](#validating-qr-codes-sanad-app)

To validate the QR code received from JoFotara on the invoice, follow these steps:

- 

Install the[ Sanad app](https://www.sanad.gov.jo/Default/en).

- 

Navigate to More.

- 

Click on Validate document and scan the QR code.

- 

Review results.

#### Debit and credit notes[](#debit-and-credit-notes)

To send a debit or credit note to JoFotara, first create the[ debit](../accounting/customer_invoices/credit_notes.html#accounting-credit-notes-issue-debit-note)or[ credit note](../accounting/customer_invoices/credit_notes.html#accounting-credit-notes-issue-credit-note). In the Send window, click JoFotara (Jordan EDI)to submit it for real-time validation. Upon successful validation, the QR code from JoFotara is embedded in the debit or credit note PDF.

Note

 Ensure that the Reason for generating a debit/credit note aligns with ISTD regulations.

#### Discounts[](#discounts)

JoFotara does not support negative quantities or negative prices on invoice lines. As a result, global discount and fixed amount discount functionality are not supported.

Discounts must be applied** per invoice line as a percentage** instead of as a global discount or fixed amount.

Warning

 Attempting to submit invoices to JoFotara with negative invoice lines will result in validation errors.

See also

[ Discount types](../../sales/sales/products_prices/prices/discounts.html#sales-discounts-discount-button)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/jordan.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](kenya.html)|
- [previous](italy.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Jordan]()