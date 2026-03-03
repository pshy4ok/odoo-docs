> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/ecuador.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/ecuador.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/ecuador.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/ecuador.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/ecuador.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/ecuador.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/ecuador.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/ecuador.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/ecuador.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/ecuador.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/ecuador.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/ecuador.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/ecuador.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/ecuador.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/ecuador.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/ecuador.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/ecuador.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/ecuador.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/ecuador.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/ecuador.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/ecuador.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](egypt.html)|
- [previous](denmark.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Ecuador]()

# Ecuador[](#ecuador)

With the Ecuadorian localization, electronic documents can be generated using XML, fiscal folio, electronic signature, and direct connection to tax authority SRI.

The supported documents are invoices, credit notes, debit notes, purchase liquidations, and withholdings.

The localization also includes automation to easily predict the withholding tax to be applied to each purchase invoice.

See also

- 

[ App Tour - Localización de Ecuador](https://www.youtube.com/watch?v=BQOXVSDeeK8)

- 

[Smart Tutorial - Localización de Ecuador](https://www.odoo.com/slides/smart-tutorial-localizacion-de-ecuador-170)

- 

[Documentation on e-invoicing’s legality and compliance in Ecuador](../accounting/customer_invoices/electronic_invoicing/ecuador.html)

Tip

- 

** SRI**:*Servicio de Rentas Internas*, the government organization that enforces the payment of taxes in Ecuador.

- 

**SRI certificate**: Document or digital credential issued by the* SRI* that is crucial for compliance with Ecuadorian tax laws.

- 

**EDI**:*Electronic Data Interchange*, which refers to the electronic transmission of documents.

- 

**RIMPE**:*Regimen Simplificado para Emprendedores y Negocios*, the type of taxpayer qualified for SRI.

## Modules[](#modules)

[Install](../../general/apps_modules.html)the following modules to get all the features of the Ecuadorian localization:
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 Ecuadorian - Accounting
 | 

` l10n_ec`
 | 

 The default[ fiscal localization package](../fiscal_localizations.html)adds accounting characteristics for the Ecuadorian localization, which represent the minimum configuration required for a company to operate in Ecuador according to the guidelines set by the SRI. The module’s installation automatically loads: a chart of accounts, taxes, document types, and tax support types. Additionally, the generation of forms 103 and 104 is automatic.
 | 

Ecuadorian Accounting EDI
 | 

` l10n_ec_edi`
 | 

 Includes all the technical and functional requirements to generate and validate[ Electronics Documents](../accounting/customer_invoices/electronic_invoicing.html)based on the technical documentation published by the SRI. The authorized documents are: Invoices, Credit Notes, Debit Notes, Withholdings, and Purchase liquidations.
 | 

Ecuadorian Accounting Reports
 | 

` l10n_ec_reports`
 | 

 Includes all the technical and functional requirements to generate forms 103 and 104.
 | 

Ecuador - ATS Report
 | 

` l10n_ec_reports_ats`
 | 

 Includes all the technical and functional requirements to generate the ATS report XML file ready to be uploaded to the* DIMM Formularios*.
 | 

Ecuadorian Website
 | 

` l10n_ec_website_sale`
 | 

 Includes all the technical and functional requirements to generate automatic electronic invoices from a Website sale.
 | 

Ecuadorian Point of Sale
 | 

` l10n_ec_edi_pos`
 | 

 Includes all the technical and functional requirements to generate automatic electronic invoices from a POS sale.
 | 

Ecuadorian Delivery Guide
 | 

` l10n_ec_edi_stock`
 | 

 Includes all the technical and functional requirements to generate[ electronic delivery guides](#localizations-ecuador-electronic-delivery-guide).

Note

 In some cases, such as when upgrading to a version with additional modules, those modules may not be installed automatically. Any missing modules can be manually[ installed](../../general/apps_modules.html).

See also

[ Payroll localizations](../../hr/payroll/payroll_localizations.html)are documented separately.

## Localization overview[](#localization-overview)

The Ecuadorian localization package ensures compliance with Ecuadorian fiscal and accounting regulations. It includes tools for managing taxes, fiscal positions, reporting, and a predefined chart of accounts tailored to Ecuador’s standards.

The Ecuadorian localization package provides the following key features to ensure compliance with local fiscal and accounting regulations:

- 

[Chart of accounts](../accounting/get_started/chart_of_accounts.html): a predefined structure aligned with the latest standards of Ecuador’s* Superintendency of Companies*, organized into multiple categories and fully compatible with NIIF accounting

- 

[ Products](#localizations-ecuador-products)

- 

[Taxes](#localizations-ecuador-taxes): pre-configured tax rates, including standard VAT, zero-rated, and exempt options

- 

[ Fiscal positions (tax and account mapping)](../accounting/taxes/fiscal_positions.html): automated tax adjustments based on customer or supplier registration status

- 

[ Document types](#localizations-ecuador-document-types): classification of transactions like* customer invoices* and* vendor bills* using government-defined document types set by the SRI (Ecuador’s tax authority)

- 

[Company and contacts](#localizations-ecuador-company-contact)

- 

[Electronic documents](#localizations-ecuador-electronic-documents)

- 

[VAT withholding](#localizations-ecuador-vat-withholding)

- 

[Printer points](#localizations-ecuador-printer-points)

- 

[Withholding](#localizations-ecuador-withholding)

- 

[Reporting](#localizations-ecuador-reporting)

### Products[](#products)

If products have any[ withholding taxes](../accounting/taxes/retention.html), they must be configured on the product form. To do so, go to Accounting ‣ Vendors ‣ Products. On the General Information tab, specify both Purchase Taxes and Profit Withhold.

### Taxes[](#taxes)

To manage taxes, navigate to Accounting ‣ Configuration ‣ Taxes. Depending on the tax type, the following options may be required for additional configuration:

- 

Tax Name: Follows a specific format depending on the tax type:

  - **For IVA (Value-Added Tax)**:
`IVA[percent](104,[form code][tax support code][tax support short name])`
Example:`IVA 12%(104,RUC[tax support code]IVA)`

  - **For Income Tax Withholding codes**:
`Code ATS[percent of withhold][withhold name]`
Example:`Code ATS 10%Retención a la Fuente`

- 

 Tax Support: Configure only for the IVA tax. This option is used to register purchase withholdings.

- 

Code ATS: Configure only for income tax withholding codes, as it is necessary to register a withholding.

In the Definition tab:

- 

Tax Grids: Configure the code of a 104 form if it is an IVA tax, and the code of a 103 form if it is an income tax withholding code.

See also

[ Configuring taxes](../accounting/taxes.html)

### Document types[](#document-types)

To access or configure document types, go to Accounting ‣ Configuration ‣ Document Types. Each document type can have a unique sequence per journal where it is assigned. As part of the localization, the document type includes the country where the document is applicable; also, the data is created automatically when the localization module is installed. The information required for the document types is included by default and doesn’t need to be changed.

### Company and contact[](#company-and-contact)

See also

[ Configure a company or individual contact](../../essentials/contacts.html)

The following fields should be completed for localization purposes on the contact form:

- 

Name: Enter the company or individual’s name.

- 

Address: The Street sub-field is required to confirm electronic invoices.

- 

Identification Number: For a company, enter the Ruc. For individuals, enter the Cédula or Passport number.

- 

SRI Taxpayer Type: Select the contact’s SRI taxpayer type.

- 

Phone: Enter the company or individual’s phone number.

- 

Email: Enter the company or individual’s email. This email is used to send electronic documents, such as invoices.

Note

 The SRI Taxpayer Type indicated on the contact form determines which[ VAT and profit withholding](#localizations-ecuador-vat-withholding)taxes apply when using this contact on a vendor bill.

### Electronic documents[](#electronic-documents)

To upload information for electronic documents, go to Accounting ‣ Configuration ‣ Settings, and scroll to the Ecuadorian Localization section.

Configure the following information, starting with the Electronic Invoicing section:

- 

Company legal name

- 

 Regime: Select whether the company is in the Regular Regime (without additional messages in the RIDE)or is qualified as in the RIMPE Regime.

- 

Special Taxpayer Number: If the company is qualified as a special taxpayer, complete this field with the company’s corresponding tax contributor number.

- 

Forced to Keep Accounting Books: Enable this option if needed.

Withholding section:

- 

Consumables: Enter the code of the default withholding tax used when purchasing goods.

- 

Services: Enter the code of the default withholding tax used when purchasing services.

- 

Credit Card: Enter the code of the default withholding tax used when purchasing with credit cards.

- 

Withhold Agent Number: Enter the company’s withholding agent resolution number, if applicable.

SRI Connection section:

- 

Certificate file for SRI: Select the company’s SRI certificate. Click** SRI Certificates to upload one, if necessary.

- 

Use production servers: Enable this option if electronic documents are used in the production environment; leave it disabled if the testing environment is used instead.

Withholding accounts section:

- 

Sales Tax Base Account: Enter the company’s sales tax base account.

- 

Purchase Tax Base Account: Enter the company’s sales tax purchase account.

Important

 When using the testing environment, EDI data is sent to test servers.

Note

- 

 The values entered in the Consumables and Services withholding fields are used as default values for domestic** only when** no withholdings are set up on the* SRI Taxpayer Type*.

- 

The entered Credit Card withholding value is always applied when a credit or debit card SRI payment method is used.

### VAT withholding[](#vat-withholding)

Note

 This configuration applies only if the SRI recognizes the company as a withholding agent. If not, skip this step.

To configure a VAT withholding, go to Accounting ‣ Configuration ‣ Taxpayer Type SRI. Then, configure the Name of the taxpayer type, the Goods VAT Withholding, and the Services VAT Withholding.

Tip

 If the Taxpayer Type is Rimpe, configure the Profit Withhold percentage.

### Printer points[](#printer-points)

*Printer points* need to be configured for each type of electronic document used, such as customer invoices, credit notes, and debit notes.

To configure printer points, navigate to Accounting ‣ Configuration ‣ Journals. For each electronic document, click New, and enter the following information on the journal form:

- 

Journal Name: Enter in this format:`[Emission Entity]-[Emission Point][Document Type]`, e.g.,`001-001 Sales Documents`.

- 

Type: Refers to the journal type; select Sales.

Once the Type is selected, complete the following fields:

- 

Use Documents?: Enable this option if legal invoicing (invoices, debit/credit notes) is used, as this is the standard configuration. If not, select the option to record accounting entries unrelated to legal invoicing documents, such as receipts, tax payments, or journal entries.

- 

Emission Entity: Enter the facility number.

- 

Emission Point: Enter the printer point.

- 

Emission address: Enter the address of the facility.

In the Journal Entries tab, under the Accounting information section, fill in the following fields:

- 

Default Income Account: Enter the default income account.

- 

Dedicated Credit Note Sequence: Enable this option if* credit notes* should be generated from this printer point (i.e., the journal).

- 

Dedicated Debit Note Sequence: Enable this option if* debit notes* should be generated from this printer point (i.e., the journal).

- 

Short Code: Enter a unique 5-digit code for the accounting entry sequence (e.g., VT001).

Customer invoices, credit notes, and debit notes must use the same journal as the Emission Point, whereas the Entity Point should be unique per journal.

Finally, in the Advanced Settings tab, check the Electronic invoicing checkbox to enable sending XML/EDI invoices.

See also

[ Electronic invoicing (EDI)](../accounting/customer_invoices/electronic_invoicing.html)

### Withholding[](#withholding)

To define a* withholding journal*, go to Accounting ‣ Configuration ‣ Journals. For each withholding journal, click New, and enter the following information:

- 

Journal Name: Enter this format:`[Emission Entity]-[Emission Point][Document Type]`, e.g.,`001-001 Withholding`.

- 

Type: Refers to the journal type. Select Miscellaneous.

- 

Withhold Type: Select Purchase Withhold.

Once the Type and Withhold Type are selected, complete the following fields:

- 

Emission Entity: Enter the facility number.

- 

Emission Point: Enter the printer point.

- 

Emission address: Enter the address of the facility.

In the Journal Entries tab, under the Accounting information section, fill in the following fields:

- 

Default Account: Configure the default income account.

- 

Short Code: Enter a unique 5-digit code for the accounting entry sequence (e.g.,`WT001`).

Finally, in the Advanced Settings tab, check the Electronic invoicing checkbox to enable sending XML/EDI invoices.

### Reporting[](#reporting)

Ecuadorian companies submit fiscal reports to the SRI, with Odoo supporting two main ones:**reports 103** and** 104**.

To get these reports, go to Accounting ‣ Reporting ‣ Tax Return. Click the** Report:icon and select` 103(EC)`or` 104(EC)`.

#### Report 103[](#report-103)

This report details income tax withholdings in a given period and can be reported monthly or semi-annually. It includes information about base, tax amounts, and tax codes and can be used for SRI reporting.

#### Report 104[](#report-104)

This report details VAT tax and VAT withholding for a given period and can be generated monthly or semi-annually. It includes information about base, tax amounts, and tax codes and can be used for SRI reporting.

#### ATS report[](#ats-report)

To enable downloading the ATS ATS report in XML format,[install](../../general/apps_modules.html)the* ATS Report*(`l10n_ec_reports_ats`) module.

Note

 The Ecuadorian* ATS Report* module depends on the previous installation of the* Accounting* app and the* Ecuadorian EDI module*.

##### Configuration[](#configuration)

To issue electronic documents, ensure the company is configured as explained in the[ electronic invoice](#localizations-ecuador-company-contact)section. In the ATS, every document generated in Odoo, such as[ invoices](#localizations-ecuador-customer-invoice),[vendor bills](#localizations-ecuador-vendor-bill),[sales](#localizations-ecuador-customer-withholdings)and[ purchases withholdings](#localizations-ecuador-purchase-withholding),[credit notes](#localizations-ecuador-credit-notes), and[ debit notes](#localizations-ecuador-debit-notes), is included.

###### Vendor bills[](#vendor-bills)

When generating a[ vendor bill](#localizations-ecuador-vendor-bill), register the authorization number from the vendor’s invoice. To do so, go to Accounting ‣ Vendors ‣ Bills and select the bill. Then, enter the number from the vendor’s invoice in the Authorization Number field.

###### Credit and debit notes[](#credit-and-debit-notes)

When creating a[ credit](#localizations-ecuador-credit-notes)or[ debit](#localizations-ecuador-debit-notes)note manually or through an import, link it to the sales invoice it modifies.

Note

 Some information is required to the documents before downloading the ATS file. For example, add the* Authorization Number* and the* SRI Payment Method* to documents when needed.

##### XML generation[](#xml-generation)

To generate the ATS report, go to Accounting ‣ Reporting ‣ Tax Return. Choose a period for the desired ATS report, then click ATS. Then, upload the downloaded XML file to* DIMM Formularios*.

Note

 When downloading the ATS report, Odoo generates a warning pop-up alerting the user if a document(s) has missing or incorrect data. Nevertheless, the XML file can still be downloaded.

## Accounting[](#accounting)

### Sales documents[](#sales-documents)

#### Customer invoice[](#customer-invoice)

Customer invoices, electronic documents[ created from sales orders or manually](../accounting/customer_invoices/overview.html), must contain the following data and, once validated, are sent to the SRI:

- 

Journal: Select the option matching the customer invoice’s printer point.

- 

Document Type: Type the document type in this format:`(01)Invoice`.

- 

Payment Method (SRI): Select how the invoice will be paid.

#### Customer credit note[](#customer-credit-note)

[Customer credit notes](../accounting/customer_invoices/credit_notes.html)are electronic documents sent to the SRI once validated.[Credit notes](../accounting/customer_invoices/credit_notes.html#accounting-credit-notes-issue-credit-note)can only be registered from a validated (posted) invoice.

Keep the Document Type on(04) Credit Note in the Credit note window.

Filling out a credit note follows the same process as completing an[ invoice](../accounting/customer_invoices.html#accounting-invoice-creation).

Note

 When creating the first credit note, select Reverse and assign the first credit note number or, by default, Odoo assigns` NotCr 001-001-000000001` as the first credit note number.

#### Customer debit note[](#customer-debit-note)

[Customer debit notes](../accounting/customer_invoices/credit_notes.html#accounting-credit-notes-issue-debit-note)are electronic documents sent to the SRI once validated. They can only be registered from a validated (posted) invoice.

In the Use Specific Journal of the Create Debit Note window, select the printer point for the credit note or leave it empty to use the same journal as the original invoice.

#### Customer withholding[](#customer-withholding)

Customer withholdings are non-electronic documents issued by the client to apply a withholding to a sale. They can only be registered from a validated (posted) invoice.

On the invoice, click Add Withhold and complete the following information in the Customer withholding window:

- 

Document Number: Enter the withholding number.

- 

Withhold Lines: Select the taxes that the customer is withholding.

Before validating the withholding, review that the amounts for each tax are the same as the original document.

### Purchase documents[](#purchase-documents)

#### Vendor bill[](#vendor-bill)

[Vendor bills](../accounting/vendor_bills.html), non-electronic documents created from purchase orders or manually, require a specific[ vendor bill journal](#localizations-ecuador-vendor-bills-journal).

##### Vendor bills journal[](#vendor-bills-journal)

Use the following configuration to set up the vendor bills journal:

- 

Select Purchase as the Type.

- 

**Do not** tick the Purchase Liquidations checkbox.

- 

Add a Default Expense Account.

To configure a vendor bill, make sure also to complete the following Ecuador-specific fields:

- 

Document Type: Enter this document type:`(01)Invoice`.

- 

Document number: Enter the document number.

- 

Payment Method (SRI): Select how to pay the vendor bill.

Important

 When creating the purchase withholding, verify that the bases (base amounts) are correct. If the amount of the tax in the Vendor bill needs to be edited, click Edit. Or, from the Journal Items tab, click Edit and set the adjustment as desired.

#### Purchase liquidation[](#purchase-liquidation)

*Purchase liquidations* are electronic documents sent to the SRI once they’re validated. Companies issue them when they make a purchase, but the vendor does not provide an invoice due to one or more of the following reasons:

- 

Non-residents of Ecuador provided services.

- 

Foreign companies provided services without residency or facility in Ecuador.

- 

Purchase of goods or services from natural persons not registered with a RUC, who cannot issue sales receipts or customer invoices.

- 

Reimbursement for purchasing goods or services must be given to employees in a dependency relationship (full-time employee).

- 

Members of collegiate bodies have provided services in the exercise of their function.

In these cases, a[ purchase liquidation journal](#localizations-ecuador-purchase-liquidation-journal)must be created.

##### Create a purchase liquidation journal[](#create-a-purchase-liquidation-journal)

To create a* purchase liquidations* journal, enter the following information:

- 

Journal Name: Enter this format:`[Emission Entity]-[Emission Point][Document Type]`, e.g.,`001-001 Purchase Liquidations`.

- 

Type: Refers to the journal type. Select Purchase.

Once the Type is selected, complete the following fields:

- 

Purchase Liquidations: Tick this checkbox to enable purchase liquidations.

- 

Use Documents?: Enable this option if legal invoicing (invoices, debit/credit notes) is used, as this is the standard configuration. If not, select the option to record accounting entries unrelated to legal invoicing documents, such as receipts, tax payments, or journal entries.

- 

Emission Entity: Enter the facility number.

- 

Emission Point: Enter the printer point.

- 

Emission address: Enter the address of the facility.

- 

Short Code: Enter a unique 5-digit code for the accounting entry sequence (e.g.,`PT001`).

Finally, in the Advanced Settings tab, check the Electronic invoicing checkbox to enable sending XML/EDI invoices.

##### Create a purchase liquidation[](#create-a-purchase-liquidation)

Purchase liquidations, created from* purchase orders* or manually from* vendor bills*, must contain the following data:

- 

Vendor: Enter the vendor’s information.

- 

Journal: Select the Purchase Liquidation journal with the correct printer point.

- 

Document Type: Enter this document type:`(03)Purchase Liquidation`.

- 

Document number: Enter the document number (sequence). This must only be entered once, and the sequence will automatically be assigned to the subsequent documents.

- 

Payment Method (SRI): Select how to pay the invoice.

- 

Products: Specify the product with the correct taxes.

Then, validate the Purchase Liquidation.

#### Purchase withholding[](#purchase-withholding)

*Purchase withholdings* are electronic documents sent to the SRI once they’re validated. They can only be registered from a validated (posted) invoice.

On the invoice, click Add Withhold and complete the following fields in the Withhold window:

- 

Document number: Enter the document number (sequence). This must only be entered once, and the sequence will automatically be assigned for the next documents.

- 

Withhold lines: The taxes appear automatically according to the configuration of products and vendors. Review if the taxes and tax support are correct. If not, edit and select the correct taxes and tax support.

Then, validate the Withholding.

Note

 Tax support types must be configured on the Vendor Bill. To do so, go to the tax applied on the Vendor Bill and change the Tax Support there.

A withholding tax can be divided into two or more lines, depending on whether two or more withholding percentages apply.

Example

 Odoo suggests a VAT withholding of 30% with tax support 01. VAT withholding of 70% can be added to a new line with the same tax support. Odoo allows it if the base total matches the Vendor Bill’s total.

### Expense reimbursement[](#expense-reimbursement)

Expense reimbursements apply to the following cases:

- 

Individual: reimbursement to an employee for miscellaneous expenses (e.g., purchase liquidations)

- 

Legal Entity: reimbursement for incurred expenses, such as representation expenses (e.g., hiring a lawyer)

To enable expense reimbursement, make sure a[ purchase liquidation journal](#localizations-ecuador-purchase-liquidation)has been created for an individual or a[ vendor bills journal](#localizations-ecuador-vendor-bill)for a legal entity.

Note

 In the vendor bills journal, be sure the following necessary configurations are set for a legal entity:

- 

Select Purchase as the Type.

- 

**Do not** tick the Purchase Liquidations checkbox.

- 

Add a Default Expense Account.

Next, to create a reimbursement,[create a vendor bill](#localizations-ecuador-vendor-bill)using the* purchase liquidation* or* vendor bills* journal. On the vendor bill, configure the following fields:

- 

Vendor: This field should be an employee.

- 

Document Type: Verify that this field is accurately populated from the journal.

- 

Payment Method (SRI): Select a payment method.

- 

Reimbursement Lines tab: Click Auto Fill Invoice Lines to automatically populate the invoice lines or add the expenses line by line, and provide the following details for each expense:

  - 

Partner or authorization number

  - 

 Date

  - 

 Document Type

  - 

 Document Number

  - 

 Tax Base

  - 

 Tax

 Then, click Confirm Vendor Bill and Process Now. The XML and authorization number for the purchase liquidation are recorded, and the purchase withholding created from this vendor bill includes the reimbursement information.

### Electronic delivery guide[](#electronic-delivery-guide)

An* Electronic Delivery Guide* in Ecuador is a legal document that supports the transportation of goods or merchandise from one place to another within the national territory. It is issued by the sender of the goods and aims to record and justify the movement of products to avoid legal or tax issues. It is a fiscal requirement mandated by the* Internal Revenue Service (SRI)*.

Important

 Make sure to[ install](../../general/apps_modules.html)the Ecuadorian Delivery Guide(`l10n_ec_edi_stock`) module.

#### Transporter[](#transporter)

To create a new carrier (transporter), first[ create a new contact](../../essentials/contacts.html)and fill out the contact information as a Company. Make sure the following fields are complete:

- 

Identification Number: Select RUC and type the carrier’s RUC number.

- 

SRI Taxpayer Type: Select Companies - Legal Entities as the partner position in the tax pyramid to automate the computation of VAT withholdings.

#### Certificate file for SRI[](#certificate-file-for-sri)

To upload the certificate file for SRI, go to Accounting ‣ Configuration ‣ Settings, scroll to the Ecuadorian Localization section, and click** SRI Certificates in the SRI Connection section. Then, to create a new certificate, click New and fill out the following fields:

- 

Name: The title of the certificate.

- 

Certificate: Use the Upload your file button to upload the SRI certificate.

- 

Certificate Password: Include the password to decrypt the PKS file if required.

Once the certificate is created, click Settings to go back to the settings and ensure the certificate is selected in the Certificate file for SRI field and the Use production servers checkbox is ticked.

#### Warehouse configuration[](#warehouse-configuration)

To configure a warehouse, first[ create a new warehouse](../../inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html). Enter the following data for each warehouse that generates an electronic delivery guide:

- 

Entity Point: the emission entity number given by the SRI

- 

 Emission Point: the emission point number given by the SRI

- 

 Next Delivery Guide Number: the forwarding tracking number (editable after first saving the warehouse).

#### Generate an electronic delivery guide[](#generate-an-electronic-delivery-guide)

Once the[ delivery](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)from inventory is created during the sales workflow, make sure the following fields are complete in the Delivery Guide section on the Additional info tab:

- 

Transporter: Enter the[ contact](#localizations-ecuador-transporter)created.

- 

Plate Number: Enter the vehicle plate number.

- 

Transfer Reason: By default,Goods dispatch is set; modify as needed.

- 

Start date: Automatically set to the creation date (editable).

- 

End date: Automatically set to 15 days after the start date (editable).

Click Validate, then Generate Delivery Guide. Subsequently, the following information will be available in the Delivery Guide section:

- 

Authorization date: date on which the government authorizes the document.

- 

Authorization number: EDI authorization number (same as access key).

- 

Delivery Guide Status: status of the delivery guide.

To receive the XML and PDF, an email can be sent to the contact used in the Delivery Address field - this is an optional and manual step; the Send Email button needs to be clicked.

## eCommerce[](#ecommerce)

The[ ATS Report module](#localizations-ecuador-ats)enables the following:

- 

Choose the* SRI Payment Method* for each payment method’s configuration.

- 

Customers can manually input their identification type and number during eCommerce checkout.

- 

Automatically generate a valid electronic invoice for Ecuador at the end of the checkout process.

See also

[ eCommerce documentation](../../websites/ecommerce.html)

### Online payments[](#online-payments)

To enable online payments, add the relevant[ payment provider(s)](../payment_providers.html)and configure the necessary[ payment methods](../payment_providers.html#payment-providers-payment-methods). It is mandatory to set the SRI Payment Method for each method.

Note

 Adding the SRI Payment Method is necessary to correctly generate the electronic invoice from an eCommerce sale. Select a** payment method** to access its configuration menu and field.

### Automatic invoice[](#automatic-invoice)

[Invoices](../../websites/ecommerce/order_handling.html#ecommerce-handling-invoices)can be generated after the checkout process.

Tip

 The invoice’s email template can be modified from the Invoice Email Template field under the Automatic Invoice option.

Important

 The sales journal used for invoicing is the first in the priority sequence in the Journal menu.

### Identification type and number[](#localizations-ecuador-ecommerce-workflow)

During the checkout process, the client making a purchase will have the option to indicate their identification type and number. This information is required to generate the electronic invoice after the checkout is completed correctly.

Note

 Verification is done to ensure the Identification Number field is completed and has the correct number of digits. For RUC identification, 13 digits are required, and for Cédula, 9 digits are required.

After finishing the checkout process, a confirmed invoice is generated, ready to be sent manually or asynchronously to the SRI.

## Point of sale electronic invoicing[](#point-of-sale-electronic-invoicing)

Make sure the* Ecuadorian module for Point of Sale*(`l10n_ec_edi_pos`) is[ installed](#localizations-ecuador-module-installation)to enable the following features and configurations:

- 

Choose the SRI payment method in each payment method configuration.

- 

Manually input the customer’s identification type and number when creating a new contact on* POS*.

- 

Automatically generate a valid electronic invoice for Ecuador at the end of the checkout process.

### Payment method configuration[](#payment-method-configuration)

To[ create a payment method for a point of sale](../../sales/point_of_sale/payment_methods.html), go to Point of Sale ‣ Configuration ‣ Payment Methods. Then, set the SRI Payment Method in the payment method form.

### Invoicing flows[](#invoicing-flows)

#### Identification type and number[](#localizations-ecuador-identification-type-number)

The P0S cashier can[ create a new contact for a customer](../../sales/point_of_sale/use.html#pos-use-customers)who requests an invoice from the POS register.

The* Ecuadorian Module for Point of Sale* adds two new fields to the contact creation form:Identification Type and Tax ID.

Note

 As the identification number length differs depending on the identification type, Odoo automatically checks the Tax ID field when saving the contact form. To manually ensure the length is correct, know that the RUC and Citizenship types require 13 and 10 digits, respectively.

#### Electronic invoice: anonymous end consumer[](#electronic-invoice-anonymous-end-consumer)

When clients do not request an electronic invoice for their purchase, Odoo automatically sets the customer as Consumidor Final and generates an electronic invoice anyway.

Note

 If the client requests a credit note due to a return of this type of purchase, the credit note should be made using the client’s real contact information. Credit notes cannot be created for* Consumidor Final* and can be managed[ directly from the POS register](../../sales/point_of_sale/use.html#pos-use-refund).

#### Electronic invoice: specific customer[](#electronic-invoice-specific-customer)

If a customer requests an invoice for their purchase, it is possible to select or create a contact with their fiscal information. This ensures the invoice is generated with accurate customer details.

Note

 If the client requests a credit note due to a return of this type of purchase, the credit note and return process can be managed[ directly from the POS register](../../sales/point_of_sale/use.html#pos-use-refund).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/ecuador.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](egypt.html)|
- [previous](denmark.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Ecuador]()