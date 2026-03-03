> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/mexico.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/mexico.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/mexico.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/mexico.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/mexico.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/mexico.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/mexico.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/mexico.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/mexico.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/mexico.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/mexico.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/mexico.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/mexico.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/mexico.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/mexico.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/mexico.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/mexico.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/mexico.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/mexico.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/mexico.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/mexico.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](netherlands.html)|
- [previous](malaysia.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Mexico]()

# Mexico[](#mexico)

## Modules[](#modules)

The following modules are automatically installed with the Mexican localization:
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 Mexico - Accounting
 | 

` l10n_mx`
 | 

 The default[ fiscal localization package](../fiscal_localizations.html)adds accounting characteristics for the Mexican localization, such as: the most common taxes and the chart of accounts — based on[ the SAT account grouping code](https://www.gob.mx/cms/uploads/attachment/file/151586/codigo_agrupador.pdf).
 | 

EDI for Mexico
 | 

` l10n_mx_edi`
 | 

 Includes all the technical and functional requirements to generate and validate[ electronics documents](../accounting/customer_invoices/electronic_invoicing.html)— based on the technical documentation published by the SAT. This allows you to send invoices (with or without addendums) and payment complements to the government.
 | 

Odoo Mexican Localization Reports
 | 

` l10n_mx_reports`
 | 

 Adapts reports for Mexico’s electronic accounting: chart of accounts, trial balance, and DIOT.
 | 

Mexico - Month 13 Trial Balance
 | 

` l10n_mx_reports_closing`
 | 

 Necessary to create the closing entry (also known as the* month 13 move*).
 | 

Odoo Mexican XML Polizas Export
 | 

` l10n_mx_xml_polizas`
 | 

 Allows the export of XML files of journal entries for a compulsory audit.

The following modules are optional. It’s recommended to[ install](../../general/apps_modules.html#general-install)them* only* if meeting a specific requirement for the business.
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 EDI for Mexico (Advanced Features)
 | 

`l10n_mx_edi_extended`
 | 

 Adds the external trade complement to invoices (a legal requirement for selling products to foreign countries).
 | 

Mexico - Electronic Delivery Guide
 | 

` l10n_mx_edi_stock`
 | 

 Lets you create a* Carta Porte*: A bill of lading that proves to the government you are sending goods between A & B with a signed electronic document. It will also install the[ Fleet](../../hr/fleet.html)app.
 | 

Odoo Mexico Localization for Stock/Landing
 | 

` l10n_mx_edi_landing`
 | 

 Allows managing customs numbers related to landed costs in electronic documents.
 | 

CFDI 4.0 fields for sale orders
 | 

` l10n_mx_edi_sale`
 | 

 Adds extra fields to the[ Sales](../../sales/sales.html)module to comply with the Mexican Electronic Invoicing
 | 

 Mexican Localization for the Point of Sale
 | 

` l10n_mx_edi_pos`
 | 

 Adds extra fields to the[ Point of Sale](../../sales/point_of_sale.html)module to comply with the Mexican Electronic Invoicing
 | 

 Mexican Localization for eCommerce
 | 

` l10n_mx_edi_website_sale`
 | 

 Adds extra fields to the[ eCommerce](../../websites/ecommerce.html)module to comply with the Mexican electronic invoicing requirements

 See also

 Payroll module information is available[ here](../../hr/payroll/payroll_localizations/mexico.html).

## Video tutorials[](#video-tutorials)

Videos on the Mexican localization are also available. Basic workflows and most topics covered on this page are also available in video format, please check out the following:

- 

[Odoo Smart Tutorial - Mexican localization](https://www.odoo.com/es/slides/smart-tutorial-localizacion-de-mexico-173)

- 

[Basic configurations and YouTube playlist](https://www.youtube.com/watch?v=TjWddMtQRfc&list=PL1-aSABtP6ACcwRzy_cdx-avDoNfSvooD&index=22)

## Localization overview[](#localization-overview)

The Odoo Mexican localization modules allow for the signing of electronic invoices, according to the specifications of the SAT for[ version 4.0 of the CFDI](http://omawww.sat.gob.mx/tramitesyservicios/Paginas/documentos/Anexo_20_Guia_de_llenado_CFDI.pdf), a legal requirement, as of January 1, 2022. These modules also add relevant accounting reports including the DIOT, enable foreign trade, and enable the creation of delivery guides.

Note

 In order to electronically sign any documents in Odoo, the Sign application must be installed.

See also

- 

[ Documentation on e-invoicing’s legality and compliance in Mexico](../accounting/customer_invoices/electronic_invoicing/mexico.html)

- 

[Mexican Payroll signing and configurations](../../hr/payroll/payroll_localizations/mexico.html)

### Requirements[](#requirements)

It is necessary to meet the following requirements before configuring the Mexican localization modules in Odoo:

- 

Be registered in the SAT with a valid RFC.

- 

Have a[ Certificado de Sello Digital / Digital Seal Certificate](https://www.gob.mx/sat/acciones-y-programas/certificado-de-sello-digital)(CSD).

- 

Choose a PAC. Currently, Odoo works with the following PAC s:[Solución Factible](https://solucionfactible.com/contenido/productos/timbrado/general#dos),[Quadrum](https://cfdiquadrum.com.mx/odoo/), and[ SW Sapien - Smarter Web](https://info.sw.com.mx/sw-smarter-odoo).

### Company[](#company)

After installing the correct modules, the next step is to verify that the company is configured with the correct data. To do so, go to Settings ‣ Users & Companies ‣ Companies, and select the company to configure.

Enter the full Address in the resulting form, including:ZIP code,State,Country, and RFC(Tax ID number).

According to the requirements of the CFDI 4.0, the name of the main company contact** must** match the business name registered in the SAT, without the legal entity abbreviation. This is the same for the ZIP code.

Important

 From a legal point of view, Mexican companies** must** use the local currency (MXN). To use another currency, let MXN be the default currency and use a[ pricelist](../../sales/sales/products_prices/prices/pricing.html)instead.

Next, go to Accounting ‣ Settings, and scroll to the MX Electronic invoicing section. Under Service Tax Administration (SAT), select the Fiscal Regime that applies to the company from the drop-down list, and click Save.

Tip

 In order to test the Mexican localization, configure the company with a real address within Mexico (including all fields). Add` EKU9003173C9` as the Tax ID and` ESCUELA KEMPER URGATE` as the Company Name. For the Fiscal Regime, use General de Ley Personas Morales.

### Branches[](#branches)

When using branches, all the invoicing information will be taken from the main company except for the zip. Unless the RFC is set on the branch, then the information will be taken directly from the branch.

Branches enable users to establish multiple brands within the same parent company. Additionally, when different fiscal regimes are required for invoicing purposes, it is necessary to create a branch for each regime. By default, the regime is inherited from the parent company. However, if the regime is explicitly set on the branch, Odoo will adopt the regime applicable to that branch.

### Contacts[](#contacts)

Note

[ Install](../../general/apps_modules.html#general-install)the** Contacts** application to access contact records.

To create a contact that can be invoiced, go to the Contacts app and click New. Then, enter the contact name, full Address including the ZIP code,State,Country, and RFC(Tax ID).

Important

 As with the company itself, all contacts must have their correct business name registered in the SAT. The Fiscal Regime must also be added in the Sales & Purchase tab.

Warning

 Having a RFC(Tax ID) set but no Country configured may result in incorrect invoices.

### Taxes[](#taxes)

In order to properly sign invoices, set the[ Factor Type](#l10n-mx-factor-type)and[ Tax Object](#l10n-mx-tax-object)fields on sales taxes.

Tip

 RESICO ISR withholdings and some IEPS taxes are created automatically, but the feature is not active by default. To enable it, go to Accounting ‣ Configuration ‣ Taxes.

#### Factor type[](#factor-type)

Both the** Factor Type** and** SAT Tax Type** fields are pre-loaded in the default taxes.

For new taxes, set these fields in Accounting ‣ Configuration ‣ Taxes and click New. Set the Tax Type to Sales. In the Advanced Options tab, fill SAT Tax Type and Factor Type fields.

Odoo supports four groups of SAT Tax Types:IVA,ISR,IEPS, and Local Taxes.

If the factor type is Quota, standard calculation methods cannot be used. Instead, set the tax calculation computation to Custom Formula.

Example
\[result = quantity * 6.455\]

- 

*quantity*= the number of items in the transaction

- 

* 6.455*= the quota value (a fixed amount per unit)

- 

Only per-unit quotas are supported, not quotas based on other factors

 Tip

 Mexico manages two different kinds of 0% VAT to accommodate two scenarios:

- 

For* 0% VAT*, set the Factor Type to Tasa

- 

 For* VAT Exempt*, set the Factor Type to Exento

 Note

 Local taxes are generated in a separate node in the XML file, these do not get validated by the PAC.

Warning

 Quotas and custom formulas require the Define Taxes as Python Code module. See[ Taxes](../accounting/taxes.html).

#### Tax object[](#tax-object)

One requirement of the CFDI 4.0 is that the resulting XML file handles the breakdown of taxes of the operation in accordance with the regulation. There are eight different possible values that are added in the XML file:

- 

`01`: No tax Object: This value is added automatically if the invoice line doesn’t contain any taxes.

- 

`02`: Tax Object: This is the default configuration of any invoice line that contains taxes.

- 

`03`: Tax Object and doesn’t require breakdown: This can only be added manually.

- 

`04`: Tax Object and doesn’t have tax: This can only be added manually.

- 

`05`: Tax Object, VAT for PODEBI: This can only be added manually.

- 

`06`: VAT Object, No VAT forwarded: This object will be selected when there is an ISR withholding and no VAT tax.

- 

`07`: No VAT forwarded,IEPS breakdown: This object will be selected when there is an ISR withholding,IEPS tax and no VAT tax.

- 

`08`: No VAT forwarded,IEPS breakdown: This object can only be added manually.

Warning

 Using either 01, 03, 04, or 05 will remove the tax node from the XML file.

Important

 The IEPS breakdown status affects the behavior of the tax objects due to the missing IEPS when the breakdown does not happen.

#### Local taxes[](#local-taxes)

Local taxes (e.g.,*ISH*,*Cedullar*) require a separate XML node and may not follow standard tax logic.

When configuring a local tax, its name appears in the local tax complement. The rate is treated as a withholding if negative, or carried forward if positive.

#### IEPS breakdown[](#ieps-breakdown)

By default Odoo hides the IEPS in the invoices so that the subtotal on which the VAT is calculated includes the amount of IEPS, this is to ensure that Fiscal Regimes that do not require it, do not receive it.

It is possible to make the IEPS visible in the XML by selecting the IEPS Breakdown checkbox inside each contact on the Sales & Purchase tab.

Important

 When using either[ eCommerce invoicing](#l10n-mx-ecommerce)or the[ Self invoicing portal](#l10n-mx-pos-portal), the customer will have the option to decide whether or not to have the IEPS breakdown.

#### Other tax configurations[](#other-tax-configurations)

The Mexican Localization uses[ cash basis taxes](../accounting/taxes/cash_basis.html). When registering a payment, Odoo carries out the movement of taxes from the* Cash Basis Transition Account* to the account set in the Definition tab of the tax record set on the invoice or bill line. For such movement, a tax base account is used: (899.01.99 Base Imponible de Impuestos en Base a Flujo de Efectivo) in the journal entry when reclassifying taxes.**Do not delete this account**.

### Withholdings[](#withholdings)

By default, Odoo includes withholdings with special distributions to allocate VAT.

When registering an invoice, add the withholding and its corresponding VAT. Both must be included on the vendor bill to ensure correct accounting. Using[ fiscal positions](../accounting/taxes/fiscal_positions.html)is recommended so the cash-basis entry properly splits the distribution.

Example

 For a lease vendor bill of` 10000 MXN`, the` 10.67%`lease withholding corresponds to a` 16%VAT 2/3 H`. Both taxes must be applied together to reflect the correct accounting.

Note

 Withholdings CFDI is not currently supported. Consult with an accountant the proper distribution.

### Products[](#products)

To configure products, go to Accounting ‣ Customers ‣ Products. Open an existing product or click New. In the Accounting tab, set the UNSPSC Product Category. Products and categories can be set manually, or through[ a bulk import](../../essentials/export_import_data.html).

Note

 All products need to have a SAT code associated with them in order to prevent validation errors.

### Electronic invoicing[](#electronic-invoicing)

#### PAC credentials[](#pac-credentials)

After processing your[ Private Key (CSD)](https://www.sat.gob.mx/aplicacion/16660/genera-y-descarga-tus-archivos-a-traves-de-la-aplicacion-certifica)with the SAT, you** must** register directly with the[ PAC](#l10n-mx-requirements)of your choice before you start creating invoices from Odoo.

Once you’ve created your account with any of these providers, go to Accounting ‣ Configuration ‣ Settings and navigate to the MX Electronic invoicing section. Under the Authorized Certification Provider (PAC)section, enter the name of your PAC with your credentials (PAC username and PAC password).

Tip

 To test the electronic invoicing without credentials, activate the MX PAC test environment checkbox, and select Solucion Factible as the PAC. It is not required to add a username or password for a test environment.

#### .cer and .key certificates[](#cer-and-key-certificates)

The[ digital certificates of the company](https://www.gob.mx/tramites/ficha/certificado-de-sello-digital/SAT139)must be uploaded within the Certificates section. To do so, navigate to Settings ‣ General Settings ‣ Certificates and Keys.

Under Manage your certificates, click the** Keys link to access the Keys list view. Click Create, upload the digital Key file(`.key` file), add a Name to the key, and enter the Private key password.

From Settings ‣ General Settings ‣ Certificates and Keys, select Certificates to access the Certificate list view. Click Create, upload the digital Certificate(`.cer` file), add a Name to the certificate, and select the Private Key created on the previous step from the drop-down menu.

Note

 The Certificate Password and Public Key fields on Certificate records are optional.

Tip

 In order to test the electronic invoicing, the following SAT test certificates are provided:

- 

[`Certificate`](../../../_downloads/b59328d6458977aebd30f2f8286679e1/certificate.cer)

- 

[`Certificate Key`](../../../_downloads/19f36789d1d2bc50ef639d1141721304/certificate.key)

- 

**Password**:`12345678a`

##  Accounting[](#accounting)

### Electronic invoicing[](#l10n-mx-e-invoicing)

The invoicing process in Odoo is based on[ Annex 20](http://omawww.sat.gob.mx/tramitesyservicios/Paginas/anexo_20.htm)version 4.0 of electronic invoicing of the SAT.

#### Customer invoices[](#customer-invoices)

To start invoicing from Odoo, a customer invoice must be created using the[ standard invoicing flow](../accounting/customer_invoices.html).

While the document is in draft mode, changes can be made to it, some fields take values previously set on the sale order or the contact.

The fields that need to be reviewed are:

- 

CFDI to public.

- 

Usage

- 

 Payment Policy

- 

 Payment Method (If Payment Policy is not set as PPD)

Tip

 Usage,Payment Policy and Payment Method can be previously set on a sale order and/or can be set on the contact for every invoice.

The payment policy is a selectable field on the invoice and can be manually set to the required policy, however if no policy is selected, Odoo will compute an automatic policy based on the following general rules:

The value will be set to PUE if the due date in which the payment is expected is within the current month, in case the date is outside the current month, the policy will be set to PPD instead.

Warning

 If the payment policy is not selected and PPD policy is expected, either select an invoice Due Date on a different month than the current one, or choose Payment terms that imply changing the due month (i.e.,30 Days, or 15 Days, as long as they fall on the next month).

After clicking on Confirm in the customer invoice, click on the Send button to process the invoice with the government. Make sure that the CFDI checkbox is marked.

After receiving the signed document back from the government, the Fiscal Folio field appears on the document, and the XML file appears both in the CFDI tab and attached in the chatter.

If an email address is configured on the customer contact record, marking the by Email and CFDI checkboxes sends both the XML and PDF files together.

To download the PDF file locally, click the Print button.

Tip

 When clicking Update SAT, the SAT status field on the invoice will confirm if the XML file is** Validated** in the SAT.

On a testing environment, the message Not Found will always come up.

Warning

 If the partner does not contain the Country or Zip the invoicing is assumed as a CFDI to public and the invoicing will be addressed to the generic customer. If however, these fields are left empty and the user unticks the CFDI to public checkbox, a pop-up will appear blocking the operation.

#### Credit notes[](#credit-notes)

While an invoice is a document type “I” (Ingreso), a credit note is a document type “E” (Egreso).

An addition to the[ standard flow for credit notes](../accounting/customer_invoices/credit_notes.html)is that, as a requirement of the SAT, there has to be a relation between a credit note and an invoice through the fiscal folio.

Because of this requirement, the field CFDI Origin adds this relation with a` 01|`, followed by the fiscal folio of the original UUID.

Tip

 For the CFDI Origin field to be automatically added, use the Add Credit Note button from the invoice, instead of creating it manually.

Generally credit notes reverse the main sales account defined in the journal, but it is also possible to globally assign an account to all credit notes. To do so, go to Accounting ‣ Configuration ‣ Settings and set the Credit notes account under the Default Accounts section.

Note

 On the default configuration, the credit notes account is set as 402.01.01 Returns, discounts or bonuses over sales and/or services at the general rate.

#### Vendor bills[](#vendor-bills)

Vendor bills have to have a fiscal folio for reports and payments to work correctly, if the vendor bill was created by the purchase app or added manually, just add the XML file of the invoice on the chatter** As a log note** and the fiscal folio will be updated accordingly, keep in mind that the bill** Must be in draft state** for the update to happen.

Tip

 When clicking Update SAT, the SAT status field on the invoice will confirm if the XML file is** Validated** by the SAT, this is also true for vendor bills.

See also

[ Vendor bills](../accounting/vendor_bills.html)

#### Journals[](#journals)

The module EDI for Mexico (Advanced Features)(`l10n_mx_edi_extended`) must be installed on the database to complete the Address Issued field on the sales journal. This ensures that all invoices from that sales journal, as well as[ global invoices](#l10n-mx-global-invoice), use the correct zipcode when generating the CFDI.

To invoice within a company under different time zones with the same user, a system parameter must be created to ensure the correct time zone is applied when invoicing, as the user’s time zone is used by default.

To do so, enable[ developer mode](../../general/developer_mode.html)and go to Settings ‣ Technical ‣ System Parameters. Click New to create a new parameter with the key` l10n_mx_edi_tz_XX` where` XX` is the ID of the journal, and set the desired time zone as the value, for example, “America/Tijuana”.

#### Payments[](#payments)

##### Payment policy[](#payment-policy)

One addition of the Mexican localization is the Payment Policy field.[According to the SAT documentation](https://www.sat.gob.mx/consultas/92764/comprobante-de-recepcion-de-pagos), there are two types of payments:

- 

PUE(Pago en una Sola Exhibición/Payment in a Single Exhibition)

- 

PPD(Pago en Parcialidades o Diferido/Payment in Installements or Deferred)

Warning

 Payment Complements are only generated if the policy of the invoice is set to PPD, please note that it is a requirement to set the Payment Method to something different than** 99 - Por definir**.

If the invoice has a due date outside the current month, it will default to PPD.

##### Payment flow[](#payment-flow)

In both cases, the payment process in Odoo[ is the same](../accounting/payments.html), the main difference being payments related to PPD invoices, by law, need to be sent to the government as a document type “P” (Pago).

If a payment is related to a PUE invoice, it can be registered through the payment popup, and be associated with the corresponding invoice. To do so, navigate to Accounting ‣ Customers ‣ Invoices, and select an invoice. Then, click the Pay button to open the payment popup, set the Payment Way and any other fields, and click Create Payment.

See also

- 

[ Payments](../accounting/payments.html)

- 

[Bank reconciliation](../accounting/bank/reconciliation.html)

While this process is the same for PPD invoices, the addition of creating an[ electronic document](../accounting/customer_invoices/electronic_invoicing.html)means some additional requirements are needed to correctly send the document to the SAT.

From a legal perspective, PPD invoices** must** include the specific Payment Way that the payment was received. Because of this, the Payment Way field** cannot** be set as To Define, thus the field will become invisible when selecting it.

Note

- 

 If a bank account number is required, add it in the Accounting tab of a customer’s contact record.

- 

The exact configurations are in the[ Anexo 20 of the SAT](http://omawww.sat.gob.mx/tramitesyservicios/Paginas/anexo_20.htm). Usually, the Bank Account needs to be 10 or 18 digits for transfers, 16 for credit or debit cards.

If a fully-reconciled payment is related to an invoice with a Fiscal Folio, the Update Payments appears. Click the Update Payments button to send the** payment complement** XML file to the government automatically and display it in the CFDI tab in both the invoice and the payment.

Tip

 While it is a bad fiscal practice, the PUE payments can also be sent to the government, however it is required to click Force CFDI in the CFDI tab for this.

Similar to an invoice or credit note, the PDF and XML can be sent to the final customer. To do so, click the**(gear)icon to open the actions drop-down menu and select Send receipt by email from the payment view.

Regardless of whether the payment was created with or without reconciliation, it is possible to download the payment PDF from the CFDI tab on the invoice by clicking the print button.

#### Invoice cancellations[](#invoice-cancellations)

It is possible to cancel the EDI documents sent to the SAT. According to the[ Reforma Fiscal 2022](https://www.sat.gob.mx/consultas/91447/nuevo-esquema-de-cancelacion), since January 1st, 2022, there are two requirements for this:

- 

All cancellation requests require a* cancellation reason*.

- 

After 24 hours from the invoice creation, the client must be asked to approve the cancellation. If there is no response within 72 hours, the cancellation is processed automatically.

Invoice cancellations are updated automatically on Odoo but can take some time, to check the status of the cancellation just press the Update SAT button.

Invoice cancellations can be made for one of the following reasons:

- 

01 - Invoice issued with errors (with related document)

- 

02 - Invoice issued with errors (no replacement)

- 

03 - The operation was not carried out

- 

 04 - Nominative operation related to the global invoice

 To initiate a cancellation, go to Accounting ‣ Customers ‣ Invoices, select the posted invoice to cancel, and click Request Cancel. Then, refer to the[ Cancellation reason 01](#l10n-mx-01-invoice-cancellation)or[ Cancellation reasons 02, 03, and 04](#l10n-mx-02-03-04-invoice-cancellation)sections, depending on the cancellation reason.

Tip

 Alternatively, request a cancellation from the CFDI tab by clicking Cancel on the line item.

Note

- 

 If a cancellation is requested on a locked period, the CFDI will be cancelled but not the accounting entry.

- 

If the client rejects the cancellation, the invoice cancellation line item is removed from the CFDI tab.

##### Cancellation reason 01[](#cancellation-reason-01)

- 

In the Request CFDI Cancellation pop-up window, select 01 - Invoice issued with errors (with related document)from the Reason field and click Create Replacement Invoice to create a new draft invoice. This new draft invoice replaces the previous invoice, along with the related CFDI.

- 

Confirm the draft and Send & Print the invoice.

- 

Return to the initial invoice (i.e., the invoice from which you first requested the cancellation). Notice the Substituted By field appears with a reference to the new replacement invoice.

- 

Click Request Cancel. In the Request CFDI Cancellation pop-up window, the 01 - Invoice issued with errors (with related document)option is automatically selected in the Reason field.

- 

Click Confirm.

The invoice cancellation is then generated with a reason line item in the CFDI tab.

Note

 When using the 01 - Invoice issued with errors (with related document)cancellation reason, the` 04|`prefix appears in the Fiscal Folio field. This is an internal prefix used by Odoo to complete the cancellation and** does not** mean that the cancellation reason was 04 - Nominative operation related to the global invoice.

##### Cancellation reasons 02, 03, and 04[](#cancellation-reasons-02-03-and-04)

In the Request CFDI Cancellation pop-up window, select the desired cancellation Reason and Confirm the cancellation.

Upon doing so, the invoice cancellation is generated with a reason line item in the CFDI tab.

Note

 If the SAT Status goes back to** Validated** it could be due to one of these three reasons:

- 

The invoice is labeled as* No Cancelable* in the[ SAT Website](https://www.sat.gob.mx/home). due to the fact that it has a valid related document: Either another invoice linked with the CFDI Origin field or a Payment Complement. If so, you need to cancel any other related document first.

- 

The cancellation request is still being processed by the SAT. If so, wait a few minutes and try again.

- 

The final customer needs to reject or accept the cancellation request in their[ Buzón Tributario](http://omawww.sat.gob.mx/BuzonTributario/Paginas/servicios_disponibles.html). This can take up to 72 hours and, in case that the cancellation requests gets rejected, you will need to repeat the process again.

See also

[ Tool to validate Mexican Electronic Documents (CFDI) status](https://verificacfdi.facturaelectronica.sat.gob.mx/)

For the cancellation reasons** 02**,**03** and** 04**, the Create Replacement Invoice button is replaced by a Confirm button that requests the cancellation immediately.

Both the current State and Cancellation Reason can be found in the CFDI tab.

##### Payment cancellations[](#payment-cancellations)

To cancel[ payment complements](#l10n-mx-payment-flow), go to the CFDI tab of the related invoice and click Cancel on the line of the payment complement.

Like with invoices, go to the payment and click Update SAT in order to change the SAT Status and Status to Cancelled.

Note

 Just like invoices, when creating a new payment complement, it is possible to add the relation of the original document, by adding a` 04|`plus the fiscal folio in the CFDI Origin field.

This action cancels the invoice and marks the Reason as 01 - Invoice issued with errors (with related document).

#### Invoicing special use cases[](#invoicing-special-use-cases)

##### CFDI relations[](#cfdi-relations)

Sometimes it is needed to relate the current document to previously signed CFDIs, to do so just fill the CFDI Origin field on the invoice indicating a relation, there are 7 possible values:

- 

01: Nota de crédito

- 

 02: Nota de débito de los documentos relacionados

- 

 03: Devolución de mercancía sobre facturas o traslados previos

- 

 04: Sustitución de los CFDI previos

- 

 05: Traslados de mercancias facturados previamente

- 

 06: Factura generada por los traslados previos

- 

 07: CFDI por aplicación de anticipo

 Tip

 The format is: Origin Type|UUID1, UUID2, …., UUIDn where more than one Origin Type can be added.

Example

 Here is an example with two relations:

```
04|042FE739-7B45-4D64-B26D-360000876D83,
07|A164BAF8-8016-428C-A422-D9BD2F68F6A0,CEAD9433-3B77-4270-85BF-AC2519587514

```

- 

The first section has relation type** 04** with** 1 UUID**

- 

 The second section has relation type** 07** with** 2 UUIDs**

 Additionally any combination is also visible on the signed PDF.

##### Multicurrency[](#multicurrency)

The Main Currency in Mexico is MXN. While this is mandatory for all Mexican companies, it is possible to send and receive invoices (and payments) in different currencies. To enable the use of[ multicurrency](../accounting/get_started/multi_currency.html), navigate to the Accounting ‣ Configuration ‣ Currencies, and set[MX] Bank of Mexico as the Service in the Automatic Currency Rates section. Then, set the Interval field to the frequency you wish to update the exchange rates.

This way, the XML file of the document will have the correct exchange rate, and the total amount, in both the foreign currency and in MXN.

It is highly recommended to use separate[ bank accounts for each currency](../accounting/bank/foreign_currency.html).

Note

 The only currencies that automatically update their exchange rate daily are: USD, EUR, GBP, JPY and CNY.

##### Discounts[](#discounts)

By law, electronic documents sent to the government cannot have negative lines, as this can trigger errors. Therefore, when using[ Gift Cards](../../sales/sales/products_prices/ewallets_giftcards.html)or[ Loyalty Programs](../../sales/sales/products_prices/loyalty_discount.html), the subsequent negative lines will be translated in the XML as if they were regular[ Discounts](../../sales/sales/products_prices/prices/pricing.html).

In order to set this up, navigate to Sales ‣ Products ‣ Products and create a product` Discounts`, make sure that it has a valid Tax(usually IVA at` 16%`).

After this, create and sign the invoice via CFDI, and add the` Discounts` product at the bottom. In the XML, Odoo will distribute the discount between the lines evenly, while any math differences will be added in a rounding product.

Tip

 A` Discount` and` UNSPSC Product Category` for each product variant related to Gift Cards or Loyalty Programs have to be created.

##### Down payments[](#down-payments)

A common practice in Mexico is the usage of[ down payments](../../sales/sales/invoicing/down_payment.html). It’s usage primarily consists of cases where you receive a payment for a good or service where either the product or the price (or both) has not been fully determined.

The SAT allows two different ways to handle this process: both of them involve linking all invoices to each other with the CFDI Origin field.

Note

 For this process, the[ Sales](../../sales.html)app must be installed.

See also

[ The official documentation for registration of down payments in Mexico](http://http://omawww.sat.gob.mx/tramitesyservicios/Paginas/documentos/GuiaAnexo311221.pdf).

###### Configuration[](#configuration)

First, navigate to Sales ‣ Products ‣ Products to create a product` Anticipo` and configure it. The Product Type must be Service, and use the UNSPSC Category 84111506 Servicios de facturación.

Then, go to Sales ‣ Settings ‣ Invoicing ‣ Down Payments, and add the* Anticipo* product as the default.

###### Method A[](#method-a)

This method consists of creating a down payment invoice, creating a invoice for the total amount, and finally, creating a credit note for the total of the down payment.

First, create a sales order with the total amount, and create a down payment from it (either using a percentage or fixed amount). Then, sign the document via CFDI, and register the payment.

When the time comes for the customer to get the final invoice, create it again from the same sales order. In the Create Invoice popup, select Regular Invoice. Make sure to delete the line that contains the product* Anticipo*.

Tip

 When using down payments with the Mexican localization, make sure that the Invoicing Policy of the products are Ordered quantities. Otherwise a customer credit note will be created.

Then, copy the Fiscal Folio from the down payment invoice, and paste it into the CDFI Origin of the final invoice, adding the prefix` 07|`before the value and sign the document via CFDI.

Finally, create a credit note for the first invoice. Copy the Fiscal Folio from the final invoice, and paste it in the CFDI Origin of the credit note, adding the prefix` 07|`. Then, sign the document via CFDI.

With this, all electronic documents are linked to each other. The final step is to fully pay the new invoice. At the bottom of the new invoice, you can find the credit note in the Outstanding credits- add it as payment. Finally, register the remaining amount with the Pay popup.

In the sales order, all three documents should appear as “In Payment”.

###### Method B[](#method-b)

Another, simpler way to fulfill SAT requirements involves creating only the down payment invoice, and a second invoice for the remnant. This method involves the fact that negative lines are treated as discounts.

For this, follow the same process as[ Method A](#l10n-mx-down-payment-method-a), up until the creation of the final invoice. Do not delete the line that contains the* Anticipo* and instead rename the other products Description to include the text` CFDI por remanente de un anticipo`. Don’t forget to add the Fiscal Folio of the down payment invoice in the CDFI Origin of the final invoice, adding the prefix` 07|`.

Finally, sign the final invoice via CFDI.

##### Addendas and complements[](#addendas-and-complements)

Addendas and complements can be included in the XML. To add one, go to Accounting ‣ Configuration ‣ Addendas & Complementos (MX)and New to enter the code to be injected. Additional fields beyond standard Odoo may be required.

Warning

 This section might require technical knowledge and may risk adding technical debt; it is recommended to ask your account manager for the best technical advice.

Once the desired nodes are created, they can be selected on each contact to make them appear on every invoice addressed to that contact. By default, all the selected nodes will be added automatically on every invoice.

It is also possible to just select the nodes as needed on every invoice by selecting the Other info tab and then selecting the desired nodes from Addendas & Complementos

 Tip

 It is possible to add more than one per contact or per invoice.

##### XML reader[](#xml-reader)

In certain occasions, such as when you are creating invoices in another software or in the SAT directly, you would want to upload the invoices in Odoo. The XML Reader allows you to retrieve the data from an XML file. To do this, navigate to Accounting ‣ Customers ‣ Invoices and, in the list view, click the Upload button to select any number of XML files, and draft invoices will be automatically created. This can work also by dragging the files from your computer and dropping them in the view.

The draft invoices will retrieve the Customer information(if it doesn’t exist, new ones will be created), the Product Lines(only if products with the same name already exist) and will calculate all taxes and additional fields exclusive to the Mexican Localization. The import information will appear in the chatter.

Warning

 Depending on where the invoice was created, XML files could have different values from the total calculated in Odoo.**Always** double-check any document uploaded this way.

Customer Invoices created this way will be able to create** payment complements** and to be canceled at any time. If you use the Print button, the PDF document will have all the corresponding information.

This can be done for Vendor Bills too.

Tip

 To retrieve the Fiscal Folio, drag and drop XML files as a log note in the chatter for previously created draft invoices.

##### CFDI to public[](#cfdi-to-public)

The Mexican government requires that any goods or services that are sold must be backed up by an invoice. If the customer does not require an invoice or has no RFC, a* CFDI to Public* has to be created also known as a “nominative” invoice.

A contact must be created and it must have a particular name.

If the CFDI to Public checkbox in either a sales order or an invoice is checked, the final XML will override the data in the invoice contact and will add the following characteristics:

- 

RFC:**XAXX010101000** if it is a national customer or** XEXX010101000** if it is a foreign customer

- 

 ZIP code: The same code of the company

- 

 Usage: S01 - Without Fiscal Effects

 If the final customer doesn’t share any details, create a generic Customer. The name cannot be` PUBLICO EN GENERAL` or an error will be triggered (it can be, for example,`CLIENTE FINAL`).

Warning

 By default sending the invoice is not allowed if the partner does not have either the* Country* or* Zip code* set, however this is not required if the CFDI to public checkbox is active.

See also

[ Regla 2.7.1.21 Expedición de comprobantes en operaciones con el público en general](https://www.sat.gob.mx/articulo/90959/regla-2.7.1.21).

##### Global invoice[](#global-invoice)

If by the end of a certain period of time (that can vary from daily to bimonthly, depending of your company’s legal needs and preferences) and the customer still has sales that weren’t marked as regular invoices or individual* CFDI to Public* invoices, the SAT allows for the creation of a single invoice that can contain all operations, known as a* global invoice*.

Note

 For this process, the[ Sales](../../sales/sales.html)app must be installed.

See also

[ Guía de llenado del CFDI global](http://omawww.sat.gob.mx/tramitesyservicios/Paginas/documentos/GuiallenadoCFDIglobal311221.pdf)

###### Setup[](#setup)

The Global Invoice Serie is specific to each branch or company and is used to define the sequence of global invoices. To configure it, go to Accounting ‣ Configuration ‣ Settings, and navigate to the MX Electronic invoicing section. The Global Invoice Serie field can be found within the Service Tax Administration (SAT)section.

Tip

 The default sequence for every company/branch is` GINV/`

###### Sales flow[](#sales-flow)

First, create a dedicated journal in Accounting ‣ Configuration ‣ Journals to maintain a separate sequence that is used for global invoices, which function as orders when they are created.

Then, make sure that all the sales orders that need to be signed have the following configurations:

- 

CFDI to Public checkbox enabled

- 

 Invoice Status marked as To Invoice

 After this, go to Sales ‣ To Invoice ‣ Orders to Invoice, select all relevant sales orders and press Create Invoices. Make sure to disable the Consolidated Billing checkbox and click Create Draft Invoice.

Odoo will redirect to a list of invoices. Select all of them and in the** Actions drop-down menu select Post entries. Select all posted invoices again and go back to the** Actions drop-down menu to select Create Global Invoice.

In the wizard, select the Periodicity indicated by a professional accountant and press Create. All invoices should be signed under the same XML file, with the same Fiscal Folio.

Tip

- 

 Click Show in the CFDI tab to display a list with all related invoices.

- 

Click Cancel in the CFDI tab to cancel the global invoice in both the SAT and Odoo.

Note

 Global invoices created this way won’t have a** PDF** in them as their information is already within Odoo and is not to be seen by a customer.

### Electronic accounting (reporting)[](#electronic-accounting-reporting)

For Mexico,[Electronic Accounting](https://www.sat.gob.mx/aplicacion/42150/envia-tu-contabilidad-electronica)refers to the obligation to keep accounting records and entries through electronic means, and to enter accounting information on a monthly basis, through the SAT website.

It consists of three main XML files:

- 

The updated list of the chart of accounts that is currently in use

- 

 A monthly trial balance, plus a closing entry report, also known as:*Trial Balance Month 13*

- 

 An export of the journal entries in the general ledger (optional except in the case of a compulsory audit)

The resulting XML files follow the requirements of the[ Anexo Técnico de Contabilidad Electrónica 1.3](https://www.gob.mx/cms/uploads/attachment/file/151135/Anexo24_05012015.pdf).

In addition to this, it is possible to generate the[ DIOT](https://www.sat.gob.mx/declaracion/74295/presenta-tu-declaracion-informativa-de-operaciones-con-terceros-(diot)-): a report of vendors’ journal entries that involve IVA taxes that can be exported in a TXT file.

Note

 In order to use these reports, the following modules must be installed:

- 

Odoo Mexican Localization Reports` l10n_mx_reports`

- 

 Mexico - Month 13 Trial Balance` l10n_mx_reports_closing`

- 

 Odoo Mexican XML Polizas Export` l10n_mx_xml_polizas`

 The* chart of accounts* and the* Trial Balance Month 13* reports can be found in Accounting ‣ Reporting ‣ Trial Balance. The* DIOT* report can be found in Accounting ‣ Reporting ‣ Tax Report.

Important

 The specific characteristics and obligations of the reports that you send might change according to your fiscal regime. Always contact your accountant before sending any documents to the government.

#### Chart of accounts[](#chart-of-accounts)

The[ chart of accounts](../accounting/get_started/chart_of_accounts.html)in Mexico follows a specific pattern based on SAT’s’[Código agrupador de cuentas](http://omawww.sat.gob.mx/fichas_tematicas/buzon_tributario/Documents/codigo_agrupador.pdf).

It is possible to create any account, as long as it respects SAT’s encoding group: the pattern is` NNN.YY.ZZ` or` NNN.YY.ZZZ`.

Example

 Some examples are` 102.01.99` or` 401.01.001`.

When a new account is created in Accounting ‣ Configuration ‣ Chart of Accounts, with the SAT encoding group pattern, the correct grouping code appears in Tags, and the account appears in the* COA* report.

Once all accounts are created, make sure the correct Tags are added as these mark the nature of the account.

Note

 It is not advised use any pattern that ends a section with a 0 (such as` 100.01.01`,`301.00.003` or` 604.77.00`). This triggers errors in the report. By default Odoo will mark the accounts as yellow if the numbering will cause issue later on, this is to prevent reports from providing inaccurate data.

Once everything is set up, go to Accounting ‣ Reporting ‣ Trial Balance, and click the COA SAT (XML)button to generate an XML file containing all of the accounts. This XML file is ready to upload to the SAT website.

#### Trial balance[](#trial-balance)

The trial balance reports the initial balance, credit, and total balance of your accounts, provided that you added their correct[ encoding group](#l10n-mx-chart-of-accounts).

To generate an XML file of the trial balance, go to Accounting ‣ Reporting ‣ Trial Balance, select the date, and click the**(action menu), then select SAT (XML).

Note

 Odoo does not generate the* Balanza de Comprobación Complementaria*.

##### Month 13[](#month-13)

An additional report is the* Month 13*: a closing balance sheet that shows any adjustments or movements made in the accounting to close the year.

To generate this XML document, navigate to Accounting ‣ Accounting ‣ Journal Entries, and create a new document. Here, add all amounts to modify, and balance the debit and/or credit of each one.

After this is done, go to the Other Info tab and check the Month 13 Closing field. If needed, go to Accounting ‣ Reporting ‣ Trial Balance and select the date Month 13, where it is possible to see the the total amount of the year, plus all the additions of the journal entry. To generate the XML file, click the**(action menu), then select SAT (XML).

#### General ledger[](#general-ledger)

By law, all transactions in Mexico must be recorded digitally. Since Odoo automatically creates all the underlying journal entries of all invoices and payments, simply exporting the general ledger complies with SAT’s audits and/or tax refunds.

Tip

 The report can be filtered by period or by journal, depending on the need.

To create the XML, go to Accounting ‣ Reporting ‣ General Ledger, click**(action menu), then click XML (Polizas). Then, select among four Export types:

- 

Tax audit

- 

 Audit certification

- 

 Return of goods

- 

 Compensation

 For Tax audit or Audit certification, add the Order Number provided by the SAT. For Return of goods or Compensation, add the Process Number, also provided by the SAT.

Note

 To see this report without sending it, use` ABC6987654/99` for the Order Number or` AB123451234512` for the Process Number.

#### DIOT report[](#diot-report)

The DIOT (Declaración Informativa de Operaciones con Terceros /*Informative Declaration of Operations with Third Parties*) is an additional obligation with the SAT, where the current status of creditable and non-creditable payments, withholdings, import taxes, and refunds of VAT from your vendor bills are provided to the SAT.

Note

 Since July 2025 the new 2025 version of the report is available.

Unlike other reports, the DIOT is uploaded to a website provided by the SAT that contains the A-29 form. In Odoo, you can download the records of your transactions as a TXT file that can be uploaded to the form, avoiding direct capture of this data.

The transactions file contains the total amount of the payments registered in vendor bills, broken down into the corresponding types of IVA. The VAT,Country and Type of operation fields are mandatory for all vendors.

To download the DIOT report as a TXT file, go to Accounting ‣ Reports ‣ Tax Return. Select the desired month, click**(action menu), and select DIOT (TXT).

In case new taxes are created on the database, there are two types of tags, the tags containing** tax** must go into the tax distribution and the ones with the base name go on the base of the tax. All lines of a VAT tax** must** containing at least one tax grid.

Important

 It is required to fill in the Type of Operation field in the Accounting tab of each vendor to prevent validation errors. Make sure that foreign customers have their Country set.

Selecting 87 - Global Operations will cause the final TXT file to merge all vendors that are part of the global operations under one generic VAT:*XAXX010101000*.

### External trade[](#external-trade)

The external trade is a complement to a regular invoice that adds certain values in both the XML and PDF, to invoices with a foreign customer according to[ SAT regulations](http://omawww.sat.gob.mx/tramitesyservicios/Paginas/complemento_comercio_exterior.htm), such as:

- 

The specific address of the receiver and the sender

- 

 The addition of a Tariff Fraction that identifies the type of product

- 

 The correct[ Incoterms](../accounting/customer_invoices/incoterms.html)(International Commercial Terms)

- 

And more, such as the* certificate of origin* and* special units of measure*

 This allows the correct identification of exporters and importers, in addition to expanding the description of the merchandise sold.

Since January 1, 2018, external trade is a requirement for taxpayers who carry export operations of type A1. While the current CFDI is 4.0, the external trade is currently on version 2.0.

Note

 In order to use this feature, the EDI for Mexico (Advanced Features)`l10n_mx_edi_extended` module must be installed.

Important

 Before installing, make sure your business needs to use this feature. Consult your accountant first, if needed, before installing any modules.

The CFDI to public checkbox must be ticked when creating foreign invoices.

#### Configuration[](#id2)

##### Contacts[](#id3)

To configure your company contact for external trade, navigate to Accounting ‣ Customers ‣ Customers, remove the default Customer Invoices filter, and select your Company name. While the CFDI 4.0 requirements require adding a valid ZIP code in the company contact record, the external trade complement adds the requirement that the City and the State must also be valid. All three fields must coincide with the[ Official SAT Catalog for Carta Porte](http://omawww.sat.gob.mx/tramitesyservicios/Paginas/catalogos_emision_cfdi_complemento_ce.htm), or it will produce an error.

Warning

 Add the City and State in the company’s* contact record*, not in the company record itself.

On the contact record, the optional fields Locality and Colony Code can also be filled. These two fields also have to coincide with the data in the SAT.

To configure the contact data for a foreign receiving client, navigate to Accounting ‣ Customers ‣ Customers, and select the foreign client’s contact. The contact must have the following fields completed to avoid errors:

- 

The entire company Address, including a valid ZIP code and the foreign Country.

- 

The foreign RFC(tax identification number), in the correct format (for example: Colombia` 123456789-1`)

- 

In the Sales & Purchase tab, to activate the Needs external trade?checkbox.

Note

 In the resulting XML and PDF files, the VAT is automatically replaced by the generic VAT for abroad transactions:`XEXX010101000`.

##### Products[](#id4)

All products involved with external trade have four additional fields that are required, two of which are exclusive to external trade.

- 

The Reference of the product must be set in the General Information tab.

- 

The Weight of the product in the Inventory tab must be more than` 0`.

- 

The[ correct](https://www.ventanillaunica.gob.mx/vucem/Clasificador.html)Tariff Fraction of the product must be set in the Accounting tab for external trade.

- 

The UMT Aduana in the Accounting tab must be set and correspond to the Tariff Fraction for external trade.

Tip

- 

 If the UoM code of the Tariff Fraction is` 01`, the correct UMT Aduana is` kg`.

- 

If the UoM code of the Tariff Fraction is` 06`, the correct UMT Aduana is` Units`.

#### Invoicing flow[](#invoicing-flow)

Before creating an invoice, it is important to take into account that external trade invoices require converting product prices into a foreign currency such as USD. Therefore,[multicurrency](../accounting/get_started/multi_currency.html)**must** be enabled with the foreign currency activated in the Currencies section. The correct Service to run is[MX] Bank of Mexico. To convert product prices, create a[ pricelist](../../sales/sales/products_prices/prices/pricing.html)in the foreign currency.

Then, with the correct exchange rate set up in Accounting ‣ Settings ‣ Currency, set the Incoterm and the optional Certificate Source fields in the invoice’s Other Info tab.

Tip

 While not mandatory, the information will be more complete if CFDI to public is also active.

Finally, confirm the invoice with the same process as a regular invoice, and click the Send button to sign it via CFDI.

## Point of sale[](#point-of-sale)

The[ Point of sale](../../sales/point_of_sale.html)adaptation of the Mexican Localization enables the creation of invoices that comply with the SAT requirements directly from the** POS register**, with the added benefit of creating receipt tickets that allow* self-invoicing* in a special portal and creating global invoices.

### Point of sale flow[](#point-of-sale-flow)

On top of the standard[ Point of Sale configuration](../../sales/point_of_sale/configuration.html), the Mexican localization requires each payment method to be configured with a correct Payment Way as well as a Re-invoicing account to handle the accounting for invoices with the invoicing portal.

Tip

 By default, Odoo creates pre-configured payment methods for cash, credit card, and debit card and assigns the 402.04.01 Re-invoicing account as default for re-invoicing.

While selling on the** Point of Sale**, click the Customer button to either create or select a customer. Here it is possible to review customer invoicing information (such as the RFC or Fiscal Regime) and even modify it directly inside the session.

After selecting a customer, tick the** Invoice checkbox. This opens a menu to select the Usage and to define if it is an invoice to the public. Click confirm, select the payment method, and then click validate to complete the order. The PDF is then downloaded and it is possible to send the invoice via mail to the final customer alongside the receipt.

Tip

 To create invoices from orders, go to the Orders menu, select the order, click Load Order, and tick the** Invoice checkbox. This opens the same menu for the Usage and CFDI to Public.

To sign a credit note automatically, tick the** Invoice checkbox when processing a[ refund](../../sales/point_of_sale/use.html#pos-use-refund).

Note

 Credit notes for returned products will contain the relation type 03 - Devolución de mercancía sobre facturas o traslados previos.

Important

- 

 In the Mexican localization, positive and negative lines in a** POS** session cannot be mixed.

- 

If a SAT validation error occurs customer will get a[ Pro-Forma invoice](../../sales/sales/invoicing/proforma.html)instead.

### Self-invoicing portal[](#self-invoicing-portal)

If the final customer is not sure if they want to have their invoice generated at the exact moment of the sale, it is possible to give them the option of creating a receipt with either a QR code or a URL. To do so, follow these steps:

- 

Go to Point of Sale ‣ Configuration.

- 

Select the Point of Sale.

- 

Scroll to the Bills & Receipts section.

- 

Enable Self-service invoicing.

- 

Set the Print field to QR code,URL, or QR code + URL.

Customers who scan this QR code or follow the URL will access to a menu where they can add their fiscal information, including the* Usage* and* Fiscal Regime* once they enter the five digit code that is also provided on the receipt.

On the journal entries of the session, the previously selected** Re-invoicing account** will be used to handle reversals of the sales entries when invoices are requested as well as be used as a sales account for the new invoices.

See also

[ Invoices](../../sales/point_of_sale/use/pos_invoices.html)

### Global invoice[](#l10n-mx-pos-global-invoice)

As with regular sales orders, global invoices can also be created from the POS register.

For this, make sure not to select a customer or the invoice option in the payment menu and go to Point of Sale ‣ Orders ‣ Orders. There, select all the orders to invoice, click** Actions and select Create Global Invoice.

Like with sales orders, choose the correct Periodicity and press Create.

This attaches an XML file to each of the selected orders. The XML files can be downloaded by going to the CFDI tab. If needed, it is possible to cancel the invoice from the same tab.

If eventually any of the orders that are part of the global invoice need to be addressed to a customer, it is still possible to send an invoice by opening the POS register, clicking the**(drop-down menu), then click Orders. Change the All active orders filter to Paid, select the order, and click the** Invoice button.

Note

 Global invoices, just as regular invoices, can only be grouped by physical address. That is determined by the address set on the POS invoice journal, so when attempting to invoice two addresses a warning will come up to warn the user of the error.

## eCommerce[](#ecommerce)

The eCommerce adaptation of the Mexican Localization provides and extra step to create invoices that comply with the SAT requirements on[ eCommerce](../../websites/ecommerce.html)by retrieving the customer data after the** Checkout** and even allowing for the signature of** automatic invoices** after the payment is processed, as well as sending customers the files via email and granting them access to retrieve their PDF file from their own customer portal.

### eCommerce flow[](#ecommerce-flow)

During the regular checkout process, a new Invoicing Info step appears, where it is possible to request an invoice or not. If No is selected, a** CFDI to Public** is created,. If Yes is selected, the RFC,Fiscal Regime, and Usage are required in order to get all information in the sales order, where its status will change to To Invoice.

Additionally the customer can decide whether or not to request[ IEPS Breakdown](#l10n-mx-ieps-breakdown).

Important

 Make sure to add a UNSPSC code to the[ shipping product](../../websites/ecommerce/checkout.html#ecommerce-checkout-delivery).

If the Automatic Invoicing is enabled in Settings ‣ Website ‣ Invoicing, the electronic document will be signed automatically.

## Sales[](#sales)

The** Sales** app contains fields that make invoicing easier, while the fields themselves do not change the sales behavior, they are directly copied when creating an invoice.

The copied fields are:

- 

Payment Way

- 

 Payment Policy

- 

 CFDI to public

- 

 Usage

 Additionally, it is possible to get a preview of the invoice for validation purposes with the customer by installing the[ pro-forma module](../../sales/sales/invoicing/proforma.html). This module adds the mentioned fields to the sale order as well as:

- 

Product code

- 

 Unit code

- 

 Fiscal regime

##  Subscriptions[](#subscriptions)

While handling subscriptions, all the sales fields are used to create the recurrent invoices. These are automatically signed and sent via email with the PDF and XML attached with no additional manual actions required.

Important

 All invoices generated by the subscription app will always be automatically signed with no exceptions.

## Inventory[](#inventory)

### Customs numbers[](#customs-numbers)

A* customs declaration*(Pedimento Aduanero) is a fiscal document that certifies that all contributions to the fiscal entity (the SAT) have been paid for, including the import/export of goods.

According to the[ Annex 20](http://omawww.sat.gob.mx/tramitesyservicios/Paginas/anexo_20.htm)of CFDI 4.0, in documents where the invoiced goods come from a first-hand import operation, the Customs Number field needs to be added to all lines of products involved with the operation, as does the date of the document.

Note

 To do so, the Odoo Mexico Localization for Stock/Landing` l10n_mx_edi_landing` module must be installed, in addition to the[ Inventory](../../inventory_and_mrp/inventory.html),[Purchase](../../inventory_and_mrp/purchase.html), and[ Sales](../../sales/sales.html)apps.

Important

 Do not confuse this feature with external trade. The customs numbers are directly related to importing goods, while the external trade complement is related to exporting. Consult your accountant first if this feature is needed before doing any modifications.

#### Configuration[](#id7)

In order to track the correct customs number for a specific invoice, Odoo uses[ landed costs](../../inventory_and_mrp/inventory/inventory_valuation/landed_costs.html). Go to Inventory ‣ Configuration ‣ Settings, and in the Valuation section, make sure that Landed Costs is activated.

Tip

 It is recommended to add a Default Journal to automatically fill the mandatory Journal field on landed costs even though landed costs that only add customs numbers without adding Additional Costs do not create journal entries.

Configure the** goods-type** products that hold the customs numbers. To do so, create the products and complete these three requirements:

- 

Tracking** must** be set to either By Lots or By Unique Serial Number but** not** By Quantity.

- 

Invoicing Policy** must** be set to Delivered quantities.

- 

[Valuation by lots/serial numbers](../../inventory_and_mrp/inventory/inventory_valuation/valuation_by_lots.html)**must** be enabled.

This will make the field Customs invoicing available on the Accounting tab. Enable the field to use customs numbers with this product.

It is important to make sure the product has a Product Category and has the following configuration:

- 

Costing Method: Either FIFO or AVCO

- 

 Inventory Valuation: Either Periodic or Perpetual

 Note

 The feature works regardless of whether the[ inventory valuation](../../inventory_and_mrp/inventory/inventory_valuation/cheat_sheet.html)is set to either Periodic (at closing)or Perpetual (at invoicing).

#### Purchase and sales flow[](#purchase-and-sales-flow)

After configuring the product, follow the standard[ purchase flow](../../inventory_and_mrp/purchase.html).

Create a purchase order from Purchase ‣ Orders ‣ Purchase Order. Then, confirm the order to display a Receipt smart button. Click on the Receipt smart button, add the lots or serial numbers and Validate.

Go to Inventory ‣ Operations ‣ Landed Costs, and create a new record. In the Transfer, add the receipt that was just validated, and add the Customs number.

Tip

 While it is possible to add costs related to the customs number at this stage of the process, it is highly recommended to create a landed cost from a vendor bill from your customs agent. Learn more about[ Landed Costs here](../../inventory_and_mrp/inventory/inventory_valuation/landed_costs.html).

Warning

 The Customs number field is not editable once it is set, and cannot be repeated, however it is possible to fix the number on the lot or serial number later by selecting a different landed cost.

The customs number assigned to a specific lot or serial number can be found on the its registry on Inventory ‣ Products ‣ Lots/Serial Numbers. The L10N Mx Edi Landed Cost field can be edited at any time to fix any mistakes that could have occurred when registering the landed cost. Editing the L10N Mx Edi Landed Cost field automatically updates the Customs number and the name of the lot or serial number.

Next, create a sales order and confirm it. Click on the Delivery smart button that appears, and carefully review the assigned lots/serial numbers to make sure they are the desired values, after that Validate the delivery order.

Finally,[create an invoice from the sales order](../accounting/customer_invoices/overview.html#accounting-inv-process-so), and confirm it. The invoice lines are created according to the distribution of the delivery order, in cases where more than one customs number were selected, Odoo will split the invoice lines by quantity and customs numbers.

### Delivery guide[](#delivery-guide)

A[ Carta Porte](https://www.sat.gob.mx/portal/public/tramites/complemento-carta-porte)is a bill of lading: a document that states the type, quantity, and destination of goods being carried.

On July 17th, 2024, version 3.1 of this CFDI was implemented for all transportation providers, intermediaries, and owners of goods. Odoo is able to generate a document type “T” (Traslado), which, unlike other documents, is created in a delivery order instead of an invoice or payment.

Odoo can create XML and PDF files with (or without) ground transport, and can process materials that are treated as* Dangerous Hazards*.

In order to print the PDF, the delivery order must be signed by the government and then it can be printed using the Print Carta Porte button on the delivery order.

Tip

 The PDF file contains a QR code to verify the CCP code for the authorities.

In order to transport goods between warehouses, the logistic route must contain a** Delivery** type of operation.

See also

[ Inter-warehouse replenishment](../../inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)

Note

 In order to use this feature, the Mexico - Electronic Delivery Guide` l10n_mx_edi_stock` module must be installed.

Additionally, it is necessary to have the[ Inventory](../../inventory_and_mrp/inventory.html)and[ Sales](../../sales/sales.html)apps installed.

Important

 Odoo does not support Carta Porte type document type “I” (Ingreso), air, train or marine transport.

Consult your accountant first if this feature is needed before doing any modifications.

#### Configuration[](#id8)

Odoo manages two different types of CFDI type “T”. Both can be created from either[ incoming shipments or delivery orders](../../inventory_and_mrp/inventory/shipping_receiving/daily_operations.html).

- 

No Federal Highways is used when the Distance to Destination is[ less than 30 km](http://omawww.sat.gob.mx/cartaporte/Paginas/documentos/PreguntasFrecuentes_Autotransporte.pdf).

- 

Federal Transport is used when the Distance to Destination exceeds 30 km.

For No Federal Highways, no other configuration is required beyond the standard requirements of regular invoicing (the RFC of the customer, the UNSPSC code, etc.).

For* Federal Transport*, several configurations have to be added to contacts, vehicle setups, and products. Those configurations are then included in the XML and PDF files.

##### Contacts and vehicles[](#contacts-and-vehicles)

Like the external trade feature, the Address in both the company and the final customer must be complete. The ZIP code,City, and State must coincide with the[ Official SAT Catalog for Carta Porte](http://omawww.sat.gob.mx/tramitesyservicios/Paginas/catalogos_emision_cfdi_complemento_ce.htm).

Tip

 The Locality field is optional for both addresses.

Important

 The origin address used for the delivery guide is set in Inventory ‣ Configuration ‣ Warehouses. While this is set as the company address by default, you can change it to your correct warehouse address.

This feature requires the use of[ Fleet](../../hr/fleet/new_vehicle.html)to manage vehicles. The vehicle setup is managed directly on the vehicle, and all the required fields are only visible after checking the L10N Mx Is Freight Vehicle field.

Checking the L10N Mx Is Freight Vehicle field displays the MX Parameters tab where the mandatory fields are required to create a correct delivery guide. Additionally the vehicle** must** contain a License Plate, a Model Year, and a Driver.

Tip

 The Vehicle Plate Number and Number Plate fields must contain between 5 and 7 characters.

The main driver of the vehicle is set directly on the Driver field, and it is possible to add more vehicle operators in the Intermediaries section. The only mandatory fields for driver contacts are the VAT and Operator License.

Tip

 If the vehicle is rented or more intermediaries are required, it is possible to add them in the Intermediaries field.

##### Products[](#id10)

Similar to regular invoicing, all products must have a UNSPSC category. In addition to this, there are two extra configurations for products involved in delivery guides:

- 

The Product Type must be set as Storable Product for stock movements to be created.

- 

In the Inventory tab, the Weight field must be more than` 0`.

Warning

 Creating a delivery guide of a product with the Weight set to` 0` will trigger an error. As the Weight is immediately stored in the delivery order, it is then necessary to return the products and recreate the delivery order (and delivery guide) with the correct values.

#### Sales and inventory flow[](#sales-and-inventory-flow)

To create a delivery guide, first create and confirm a sales order from Sales ‣ Sales Order. Click the Delivery smart button that is generated, and Validate the transfer.

After the status is set to Done, you can edit the transfer, and select the Transport Type in the Additional Info tab.

If using the No Federal Highways Transport Type, save the transfer, and then click Generate Delivery Guide. The resulting XML can be found in the chatter.

Note

 Other than the UNSPSC on all products, delivery guides that use No Federal Highways do not require any special configuration to be sent to the government, as they are a type “T” CFDI with no delivery guide complement.

If using the Federal Transport Transport Type, the Vehicle Setup is displayed to be selected. The Gross vehicle weight is taken from the Vehicle setup configuration where it is possible to add additional Extra weight to account for the drivers and luggage.

Note

 Odoo will calculate the Gross vehicle weight with the following formula:
\[Gross vehicle weight = Vehicle weight + (Weight + Extra Weight) / 1000\]

Every delivery requires a value in Distance to Destination (KM)greater than` 0`. Finally, enter the Delivery Date and click Generate Delivery Guide.

Note

 By default the Scheduled Date is filled and represents the time at which the shipment leaves the warehouse and the Delivery Date is the time that the shipment is expected to arrive at its destination. These values are declared in both the XML and PDF.

##### Dangerous hazards[](#dangerous-hazards)

Certain values in the UNSPSC Category are considered in the[ official SAT catalog](http://omawww.sat.gob.mx/tramitesyservicios/Paginas/complemento_carta_porte.htm)as* dangerous hazards*. These categories need additional considerations when creating a delivery guide with Federal Transport.

First, select the product from Inventory ‣ Products ‣ Products. Then, in the Accounting tab, fill the Hazardous Material Designation Code and Hazardous Packaging fields with the correct code from the SAT catalog.

Important

 There exists the possibility that a UNSPSC Category may or may not be a dangerous hazard (for example* 01010101*). If it is not dangerous, enter` 0` in the Hazardous Material Designation Code field.

In MX Parameters, complete the Environment Insurer and Environment Insurance Policy as well. After this, continue with the regular process to create a delivery guide.

##### Imports and Exports[](#imports-and-exports)

If your Carta Porte is for international operations (for exports), some additional fields need to be taken into account.

First, make sure that all relevant Products have the following configuration:

- 

UNSPSC Category cannot be 01010101 Does not exist in the catalog.

- 

Tariff Fraction and UMT Aduana must be set, similar to the[ external trade](#l10n-mx-external-trade)flow.

- 

Material Type must be set.

Then, when creating a Delivery Guide from a delivery or receipt, fill the following fields:

- 

Customs Regimes

- 

 Customs Document Type

- 

 Customs Document Identification

 Then, when creating a Delivery Guide for a receipt where the Customs Document Type is Customs number, two new fields appear:Customs Number and Importer.

Tip

 The field Customs Number should follow the pattern` xx xx xxxx xxxxxxx`. For example,`15 48 3009 0001235` with** Two** spaces between text.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/mexico.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](netherlands.html)|
- [previous](malaysia.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Mexico]()