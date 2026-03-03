> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/vietnam.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/vietnam.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/vietnam.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/vietnam.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/vietnam.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/vietnam.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/vietnam.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/vietnam.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/vietnam.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/vietnam.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/vietnam.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/vietnam.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/vietnam.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/vietnam.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/vietnam.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/vietnam.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/vietnam.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/vietnam.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/vietnam.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/vietnam.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/vietnam.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../esg.html)|
- [previous](uruguay.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Vietnam]()

# Vietnam[](#vietnam)

## Modules[](#modules)

The following modules are installed automatically with the Vietnamese localization:
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 Vietnam - Accounting
 | 

` l10n_vn`
 | 

 This module includes the default[ fiscal localization package](../fiscal_localizations.html#fiscal-localizations-packages).
 | 

Vietnam - E-invoicing
 | 

` l10n_vn_edi_viettel`
 | 

 This module includes the features required for integration with[ SInvoice](#localizations-vietnam-sinvoice).

Note

 In some cases, such as when upgrading to a version with additional modules, it is possible that modules may not be installed automatically. Any missing modules can be manually[ installed](../../general/apps_modules.html#general-install).

## Company[](#company)

To use all the features of this fiscal localization, the following fields are required on the[ company record](../../general/companies.html):

- 

Name

- 

 Address, including the City,State,Zip Code, and Country.

  - 

In the Street field, enter the street name, number, and any additional address information.

  - 

In the Street 2 field, enter the neighborhood.

- 

Tax ID: tax identification number.

## E-invoicing with SInvoice[](#e-invoicing-with-sinvoice)

[SInvoice](https://www.sinvoice.vn/)is an e-invoice service platform provided by Viettel, one of the biggest e-invoice service providers in Vietnam. Odoo supports integration with SInvoice to submit invoices generated in Odoo.

### Configuration[](#configuration)

#### SInvoice platform[](#sinvoice-platform)

To send electronic invoices to SInvoice, the following must be created on[ SInvoice](https://www.sinvoice.vn/):

- 

[SInvoice account](#localizations-vietname-sinvoice-registration)

- 

[Invoice template](#localizations-vietname-sinvoice-template)

- 

[Invoice symbol](#localizations-vietname-sinvoice-symbol)

- 

[Invoice issuance notice](#localizations-vietname-sinvoice-notice)

##### SInvoice registration[](#sinvoice-registration)

To create an account, go to[ SInvoice](https://www.sinvoice.vn/)and register for the desired plan. Fill in the form that opens to be contacted by[ SInvoice](https://www.sinvoice.vn/)to create an account.

Once you have an account, log into[ SInvoice](https://www.sinvoice.vn/)using your Username and Password.

##### Invoice template creation[](#invoice-template-creation)

- 

On the left side of the overview page, in the Release management menu, click Create business information.

- 

In the Update key information step, fill in the following fields and other optional information if needed:Unit name,Address,Contact person,Type of representative documents.

- 

Click Update.

- 

In the Look up digital certificate step, click Add new to add a digital certificate.

- 

Select the Branch/Enterprise and the Type of digital certificate, then fill in the required fields for each type:

  - 

Supplier: CloudCA

  - 

 Signer ID: CloudCA

  - 

 Digital Certificate: CloudCA

  - 

 How to download file: HSM

  - 

 File Upload: HSM, USB-TOKEN

- 

 Click Generate key pair to generate encryption keys for authentication, and Save.

- 

In the Manage invoice templates step, add a new Invoice template.

- 

Select the Invoice type and fill in the Invoice template code,Invoice template name, and other optional information if needed.

- 

Click Update.

See also

[ SInvoice documentation on electronic invoice template creation](https://www.sinvoice.vn/2021/02/hdsd-tai-lieu-nghiep-vu-tao-mau-hoa-don-dien-tu.html?debug=1)

##### Invoice symbol creation[](#invoice-symbol-creation)

On the left side of the main screen, in the Release management menu, click Invoice symbol and follow these steps:

- 

Click Add new and select the Invoice template.

- 

Set the Status to Active to activate the symbol and fill in the Invoice symbol.

- 

Enable Stop automatic sending to tax authorities and Default for built-in API based on preference.

- 

Click Save.

##### Invoice issuance notice[](#invoice-issuance-notice)

On the left side of the main screen, in the Release management menu, click Create issuance notice and follow these steps:

- 

Click Add new, select the Name of the business unit to issue an e-invoice and the Tax agency name. Based on the business unit and tax agency selected, the Tax code,Address,Phone number, and Separator used are automatically filled and uneditable.

- 

Click Select the invoice type for issuance, and then select and fill in the following information :

  - 

Invoice type: The invoice type on which to declare an issuance notice.

  - 

Invoice template: Select from the list of templates available based on the invoice type.

  - 

Symbol: Select from the list of symbols available based on the invoice type.

  - 

Quantity: Total number of invoices to issue for the selected type. Based on the type and template selected, this field is filled in automatically. It can be changed if needed.

  - 

Start date of use: The date from which the invoice template, range, and quantity are used for the issuance notice.

- 

Click Save and select more invoice types if necessary by repeating the steps above. Click Save to finish drafting the notice.

- 

Click Send to tax authorities for approval. Once approved, the notice’s Status is changed to Active.

#### Odoo database[](#odoo-database)

##### Link Odoo to SInvoice[](#link-odoo-to-sinvoice)

To connect Odoo with SInvoice, go to Accounting ‣ Configuration ‣ Settings. In the Vietnamese Integration section, fill in your SInvoice Username and Password. Add a Default symbol to generate a prefix for the invoice number managed in SInvoice if needed.

##### Invoice template[](#invoice-template)

To create SInvoice templates, go to Accounting ‣ Configuration ‣ Templates. Click New and add a Template code and a Template Invoice Type. The Template code is the initial sequence of digits in the name assigned by SInvoice. For example, if the invoice template is` 1/001-Hóa đơn GTGT-ND123`, the Template code is` 1/001`. The SInvoice templates in Odoo must match the ones in SInvoice.

To add Invoice Symbols, click Add a new line.

### Sending invoices to SInvoice[](#sending-invoices-to-sinvoice)

Invoices can be sent to SInvoice once they have been confirmed. To do so, follow the[ invoice sending](../accounting/customer_invoices.html#accounting-invoice-sending)steps. In the Send popup, enable Send to SInvoice and click Send & Print.

Once the invoice has been successfully submitted to SInvoice, the SInvoice Status field in the SInvoice tab of the invoice is updated to Sent. The SInvoice Number,Issue Date,Secret Code and eInvoice Number fields are also updated. The same information is available on SInvoice.

#### Replacement or adjustment invoices[](#replacement-or-adjustment-invoices)

A replacement invoice is issued to correct an invoice that has** yet to be tax declared**, whereas an adjustment invoice is issued to correct one that has** already been tax declared**. Follow these steps to issue a replacement or adjustment invoice:

- 

Open the invoice and click Credit Note.

- 

In the Credit Note popup, fill in the following fields:

  - 

Reason displayed on Credit Note

  - 

 Adjustment type

  - 

 Agreement Name

  - 

 Agreement Date

  - 

 Journal

  - 

 Reversal date

- 

 Click Reverse and Create Invoice to issue a replacement invoice, or Reverse to issue an adjustment invoice.

The SInvoice Status in the SInvoice invoice tab is updated to Replaced for a replacement invoice or Adjusted for an adjustment invoice.

#### Invoice cancellation[](#invoice-cancellation)

If an invoice needs to be canceled, open the invoice and click Request Cancel. In the Invoice Cancellation popup, enter the cancellation Reason,Agreement Name, and Agreement Date, and click Request Cancellation.

The SInvoice Status in the SInvoice invoice tab is updated to Canceled.

## QR banking codes[](#qr-banking-codes)

Vietnamese QR banking is a payment service platform that allows customers to make instant domestic payments to individuals and merchants in Vietnamese dong via online and mobile banking.

### Configuration[](#id1)

To activate QR banking codes, go to Accounting ‣ Configuration ‣ Settings and enable QR Codes in the Customer Payments section.

#### Bank account[](#bank-account)

To activate QR banking for a bank account, go to Contacts ‣ Configuration ‣ Bank Accounts and select the bank account. Fill in the Bank Identifier Code,Proxy Type(based on the information used to identify the Merchant Account, such as the card number and bank account numbers), and Proxy Value fields.

Enable Include Reference to include the invoice number in the QR code.

Important

- 

 The account holder’s country must be set to` Vietnam`, and their city must be specified on the contact form.

- 

The[ account number](../accounting/get_started/journals.html#accounting-journals-bank)and bank must be set on the Bank journal.

See also

[ Bank and cash accounts](../accounting/bank.html)

### Generating QR codes on invoices[](#generating-qr-codes-on-invoices)

When creating a new invoice, open the Other Info tab and select EMV Merchant-Presented QR-code in the Payment QR-code field.

Note

 Ensure the Recipient Bank is configured, as Odoo uses this field to generate QR codes.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/vietnam.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../esg.html)|
- [previous](uruguay.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Vietnam]()