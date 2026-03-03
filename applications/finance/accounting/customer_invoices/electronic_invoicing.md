> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/customer_invoices/electronic_invoicing.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/customer_invoices/electronic_invoicing.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/customer_invoices/electronic_invoicing.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/customer_invoices/electronic_invoicing.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](sequence.html)|
- [previous](deferred_revenues.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Electronic invoicing (EDI)]()

# Electronic invoicing (EDI)[](#electronic-invoicing-edi)

EDI, or electronic data interchange, is the inter-company communication of business documents, such as purchase orders and invoices, in a standard format. Sending documents according to an EDI standard ensures that the system receiving the message can interpret the information correctly. Various EDI file formats are available depending on your company’s country.

The EDI feature allows companies to automate administrative processes. It may also be required by some governments for fiscal control or to support administrative procedures. Electronic sending of documents such as customer invoices, credit notes, or vendor bills is one application of EDI.

Odoo supports e-invoicing in many countries. Refer to the[ country’s page](#accounting-e-invoicing-peppol-country-specific)for more details.

See also

[ Fiscal localizations documentation](../../fiscal_localizations.html)

## Configuration[](#configuration)

By default, the format available in the[ send window](#accounting-e-invoicing-generation)depends on the customer’s country.

To define a specific e-invoicing format for a customer, go to Accounting ‣ Customers ‣ Customers, access the customer form, go to the Accounting tab, and select the appropriate Format in the Customer invoices section.

## E-invoice generation[](#e-invoice-generation)

From a confirmed invoice, click Send. In the Print & Send window, enable the relevant e-invoicing format option (e.g.,by Peppol), then click Send to generate and attach the corresponding e-invoicing XML file.

## Peppol[](#peppol)

The[ Peppol](https://peppol.org/about/)network ensures the exchange of documents and information between companies and governmental authorities. It is primarily used for electronic invoicing, and its access points (connectors to the Peppol network) allow companies to send electronic documents such as customer invoices and credit notes and receive documents like vendor bills and refunds.

In this case, Odoo acts as both an** access point** and an SMP and enables electronic invoicing transactions without the need to send invoices or bills by email or post.

Note

- 

 Peppol registration is** free** and available in Odoo Community.

- 

Supported formats for sending documents include** BIS Billing 3.0, XRechnung CIUS, and NLCIUS**.

- The following** countries** are eligible for** Peppol registration in Odoo**:
Andorra, Albania, Austria, Bosnia and Herzegovina, Belgium, Bulgaria, Switzerland, Cyprus, Czech Republic, Germany, Denmark, Estonia, Spain, Finland, France, United Kingdom, Greece, Croatia, Hungary, Ireland, Iceland, Italy, Liechtenstein, Lithuania, Luxembourg, Latvia, Monaco, Montenegro, North Macedonia, Malta, Netherlands, Norway, Poland, Portugal, Romania, Serbia, Sweden, Slovenia, Slovakia, San Marino, Turkey, Holy See (Vatican City State).

### Registration[](#registration)

To register on Peppol, go to Accounting ‣ Configuration ‣ Settings and scroll to the PEPPOL Electronic Invoicing section. Then, follow these steps:

- 

Click Activate Electronic Invoicing and fill in the following fields:

  - 

Using the**(down arrow)icon, make sure the relevant country-specific Peppol endpoint identifier is selected in the dropdown list, then enter your Peppol endpoint (usually a Company Registry or VAT number).

  - 

Email

  - 

 Phone, including the country code (e.g.,`+32` in Belgium)

- 

Click Activate Peppol. The registration is then pending activation and should be automatically activated within a day.

See also

[ Peppol endpoint - OpenPeppol eDEC Code Lists](https://docs.peppol.eu/edelivery/codelists/)(open the “Participant Identifier Schemes” as HTML page)

- 

Define where documents should be received:

  - 

Receive in Journal: If necessary, select another purchase journal in the Incoming Invoices Journal field.

  - 

[Receive in Documents](../../../productivity/documents.html): Select a folder in the Document Workspace field if multiple purchase journals are used.

- 

Click Save.

All invoices and vendor bills can then be sent/received directly using Peppol.

Note

- 

 To update the Primary contact email, click** Advanced Configuration, modify it, and click Save.

- 

If you are using an access point from a previous provider, make sure to deregister from it first, then register with your new access point, unless it’s Hermes (BOSA). If using Hermes (BOSA), no action is needed; the migration is handled automatically.

Tip

- 

 To manually trigger the scheduled action used to check the Peppol registration status, enable[ developer mode](../../../general/developer_mode.html#developer-mode), open the Settings app, go to Settings ‣ Technical ‣ Scheduled actions, and search for Peppol: update participant status. Open the scheduled action, then click Run Manually.

- 

To try Peppol without sending real data, enable demo mode by selecting Odoo Demo ID as the Peppol endpoint identifier. To switch back to production mode,[deregister from the demo mode](#accounting-e-invoicing-peppol-deregister)and[ register](#accounting-e-invoicing-peppol-registration)in production.

### Contact verification[](#contact-verification)

Before sending an invoice to a contact using Peppol, make sure the contact is registered as a Peppol participant. To do so, follow these steps:

- 

Go to Accounting ‣ Customers ‣ Customers and access the customer’s form.

- 

In the Accounting tab, check the following information in the Customer invoices section:

  - 

eInvoice format: Select the relevant format.

  - 

Using the**(down arrow)icon, make sure the relevant country-specific Peppol endpoint identifier is selected in the dropdown list, then enter the customer’s endpoint identifier, usually a Company Registry or VAT number.

- 

To verify the contact, enable[ developer mode](../../../general/developer_mode.html#developer-mode)and click Verify. Its Peppol endpoint verification is marked as Valid if the contact is found on the Peppol network.

Important

 While Odoo prefills the endpoint number based on the information available for a contact, verifying these details with the contact is recommended.

### Send invoices[](#send-invoices)

All posted invoices that are ready to be sent via Peppol can be viewed in the Invoices list view in the following ways:

- 

Use the**(adjust settings) button to add the Peppol status column.

- 

Apply the Peppol Ready filter in the search bar.

To send the invoice to the customer via Peppol, click Send on the confirmed invoice form. In the Send window, enable the by Peppol option and click Send.

Tip

- 

[ Multiple invoices](../customer_invoices.html#accounting-invoice-sending-multiple-invoices)can also be sent in batches via Peppol.

- 

Set the preferred[ Invoice sending](../customer_invoices.html#accounting-invoice-sending)method for a customer to by Peppol in the Customer Invoices section of the customer form’s Accounting tab.

The status is updated to Done once the invoices have been successfully delivered to the contact’s access point.

### Receive vendor bills[](#receive-vendor-bills)

New documents received via Peppol are checked multiple times a day. Depending on the[ registration settings](#accounting-e-invoicing-peppol-registration), received documents are automatically:

- 

either imported into the purchase journal set in the PEPPOL Electronic Invoicing section, and corresponding vendor bills are created as drafts;

- 

or received via the[ Documents app](#accounting-e-invoicing-receive-vendor-bills-documents-app).

Tip

 To manually trigger the scheduled action used to retrieve incoming Peppol documents, enable[ developer mode](../../../general/developer_mode.html#developer-mode), open the Settings app, go to Settings ‣ Technical ‣ Scheduled actions, and search for Peppol: retrieve new documents. Open the scheduled action, then click Run Manually.

#### Vendor bills reception in Documents[](#vendor-bills-reception-in-documents)

Note

 Make sure the Documents - Import from Peppol(`documents_account_peppol`) module is[ installed](../../../general/apps_modules.html#general-install).

To receive vendor bills via the[ Documents app](../../../productivity/documents.html), follow these steps:

- 

In the Documents app, create a specific[ folder](../../../productivity/documents.html#documents-folders)or enable[ file centralization](../../../productivity/documents.html#documents-file-centralization)for Accounting documents.

- 

Open the Accounting app, go to Accounting ‣ Configuration ‣ Settings, and scroll to the PEPPOL Electronic Invoicing section.

- 

In the Document Workspace field, choose the relevant folder.

- 

Use the Document Tags field to add tags to incoming Peppol documents for easy identification.

- 

Click Save.

Then, open the Document app, navigate to the appropriate folder, select the relevant vendor bills, and click Create Vendor Bill. The corresponding vendor bill is then created.

### Peppol deregistration from Odoo[](#peppol-deregistration-from-odoo)

Only one Peppol receiver registration can be active for each Peppol endpoint identifier at a time. To stop using Odoo as the Peppol access point, e.g., to switch to another provider or reconfigure the registration for a new database, you must first deregister from Peppol. To do so, go to Accounting ‣ Configuration ‣ Settings, scroll down to the PEPPOL Electronic Invoicing section, and click** Advanced Configuration. Then click Remove from Peppol and confirm.

Once removed, the Peppol registration is deleted from the database, and documents can no longer be sent or received via Peppol in Odoo.

## Country-specific e-invoicing details[](#country-specific-e-invoicing-details)

Refer to the following pages for detailed, country-specific information:

- 

[Argentina](electronic_invoicing/argentina.html)

- 

[Austria](electronic_invoicing/austria.html)

- 

[Belgium](electronic_invoicing/belgium.html)

- 

[Brazil](electronic_invoicing/brazil.html)

- 

[Chile](electronic_invoicing/chile.html)

- 

[Colombia](electronic_invoicing/colombia.html)

- 

[Croatia](electronic_invoicing/croatia.html)

- 

[Ecuador](electronic_invoicing/ecuador.html)

- 

[Estonia](electronic_invoicing/estonia.html)

- 

[Finland](electronic_invoicing/finland.html)

- 

[Guatemala](electronic_invoicing/guatemala.html)

- 

[Hungary](electronic_invoicing/hungary.html)

- 

[Ireland](electronic_invoicing/ireland.html)

- 

[Italy](electronic_invoicing/italy.html)

- 

[Latvia](electronic_invoicing/latvia.html)

- 

[Lithuania](electronic_invoicing/lithuania.html)

- 

[Luxembourg](electronic_invoicing/luxembourg.html)

- 

[Mexico](electronic_invoicing/mexico.html)

- 

[Netherlands](electronic_invoicing/netherlands.html)

- 

[Norway](electronic_invoicing/norway.html)

- 

[Peru](electronic_invoicing/peru.html)

- 

[Romania](electronic_invoicing/romania.html)

- 

[Spain](electronic_invoicing/spain.html)

- 

[Spain - Basque Country](electronic_invoicing/basque_country.html)

- 

[Uruguay](electronic_invoicing/uruguay.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/customer_invoices/electronic_invoicing.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](sequence.html)|
- [previous](deferred_revenues.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Electronic invoicing (EDI)]()