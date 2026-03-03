> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/italy.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/italy.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/italy.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/italy.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/italy.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/italy.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/italy.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/italy.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/italy.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/italy.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/italy.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/italy.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/italy.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/italy.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/italy.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/italy.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/italy.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/italy.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/italy.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/italy.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/italy.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](jordan.html)|
- [previous](indonesia.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Italy]()

# Italy[](#italy)

## Modules[](#modules)

The following modules are installed automatically with the Italian localization:
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 Italy - Accounting
 | 

` l10n_it`
 | 

 Default[ fiscal localization package](../fiscal_localizations.html#fiscal-localizations-packages)
 | 

Italy - E-invoicing
 | 

` l10n_it_edi`
 | 

 E-invoice implementation
 | 

 Italy - Declaration of Intent
 | 

` l10n_it_edi_doi`
 | 

 Support for the Declaration of Intent (Dichiarazione di Intento)
 | 

Italy - Sale E-invoicing
 | 

` l10n_it_edi_sale`
 | 

 Sale modifications for E-invoicing
 | 

 Italy - Point of Sale
 | 

` l10n_it_pos`
 | 

 Integration of Odoo PoS with the Italian fiscal printer
 | 

 Italy - Accounting Reports
 | 

` l10n_it_reports`
 | 

 Italian reports
 | 

 Italy - Bank Receipts (Ri.Ba.)
 | 

`l10n_it_riba`
 | 

 Generation of Ri.Ba.files from batch payments in Odoo
 | 

 Italy - Stock DDT
 | 

` l10n_it_stock_ddt`
 | 

 Transport documents - Documento di Trasporto (DDT)

Note

 In some cases, such as when upgrading to a version with additional modules, it is possible that modules may not be installed automatically. Any missing modules can be manually[ installed](../../general/apps_modules.html#general-install).

See also

[ Documentation on e-invoicing’s legality and compliance in Italy](../accounting/customer_invoices/electronic_invoicing/italy.html)

### Company[](#company)

To use all the features of this fiscal localization, the following fields are required on the[ company record](../../general/companies.html#general-companies-company):

- 

Company Name

- 

 Address: the address of the company

- 

 VAT: VAT of the company

- 

 Codice Fiscale: the fiscal code of the company

- 

 Tax System: the tax system under which the company falls

###  Taxes configuration[](#taxes-configuration)

Many of the e-invoicing features are implemented using Odoo’s tax system. As such, taxes must be properly configured to generate invoices correctly and handle other billing use cases.

The** Italian** localization contains predefined** examples** of taxes for various purposes.

#### Tax exemption[](#tax-exemption)

The use of sale taxes that amount to** zero percent**(0%) is required by Italian authorities to keep track of the exact Tax Exemption Kind (Natura)and Law Reference that justify the exemption operated on an invoice line.

Example

 The export tax in the EU can be used as reference (`0%EU`, invoice label` 00eu`). It can be found under Accounting ‣ Configuration ‣ Taxes. Exports are exempt from VAT, and therefore, they require Exoneration kind and Law Reference filled in.

See also

 There are many Tax Exemption Kind (Natura)and Law Reference codes. Make sure you check the latest version available to get the latest information on:

- 

[Italian authorities documentation](https://www.agenziaentrate.gov.it/portale/web/guest/aree-tematiche/fatturazione-elettronica)

- 

[Official guide on Tax exemption](https://www.agenziaentrate.gov.it/portale/documents/20143/451259/Guida_compilazione-FE-Esterometro-V_1.9_2024-03-05.pdf/67fe4c2d-1174-e8de-f1ee-cea77b7f5203)

Note

 If you need to use a different kind of exoneration, go to Accounting ‣ Configuration ‣ Taxes, select a similar tax, then click on the cog icon and select Duplicate. In the Advanced Options tab, add the Exoneration and Law Reference. To confirm click on Save.

Tip

** Rename** your taxes in the Name field according to their Exoneration to differentiate them easily.

## Reverse charge[](#reverse-charge)

The** reverse charge** mechanism is a VAT rule that shifts the liability to pay VAT from the supplier to the customer. The customers pay the VAT* themselves* to the AdE instead. There are different types:

- Internal Reverse Charge(for domestic sales)
The VAT responsibility is shifted to the buyer for certain categories of products and services.

- External Reverse Charge(for intra-EU sales)
VAT is due in the country of the delivery or in the country where the service is performed. When the buyer is itself an Italian business, then the EU offers a mechanism that allows the seller to transfer his responsibility to the buyer.

### Invoices[](#invoices)

**Reverse-charged** customer invoices show no VAT amount, but the AdE requires the seller to specify the Tax Exemption reason and the Law Reference that enable the reverse-charge mechanism. Odoo provides a set of special 0% taxes that can be assigned to each reverse-charged invoice lines, representing the most commonly used configurations.

### Vendor bills[](#vendor-bills)

Italian companies subject to** reverse charge** must send bill details to the AdE.

Note

 Self-reported VAT XML files must be issued and sent to the AdE for** reverse charged** bills.

When creating a vendor bill,**reverse charge** taxes are available to be added in the Taxes field. You can check which taxes are available by going to Accounting ‣ Configuration ‣ Taxes, you can see that the 10% Goods and 22% Services taxes are activated, among others. Due to the automated configuration of the Italian fiscal position, these are automatically activated in the tax list.

### Tax grids[](#tax-grids)

The Italian localization has a specific[ tax grid](../accounting/reporting/tax_returns.html#accounting-tax-returns-tax-grids)section for** reverse charge** taxes. These tax grids are identifiable by the VJ tag, and can be found by going to Accounting ‣ Reporting ‣ Tax Return.

## E-invoicing[](#e-invoicing)

Note

 Make sure all the Italian-specific e-invoicing[ modules](#localizations-italy-modules)are[ installed](../../general/apps_modules.html#general-install).

The SdI is the[ electronic invoicing](../accounting/customer_invoices/electronic_invoicing.html)system used in Italy. It enables the sending and receiving of electronic invoices to and from customers. The documents must be in an XML EDI format called** FatturaPA** and formally validated by the system before being delivered.

To be able to receive invoices and notifications, the SdI service must be notified that the user’s files need to be sent to Odoo and processed on their behalf. To do so, you must set up Odoo’s Destination Code on the AdE portal.

- 

Go to the[ Italian authorities portal](https://ivaservizi.agenziaentrate.gov.it/portale)and authenticate.

- 

Go to the Fatture e Corrispettivi section.

- 

Set the user as Legal Party for the VAT number you wish to configure the electronic address.

- 

In Servizi Disponibili ‣ Fatturazione Elettronica ‣ Registrazione dell’indirizzo telematico dove ricevere tutte le fatture elettroniche, insert Odoo’s Destination Code` K95IV18`, and confirm.

### Demo and production modes[](#demo-and-production-modes)

Note

- 

 Demo mode is enabled by default and remains active until the option By checking this box, I authorize Odoo to send and receive my invoices through the Sistema di Interscambio (SDI)is enabled in the Fattura Electronica (FatturaPA)section. Once this option is activated, production mode is enabled and cannot be disabled.

- 

Demo mode simulates an environment in which invoices are sent to the government. In this mode, invoices must be* manually* downloaded as XML files and uploaded to the AdE’s website.

Since files are transmitted through Odoo’s server before being sent to the SdI or received by your database, authorization is required for Odoo to process them. To activate production mode and enable transmission to the SdI, follow these steps:

- 

Make sure the Codice Fiscale field is completed in the[ Company information](#localizations-italy-company).

- 

Go to Accounting ‣ Configuration ‣ Settings and scroll to the Italian Electronic Invoicing section.

- 

In the Fattura Electronica (FatturaPA)section, enable the option By checking this box, I authorize Odoo to send and receive my invoices through the Sistema di Interscambio (SDI).

- 

Click Save.

### Process[](#process)

The submission of invoices to the SdI for Italy is an electronic process used for the mandatory transmission of tax documents in XML format between companies and the AdE to reduce errors and verify the correctness of operations.

Note

 You can check the current status of an invoice by the SdI State field. The XML file is attached to the invoice.

#### XML documents creation[](#xml-documents-creation)

Odoo generates the required XML files as attachments to invoices in the` FatturaPA` format required by the AdE. Once the invoices needed are selected, go to Action and click on Send and Print.

When the pop-up window opens there is a selection of actions that can be taken.Generate XML File generates the attachments.

The XML file as well as the PDF once can be found attached to the invoice.

#### Submission to SDI[](#submission-to-sdi)

The Send to Tax Agency option in the Send and Print dialog sends the attachment to the Proxy Server, which gathers all requests and then forwards them via a WebServices channel to the SdI. Check the sending status of the invoice through the Check Sending button at the top of the invoice’s view.

#### Processing by SDI[](#processing-by-sdi)

The SdI receives the document and verifies for any errors. At this stage, the invoice is in the SdI Processing state, as shown on the invoice. The invoice also gets assigned a FatturaPA Transaction number that is shown in the Electronic Invoicing tab. The checks may take variable time, ranging from a few seconds up to a day, depending on the queue of invoices sent throughout Italy.

#### Acceptance[](#acceptance)

If the document is valid, it is recorded and considered fiscally valid by the AdE, which will proceed with archiving in Substitute Storage (Conservazione Sostitutiva)if explicitly requested on the Agency’s portal.

Warning

 Odoo does not offer the[ Conservazione Sostitutiva](https://www.agid.gov.it/index.php/it/piattaforme/conservazione)requirements. Other providers and AdE supply free and certified storage to meet the specifications requested by law.

The SdI Destination Code attempts to forward the invoice to the customer at the provided address, whether it is a` PEC` email address or a SdI Destination Code for their ERP’s WebServices channels. A maximum of 6 attempts are made every 12 hours, so even if unsuccessful, this process can take up to three days. The invoice status is Accepted by SDI, Forwarding to Partner.

#### Possible rejection[](#possible-rejection)

The SdI may find inaccuracies in the compilation, possibly even formal ones. In this case, the invoice is in the SDI Rejected state. The SdI’s observations are inserted at the top of the Invoice tab. To resolve the issue, it is sufficient to delete the attachments of the invoice, return the invoice to Draft, and fix the errors. Once the invoice is ready, it can be resent.

Note

 To regenerate the XML, both the XML attachment and the PDF report must be deleted, so that they are then regenerated together. This ensures that both always contain the same data.

#### Forwarding completed[](#forwarding-completed)

The invoice has been delivered to the customer; however, you can still send a copy to the customer in PDF via email or post. Its status is Accepted by SDI, Delivered to Partner.

If the SdI cannot contact your customer, they may not be registered on the AdE portal. In this case, just make sure to send the invoice in PDF via email or by mail. The invoice is then in the Accepted by SDI, Partner Delivery Failed state.

### Tax integration[](#tax-integration)

When you receive a vendor bill, either from SdI, from paper or from an imported XML file, the Tax Agency might request that you send some tax information integration back to the SdI. It happens when a transaction that was tax exempt becomes taxable for any reason.

Example

 Here is a non-exhaustive list:

- [Reverse charge](#localizations-italy-reverse-charge)
As a buyer, you have to pay taxes on what you buy and integrate tax information.Reverse Charge taxes.

- [Split payment](#localizations-italy-split-payment)
As a PA business buyer, you have to pay taxes and integrate tax information. Be sure that you replace the 0% Sale Taxes on the vendor bill you received with the correct Split Payment taxes.

- Self Consumption
 When, as a business owner, you use an asset that you bought for business for personal reasons instead, you have to pay those taxes you originally deducted as a business cost for it.

Odoo may detect that your vendor bill can be interpreted as a document of a type that needs tax integration, as detailed in the[ Document types](#localizations-italy-document-types)section.

Important

 Be sure that you replace the 0% Sale Taxes on the vendor bill you received with the ones you’re supposed to pay to the AdE. A button then appears on the top of the single vendor bill form to send them.

When clicking on the Send Tax Integration button, an XML file of the appropriate Document Type is generated, attached to the bill, and sent as for invoices.

### Document types[](#document-types)

The SdI requires businesses to send customer invoices and other documents through the EDI.

The following Document Type codes all technically identify different business use cases.

#### TD01 - invoices[](#td01-invoices)

This represents the standard** domestic** scenario for all invoices exchanged through the SdI. Any invoice that doesn’t fall into one of the specific special cases is categorized as a regular invoice, identified by the Document Type` TD01`.

#### TD02 - down payments[](#td02-down-payments)

**Down payment** invoices are imported/exported with a different Document Type code` TDO2` than regular invoices. Upon import of the invoice, a regular vendor bill is created.

Odoo exports transactions as` TD02` if the following conditions are met:

- 

It is an invoice.

- 

All invoice lines are related to down payment sales order lines.

#### TD04 - credit notes[](#td04-credit-notes)

It is the standard scenario for all** credit notes** issued to** domestic** clients, when we need to formally acknowledge that the seller is reducing or cancelling a previously issued invoice, for example, in case of overbilling, incorrect items, or overpayment. Just like invoices, they must be sent to the SdI, their Document Type` TD04`

####  TD07, TD08, TD09 - simplified invoicing[](#td07-td08-td09-simplified-invoicing)

Simplified invoices (`TD07`), credit notes (`TD08`), and debit notes (`TD09`) can be used to certify domestic transactions under 400 EUR (VAT included). Its status is the same as that of a regular invoice, but with fewer information requirements.

For a simplified invoice to be established, it must include:

- 

Customer Invoice reference:**unique** numbering sequence with** no gaps**.

- 

Invoice Date: issue** date** of the invoice.

- 

[Company Info](../../general/companies.html#general-companies-company): the** seller**’s full credentials (VAT/TIN number, name, full address).

- 

VAT: the** buyer**’s VAT/TIN number (on the partner form).

- 

Total: the total** amount**(VAT included) of the invoice.

In the EDI, Odoo exports invoices as simplified if:

- 

It is a domestic transaction (i.e., the partner is from Italy).

- 

Your company’s** required fields**(VAT Number or Codice Fiscale,Fiscal Regime, and full** address**) are provided.

- 

The partner’s address is not fully specified (i.e., it misses the City or the ZipCode).

- 

The total amount of VAT included is** less** than** 400 EUR**.

Note

 The 400 EUR threshold was defined in[ the decree of the 10th of May 2019 in the Gazzetta Ufficiale](https://www.gazzettaufficiale.it/eli/id/2019/05/24/19A03271/sg). We advise you to check the current official value.

#### TD16 - internal reverse charge[](#td16-internal-reverse-charge)

Internal** reverse charge** transactions (see[ Tax exemption](#localizations-italy-tax-exemption)and[ Reverse charge](#localizations-italy-reverse-charge)) are exported as` TD16` if the following conditions are met:

- 

It is a vendor bill.

- 

It has at least** one tax** on the invoice lines that targets one of these[ tax grids](#localizations-italy-grids):`VJ6`,`VJ7`,`VJ8`,`VJ12`,`VJ13`,`VJ14`,`VJ15`,`VJ16`,`VJ17`

####  TD17 - buying services from abroad[](#td17-buying-services-from-abroad)

When buying** services** from** EU** and** non-EU** countries, the foreign* seller* invoices a service with a** VAT-excluded** price, as it is not taxable in Italy. The VAT is paid by the* buyer* in Italy.

- 

Within the EU: the* buyer* integrates the invoice received with the** VAT information** due in Italy (i.e.,**vendor bill tax integration**).

- 

Non-EU: the* buyer* sends themselves an invoice (i.e.,**self-billing**).

Odoo exports a transaction as` TD17` if the following conditions are met:

- 

It is a vendor bill.

- 

It has at least** one tax** on the invoice lines that targets the tax grid[ VJ3](#localizations-italy-grids).

- 

All invoice lines either have Services as** products**, or a tax with the Services as** tax scope**.

#### TD18 - buying goods from EU[](#td18-buying-goods-from-eu)

Invoices issued within the EU follow a** standard format**, therefore only an integration of the existing invoice is required.

Odoo exports a transaction as` TD18` if the following conditions are met:

- 

It is a vendor bill.

- 

The** partner** is from an** EU** country.

- 

It has at least one tax on the invoice lines that targets the tax grid[ VJ9](#localizations-italy-grids).

- 

All invoice lines either have Consumable as** products**, or a tax with Goods as** tax scope**.

#### TD19 - buying goods from VAT deposit[](#td19-buying-goods-from-vat-deposit)

Buying** goods** from a** foreign** vendor, but the** goods** are already in** Italy** in a** VAT deposit**.

- 

From the EU: the* buyer* integrates the invoice received with the** VAT information** due in Italy (i.e.,**vendor bill tax integration**).

- 

Non-EU: the* buyer* sends an invoice to* themselves*(i.e.,**self-billing**).

Odoo exports a transaction as a` TD19` if the following conditions are met:

- 

It is a vendor bill.

- 

It has at least one tax on the invoice lines that targets the tax grid[ VJ3](#localizations-italy-grids).

- 

All invoice lines either have Consumables as products, or a tax with Goods as** tax scope**.

#### TD24 - deferred invoices[](#td24-deferred-invoices)

The** deferred invoice** is an invoice that is** issued at a later time** than the sale of goods or the provision of services. A** deferred invoice** has to be issued at the latest within the** 15th day** of the month following the delivery covered by the document.

It usually is a** summary invoice** containing a list of multiple sales of goods or services carried out in the month. The business is allowed to** group** the sales into** one invoice**, generally issued at the** end of the month** for accounting purposes. Deferred invoices are default for** wholesalers** having recurrent clients.

If the goods are transported by a** carrier**, every delivery has an associated** Documento di Transporto (DDT)**, or** Transport Document**. The deferred invoice** must** indicate the details of all the** DDTs** information for better tracing.

Note

 E-invoicing of deferred invoices requires the` l10n_it_stock_ddt`[ module](#localizations-italy-modules). In this case, a dedicated Document Type` TD24` is used in the e-invoice.

Odoo exports transactions as` TD24` if the following conditions are met:

- 

It is an invoice.

- 

It is associated with deliveries whose** DDTs** have a** different** date than the issue date of the invoice.

#### TD28 - San Marino[](#td28-san-marino)

##### Invoices[](#localizations-italy-san-marino-invoices)

San Marino and Italy have special agreements on e-invoicing operations. As such,**invoices** follow the regular** reverse charge** rules. You can use the proper Document Type depending on the invoice type:`TD01`,`TD04`,`TD05`,`TD24`,`TD25`. Additional requirements are not enforced by Odoo. However, the user is requested by the** State** to:

- 

Select a tax with the Tax Exemption Kind set to` N3.3`.

- 

Use the generic SdI Destination Code` 2R4GTO8`.

The invoice is then routed by a dedicated office in San Marino to the correct business.

##### Vendor bills[](#localizations-italy-san-marino-vendor-bills)

When a** paper bill** is received from San Marino, any Italian company** must** submit that invoice to the AdE by indicating the e-invoice’s Document Type field with the special value` TD28`.

Odoo exports a transaction as` TD28` if the following conditions are met:

- 

It is a vendor bill.

- 

It has at least one tax on the invoice lines that targets the tax grids[ VJ](#localizations-italy-grids).

- 

The** country** of the partner is** San Marino**.

## Public administration businesses (B2G)[](#public-administration-businesses-b2g)

PA businesses are subjected to more control than private businesses as they handle public money coming from taxpayers. The EDI process adds some steps to the[ regular one](#localizations-italy-e-invoicing-process), as PA businesses can** accept** or** refuse** invoices.

Note

 PA businesses have a 6-digit long Destination Code, also called CUU, that is** mandatory**,**PEC** address cannot be used in this case.

See also

[ Complete list of businesses that belong to the Public Administration along with their Destination Code](https://www.agenziaentrate.gov.it/portale/web/guest/aree-tematiche/fatturazione-elettronica)

### CIG, CUP, DatiOrdineAcquisto[](#cig-cup-datiordineacquisto)

To ensure the effective traceability of payments by public administrations, electronic invoices issued to public administrations must contain:

- 

The CIG, except in cases of exclusion from traceability obligations provided by law n. 136 of August 13, 2010.

- 

The CUP, in case of invoices related to public works.

If the XML file requires it, the AdE can* only* proceed payments of electronic invoices when the XML file contains a CIG and CUP.

Note

 The CUP and the CIG must be included in one of the` DatiOrdineAcquisto`,`DatiContratto`,`DatiConvenzione`,`DateRicezione`, or` DatiFattureCollegate` XML tags.

These correspond to the elements named CodiceCUP and CodiceCIG of the electronic invoice XML file, whose table can be found on the government[ website](http://www.fatturapa.gov.it/).

### Split payment[](#split-payment)

The Split Payment mechanism behaves much like[ Reverse charge](#localizations-italy-reverse-charge).

Example

 When an Italian company bills a PA business - for example, cleaning services for a public building - the PA business self-reports the VAT to the Tax Agency themselves, and the vendor just has to select the appropriate tax with the right Tax Exemption for their invoice lines.

The specific Scissione dei Pagamenti fiscal position is available to deal with partners belonging to the PA.

### Process[](#localizations-italy-b2g-process)

#### Qualified electronic signature[](#qualified-electronic-signature)

Invoices and bills intended for the PA must include a** qualified electronic signature** when submitted through the SdI. This signature is automatically applied in the XAdES format when the invoice’s partner has a 6-digit long Destination Code(which indicates a PA business).

Note

 When such an invoice is transmitted to the Tax Agency, the generated`.xml` file is signed on the Odoo servers, returned to the database, and attached to the invoice automatically.

#### Acceptance or refusal[](#acceptance-or-refusal)

After receiving the invoice through the SdI, the PA business has 15 days to accept the invoice. If it does, then the process ends here. If the PA business refuses the invoice, it is still considered valid once it is accepted by the SdI. You then have to issue a credit note to compensate and send it to the SdI.

#### Expired terms[](#expired-terms)

If the PA business doesn’t reply within 15 days, you need to contact the PA business directly, sending them both the invoice and the received deadline notification by email. You can make an arrangement with them and manually set the correct SdI State on your invoice.

## Point of sale fiscal printers[](#point-of-sale-fiscal-printers)

Warning

 Fiscal printers are distinct from[ ePOS printers](../../sales/point_of_sale/configuration/epos_printers.html). The IP address for a fiscal printer should not be entered in the ePOS IP address settings.

Fiscal regulations mandate using certified RT devices, such as RT printers or RT servers, to ensure compliant sales receipts and secure communication with the Tax Authority. These devices automatically transmit fiscal data daily. RT printers, designed for individual POS terminals, handle transactions, print receipts, and report to the authorities, ensuring data integrity and compliance.

### Simulation mode[](#simulation-mode)

Warning

 Since the simulation mode sends data to the authorities, it should only be enabled at the very start of the printer’s configuration process. Once the printer is switched to the production mode, it cannot be reverted to the simulation mode.

To test the fiscal printer setup with Odoo, configure the fiscal printer in the simulation mode as follows:

- 

Make sure the fiscal printer is set to its default state: printer on, start-up cycle complete, and no transaction in progress.

- 

Type` 3333`.

- 

Press Chiave. The screen displays Scelta Funzione.

- 

Type` 14`. The screen displays Apprendimento.

- 

Type` 62`. The screen displays Simulazione.

- 

To turn the no into a si, press X.

- 

To confirm, press Contante.

- 

Press Chiave.

To configure the printer for production, repeat the steps above.

Note

 To test the printer configuration, the physical device must first be obtained and registered with the relevant authorities.

### Setting up the printer to work with Odoo[](#setting-up-the-printer-to-work-with-odoo)

Fiscal printers are meant to work only in the local network. This means the printer and the device running[ Odoo Point of Sale](../../sales/point_of_sale.html)must be connected to the same network.

Fiscal printers are typically configured to use HTTP by default. To ensure compatibility with Odoo, the settings must be updated to enable HTTPS support on the printer. This can be done using either the EpsonFPWizard configuration software or the keyboard connected to the printer.

To set up the fiscal printer using the keyboard, follow these steps:

- 

Make sure the fiscal printer is set to its default state: printer on, start-up cycle complete, and no transaction in progress.

- 

Type` 3333`.

- 

Press Chiave. The screen displays Scelta Funzione.

- 

Type` 34`. The screen displays Web Server.

- 

Press Contante 3 times until the screen displays Web Server: SSL.

- 

To turn the value` 0` into a` 1`, press X.

- 

To confirm, press Contante 3 times.

- 

Press Chiave.

Then, log in to the printer with the device that runs[ Odoo Point of Sale](../../sales/point_of_sale.html)so it recognizes the printer’s certificate.

To approve and install the printer’s certificate, follow these steps:

- 

Access the printer by opening a web browser and entering` https://<ip-of-your-printer>`in the address bar. A Warning: Potential Security Risk Ahead security message appears.

- 

Click Advanced to show the certificate approval options.

- 

Click Proceed to validate the certificate.

Then, to ensure[ Odoo Point of Sale](../../sales/point_of_sale.html)is configured with the fiscal printer, go to Point of Sale ‣ Configuration ‣ Settings. In the Connected Devices section, add the IP address in the Italian Fiscal Printer IP address and enable Use HTTPS.

## Ri.Ba. (Ricevuta Bancaria)[](#ri-ba-ricevuta-bancaria)

Ri.Ba.is a payment method widely used in Italy where vendors request payments through their bank, which forwards the request to the customer’s own bank and takes responsibility for the collection. This enables payment automation and reduces risks for the vendor.

The vendor generally uploads a fixed-format text file with the list of payments to the bank’s web portal.

Note

 Ri.Ba.are exclusively for** domestic payments** in Italy. For recurring international payments, please use[ SEPA Direct Debt (SDD)](../accounting/payments/batch_sdd)

### Configuration[](#configuration)

- 

Check that the` l10n_it_riba` module is[ installed](../../general/apps_modules.html#general-install).

- 

Go to Settings ‣ Users & Companies ‣ Companies and select the company that will use Ri.Ba..

- 

Fill out the required SIA Code.

Note

 The SIA Code identifies businesses within the Italian banking network and is used to receive money through specific payment methods. It consists of one letter and four digits (e.g., T1234) and can usually be found on the bank’s portal or obtained by contacting the bank.

- 

Ensure the Company’s bank account has an Italian IBAN.

See also

 How to configure[ Bank Accounts](../accounting/bank.html)

### Accept Ri.Ba. for your invoices[](#accept-ri-ba-for-your-invoices)

Payments of type Ri.Ba.can be registered from the Invoices(Accounting ‣ Customers ‣ Invoices).

Important

 Make sure that your invoice involves a Partner that has a bank account with an Italian IBAN.

Then, all Payments must be grouped in a** Batch Payment**.

See also

- 

[ Batch Payments](../accounting/payments.html)

- 

[Create a Batch Payment](../accounting/payments/batch.html)

Once you press the Validate button for the Batch Payment, the Ri.Ba.file is generated and attached to the Batch Payment, so you can download it and upload it through your bank’s web portal.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/italy.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](jordan.html)|
- [previous](indonesia.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Italy]()