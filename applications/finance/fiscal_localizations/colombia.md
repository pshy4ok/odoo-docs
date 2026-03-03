> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/colombia.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/colombia.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/colombia.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/colombia.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/colombia.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/colombia.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/colombia.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/colombia.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/colombia.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/colombia.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/colombia.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/colombia.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/colombia.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/colombia.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/colombia.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/colombia.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/colombia.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/colombia.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/colombia.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/colombia.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/colombia.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](denmark.html)|
- [previous](chile.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Colombia]()

# Colombia[](#colombia)

Odoo’s Colombian localization package provides accounting, fiscal, and legal features for databases in Colombia - such as chart of accounts, taxes, and electronic invoicing. The localization has the following[ prerequisites](https://micrositios.dian.gov.co/sistema-de-facturacion-electronica/que-requieres-para-factura-electronicamente/)when using the[ DIAN Own Software](https://micrositios.dian.gov.co/sistema-de-facturacion-electronica/como-puedes-facturar-electronicamente/)solution with Odoo:

- 

Be registered in the[ RUT](https://www.dian.gov.co/tramitesservicios/tramites-y-servicios/tributarios/Paginas/RUT.aspx)(Registro Único Tributario) with a valid NIT.

- 

Have a valid digital signature certificate[ approved by the ONAC](https://onac.org.co/directorio-de-acreditados/).

- 

[Register and get enabled](https://micrositios.dian.gov.co/sistema-de-facturacion-electronica/proceso-de-registro-y-habilitacion-como-facturador-electronico/)by completing the certification process required by the DIAN.

See also

- 

 For more information on how to complete the certification process for the DIAN module, review the following[ webinar](https://www.youtube.com/watch?v=l0G6iDc7NQA)

- 

[Smart Tutorial - Colombian Localization](https://www.odoo.com/slides/smart-tutorial-localizacion-de-colombia-132)

- 

[Documentation on e-invoicing’s legality and compliance in Colombia](../accounting/customer_invoices/electronic_invoicing/colombia.html)

## Configuration[](#configuration)

### Modules installation[](#modules-installation)

[Install](../../general/apps_modules.html#general-install)the following modules to get all the features of the Colombian localization:
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 Colombia - Accounting
 | 

` l10n_co`
 | 

 Default[ fiscal localization package](../fiscal_localizations.html#fiscal-localizations-packages). This module adds the base accounting features for the Colombian localization: chart of accounts, taxes, withholdings, and identification document type.
 | 

Electronic invoicing for Colombia with DIAN
 | 

` l10n_co_dian`
 | 

 This module includes the features required for integration with the DIAN as its own software, and adds the ability to generate electronic invoices and support documents based on DIAN regulations.
 | 

Colombian - Accounting Reports
 | 

` l10n_co_reports`
 | 

 This module includes accounting reports for sending certifications to suppliers for withholdings applied.
 | 

Electronic invoicing for Colombia with Carvajal
 | 

` l10n_co_edi`
 | 

 This module includes the features required for integration with Carvajal. Adds the ability to generate the electronic invoices and support documents, based on DIAN regulations.
 | 

Colombian - Point of Sale
 | 

` l10n_co_pos`
 | 

 This module includes** Point of Sale** receipts for Colombian localization.

### Company information[](#company-information)

To configure your company information:

- 

Access your company’s contact form:

  - 

Go to the Contacts app and search for your company or;

  - 

Go to the Settings app, activate the[ developer mode](../../general/developer_mode.html#developer-mode), and in the Companies section, click Update Info. Then, in the Contact field, click on the company name.

- 

Configure the following information:

  - 

Company Name.

  - 

Address: Including City,Department, and ZIP code.

  - 

Identification Number: Select the Identification Type(NIT,Cédula de Ciudadanía,Registro Civil, etc.). When the Identification Type is NIT, the Identification Number** must** have the* verification digit* at the end of the ID prefixed by a hyphen (`-`).

- 

Go to the Sales & Purchase tab and configure the Fiscal Information:

  - 

Obligaciones y Responsabilidades: Select the fiscal responsibility for the company. (O-13 Gran Contribuyente,O-15 Autorretenedor,O-23 Agente de retención IVA,O-47 Regimen de tributación simple,R-99-PN No Aplica).

  - 

Gran Contribuyente: If the company is* Gran Contribuyente*, enable this option.

  - 

Fiscal Regimen: Select the Tribute Name for the company (IVA,INC,IVA e INC, or No Aplica)

  - 

Commercial Name: If the company uses a specific commercial name and it needs to be displayed in the invoice.

Tip

 The data configured in the Fiscal Information section is printed in the valid fiscal PDF reports.

### Electronic invoicing credentials and DIAN environment[](#electronic-invoicing-credentials-and-dian-environment)

To configure the user credentials to be used to connect with the DIAN’s web service and the DIAN environment, navigate to Accounting ‣ Configuration ‣ Settings and scroll to the Colombian Electronic Invoicing section. Then, follow these steps:

- 

Select DIAN: Free Service as the Electronic Invoicing Provider.

- 

Configure the Operation Modes for the respective types of documents (*electronic invoices* or* support documents*) to be generated from Odoo. Click Add a line, then fill in the fields:

  - 

Software Mode: the type of document to be generated with the operation mode.

  - 

Software ID: the ID generated by DIAN for the specific operation mode.

  - 

Software PIN: the PIN selected in the operation mode configuration in the DIAN portal.

  - 

Testing ID: the testing ID generated by DIAN and obtained after testing the operation mode.

- 

Configure the available Certificates to sign the electronic documents. Click Add a line, then fill in the fields:

  - 

Name: the name of the certificate.

  - 

Certificate: upload the certificate file in PEM format. In the Private Key field that appears on the screen, select an existing private key or create a new one. To do so, enter a key name and select Create and edit. Then, in the Create Private Key wizard, upload a valid Key file and click Save & Close.

- 

Configure the DIAN environment; the DIAN electronic invoicing module offers four different DIAN environments to connect with:

  - 

**DIAN demo mode**: This environment allows to test electronic invoicing workflows using a demo digital certificate. Files are created and accepted automatically and are not sent to any DIAN environment. Every internal validation can be tested. To activate it, tick the DIAN Demo Mode checkbox.

Note

 The DIAN Demo Mode checkbox is hidden from view when the Test environment checkbox is enabled.

  - 

**Certification environment**: This environment is useful to pass the DIAN certification process and obtain the* Enabled* status to invoice from Odoo. To activate it, enable both the Test environment and the Activate the certification process checkboxes.

  - 

**Testing environment**: This environment allows reproducing electronic invoicing flows and validations in the DIAN testing portal. To activate it, enable only the Test Environment checkbox.

  - 

**Production environment**: This environment allows generating valid electronic documents. To activate it, disable both the Test environment and the Activate the certification process checkboxes.

Important

 Do not activate DIAN Demo Mode on a production database. This mode is intended for use in test environments only.

Note

 In a multi-company database, each company can have its own certificate.

See also

 For electronic invoicing configurations using the Carvajal solution, review the following video:[Configuración de Facturación Electrónica - Localización de Colombia](https://www.youtube.com/watch?v=bzweMwTEbfY&list=PL1-aSABtP6ABxZshems3snMjx7bj_7ZsZ&index=3).

### Master data[](#master-data)

#### Contacts[](#contacts)

Configure the following fields on the[ contact form](../../essentials/contacts.html):

- 

Identification Number(VAT): Select the identification number type and enter the identification number. If the identification number type is NIT, the identification number must include the verification digit at the end, prefixed by a hyphen (`-`).

- 

[Fiscal Information fields](#localization-colombia-configuration-company)in the Sales & Purchase tab.

#### Products[](#products)

Access the product’s form via Accounting ‣ Customers ‣ Products and ensure that either the UNSPSC Category field (found in the Accounting tab) or the Internal Reference field (in the General Information tab) is configured.

#### Taxes[](#taxes)

To create or modify taxes, go to Accounting ‣ Configuration ‣ Taxes, and select the related tax.

If sales transactions include products with taxes, configure the Value Type field in the Advanced Options tab. Retention tax types (ICA,IVA,Fuente) are also included. This configuration is used to display taxes correctly on the invoice.

#### Sales journals[](#sales-journals)

Once the DIAN has assigned the official sequence and prefix for the electronic invoice resolution, the sales journals related to the invoices** must** be updated in Odoo. To do so, navigate to Accounting ‣ Configuration ‣ Journals and select an existing sales journal or create a new one with the Create button.

On the sales journal form, enter the Journal Name and Type, then set a unique Short Code in the Journals Entries tab. Then, configure the following data in the Advanced Settings tab:

- 

Electronic invoicing: enable UBL 2.1 (Colombia).

- 

Invoicing Resolution: resolution number issued by DIAN to the company via their test set.

- 

Resolution Date: initial effective date of the resolution.

- 

Resolution End Date: end date of the resolution’s validity.

- 

Range of Numbering (minimum): first authorized invoice number.

- 

Range of Numbering (maximum): last authorized invoice number.

- 

Technical Key: control key received from the DIAN portal test set or from their web service in case of the production environment.

When the database is configured for the[ production environment](#localization-colombia-einvoice-configuration), instead of configuring these fields manually, click the Reload DIAN configuration button to obtain the DIAN resolution information from the DIAN web service.

Important

- 

 The short code and resolution of the journal** must** match the ones received in the DIAN portal test set or from the MUISCA portal.

- 

The[ invoice sequence and prefix](#localization-colombia-invoice-creation)**must** be correctly configured when the first invoice is created. Odoo automatically assigns a prefix and sequence to the following invoices.

#### Purchase journals[](#purchase-journals)

Once the DIAN has assigned the official sequence and prefix for the* support document* related to vendor bills, the purchase journals related to their supporting documents need to be updated in Odoo. The process is similar to the configuration of the[ sales journals](#localization-colombia-co-journals).

See also

 For more information on support document journals using the Carvajal solution, review the[ Documento Soporte - Localización de Colombia video](https://www.youtube.com/watch?v=UmYsFcD7xzE&list=PL1-aSABtP6ABxZshems3snMjx7bj_7ZsZ&index=8).

#### Chart of accounts[](#chart-of-accounts)

The[ chart of accounts](../accounting/get_started/chart_of_accounts.html)is installed by default as part of the localization module. The accounts are mapped automatically in taxes, default account payable, and default account receivable. The chart of accounts for Colombia is based on the PUC (Plan Unico de Cuentas).

### Multicurrency[](#multicurrency)

The official exchange rate for Colombia is provided by the[ Banco de la República](https://suameca.banrep.gov.co/estadisticas-economicas/).

To enable automatic exchange rate updates, follow these steps:

- 

Go to Accounting ‣ Configuration ‣ Settings.

- 

Navigate to the Currencies section and enable Automatic Currency Rates.

- 

Ensure that[CO] Bank of the Republic is selected as the Service.

- 

Select an Interval for how frequently the currency rate should be automatically updated.

## Main workflows[](#main-workflows)

### Electronic invoices[](#electronic-invoices)

The following is a breakdown of the main workflow for electronic invoices with the Colombian localization:

- 

The user creates an invoice.

- 

Odoo generates the legal XML file.

- 

Odoo generates the CUFE (Invoice Electronic Code) with the electronic signature.

- 

Odoo sends a notification to DIAN.

- 

DIAN validates the invoice.

- 

DIAN accepts or rejects the invoice.

- 

Odoo generates the PDF invoice with a QR code.

- 

Odoo compresses the attached document (containing the sent XML file and the DIAN validation response) and the fiscal valid PDF into a`.zip` file.

- 

The user sends the invoice (`.zip` file) via Odoo to the acquirer.

#### Invoice creation[](#invoice-creation)

Note

 The functional workflow taking place before an invoice validation does** not** alter the main changes introduced with the electronic invoice.

Electronic invoices are generated and sent to both the DIAN and the customer. These documents can be created from the sales order or manually generated. To create a new invoice, go to Accounting ‣ Costumers ‣ Invoices, and select Create. On the invoice form, configure the following fields:

- 

Customer: customer’s information.

- 

Journal: journal used for electronic invoices.

- 

Electronic Invoice Type: Select the type of document. By default,Factura de Venta is selected.

- 

Invoice Lines: Specify the products with the correct taxes.

Important

 When creating the first invoice related to an electronic invoicing journal, it is required to manually change the* sequence* of the invoice to the DIAN format:`Prefix+Sequence`.

For example, format the sequence from` SETP/2024/00001` to` SETP1`.

When done, click Confirm.

#### Electronic invoice sending[](#electronic-invoice-sending)

After the[ invoice confirmation](#localization-colombia-invoice-creation), click Print & Send. In the wizard that appears, make sure to enable the DIAN and Email checkboxes to send an XML to the DIAN web service and the validated invoice to the client fiscal email and click Print & Send. Then:

- 

The XML document is created.

- 

The CUFE is generated.

- 

The XML is processed synchronously by the DIAN.

- 

If accepted, the file is displayed in the chatter and the email to the client with the corresponding`.zip` file.

The DIAN tab then displays the following:

- 

Signed Date: timestamp recorded of the XML creation.

- 

Status: Status result obtained in the DIAN response. If the invoice was rejected, the error messages can be seen here.

- 

Testing Environment: To know if the document sent was delivered to the DIAN testing environment.

- 

Certification Process: To know if the document was sent as part of the certification process with the DIAN.

- 

Download: To download the sent XML file, even if the DIAN result was rejected.

- 

Fetch Attached Document: To download the generated attached document file included in the delivered`.zip` file to the client.

### Credit notes[](#credit-notes)

The process for credit notes is the same as for invoices. To create a credit note with reference to an invoice, go to Accounting ‣ Customers ‣ Invoices. On the invoice, click Add Credit Note, and complete the following information:

- 

Credit Method: Select the type of credit method.

  - 

Partial Refund: Use this option when it is a partial amount.

  - 

Full Refund: Use this option if the credit note is for the full amount.

  - 

Full refund and new draft invoice: Use this option if the credit note is auto-validated and reconciled with the invoice. The original invoice is duplicated as a new draft.

- 

Reason: Enter the reason for the credit note.

- 

Reversal Date: Select if you want a specific date for the credit note or if it is the journal entry date.

- 

Use Specific Journal: Select the journal for your credit note or leave it empty if you want to use the same journal as the original invoice.

- 

Refund Date: If you chose a specific date, select the date for the refund.

Once reviewed, click the Reverse button.

### Debit notes[](#debit-notes)

The process for debit notes is similar to credit notes. To create a debit note with reference to an invoice, go to Accounting ‣ Customers ‣ Invoices. On the invoice, click the Add Debit Note button, and enter the following information:

- 

Reason: Type the reason for the debit note.

- 

Debit note date: Select the specific options.

- 

Copy lines: Select this option if you need to register a debit note with the same lines of invoice.

- 

Use Specific Journal: Select the printer point for your debit note, or leave it empty if you want to use the same journal as the original invoice.

When done, click Create Debit Note.

### Support document for vendor bills[](#support-document-for-vendor-bills)

With master data, credentials, and the purchase journal configured for support documents related to vendor bills, you can start using* support documents*.

Support documents for vendor bills can be created from your purchase order or manually. Go to Accounting ‣ Vendors ‣ Bills and fill in the following data:

- 

Vendor: Enter the vendor’s information.

- 

Bill Date: Select the date of the bill.

- 

Journal: Select the journal for support documents related to the vendor bills.

- 

Invoiced Lines: Specify the products with the correct taxes.

Once reviewed, click the Confirm button. Upon confirmation, an XML file is created and automatically sent to Carvajal.

### Common errors[](#common-errors)

During the XML validation, the most common errors are related to missing[ master data](#localization-colombia-master-data). In such cases, a validation error message is displayed and sending is blocked.

If the invoice was sent and set as* Rejected* by the DIAN, the error messages are visible by clicking the**(info circle)icon next to the Status field in the DIAN tab. Using the reported error codes, it is possible to review solutions to apply before re-sending.

After the master data or other issues are corrected, it is possible to reprocess the XML again. Do so by following the[ electronic invoice sending](#localization-colombia-send-electronic-invoice)flow.

## Financial reports[](#financial-reports)

### Certificado de Retención en ICA[](#certificado-de-retencion-en-ica)

This report is a certification to vendors for withholdings made for the Colombian Industry and Commerce (ICA) tax. The report can be found under Accounting ‣ Reporting ‣ Colombian Statements ‣ Certificado de Retención en ICA.

Click the**(gear)icon to display options to Download Excel and Copy to Documents.

### Certificado de Retención en IVA[](#certificado-de-retencion-en-iva)

This report issues a certificate on the amount withheld from vendors for VAT withholding. The report can be found under Accounting ‣ Reporting ‣ Colombian Statements ‣ Certificado de Retención en IVA.

Click the**(gear)icon to display options to Download Excel and Copy to Documents.

### Certificado de Retención en la Fuente[](#certificado-de-retencion-en-la-fuente)

This certificate is issued to partners for the withholding tax that they have made. The report can be found under Accounting ‣ Reporting ‣ Colombian Statements ‣ Certificado de Retención en Fuente.

Click the**(gear)icon to display options to Download Excel and Copy to Documents.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/colombia.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](denmark.html)|
- [previous](chile.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Colombia]()