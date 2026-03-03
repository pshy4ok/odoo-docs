> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/vendor_bills/invoice_digitization.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/vendor_bills/invoice_digitization.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/vendor_bills/invoice_digitization.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/vendor_bills/invoice_digitization.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](assets.html)|
- [previous](../vendor_bills.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Vendor bills](../vendor_bills.html)»
- [Document digitization]()

# Document digitization[](#document-digitization)

Document digitization refers to the process of converting paper or digital documents into records in a database. Using OCR and artificial intelligence technologies, Odoo reads the content and automatically creates and fills in the record’s details. This process is mainly used for vendor bills (or refunds).

Note

 Although less common, this digitization process can also be applied to customer invoices and credit notes. The[ settings](#accounting-bill-digitization-configuration)need to be adjusted accordingly.

See also

- 

[ Test Odoo’s invoice digitization](https://www.odoo.com/app/invoice-automation)

- 

[Odoo Tutorials: Vendor Bill Digitization](https://www.odoo.com/slides/slide/vendor-bill-digitization-7065)

- 

[In-app purchases (IAP)](../../../essentials/in_app_purchase.html)

## Configuration[](#configuration)

Go to Accounting ‣ Configuration ‣ Settings and navigate to the Digitization section. Enable the Document Digitization option and choose whether Vendor Bills should be processed automatically or on demand.

Note

 If the Single Invoice Line Per Tax option is enabled, only one line is created per tax in the new vendor bill, regardless of the number of lines on it.

## Vendor bills upload[](#vendor-bills-upload)

Vendor bills are[ uploaded manually](#accounting-bill-digitization-manual-upload)or sent to a[ designated email alias](#accounting-bill-digitization-email-alias)to be digitized. They can also be[ automatically posted](#accounting-bill-digitization-auto-post-bills)for selected vendors.

Note

 Once the bill is uploaded, the document preview appears on the right side of the screen.

See also

[ Vendor bills](../vendor_bills.html)

### Manual upload[](#manual-upload)

In the Accounting dashboard, drag and drop vendor bills into the desired purchase journal or click Upload on the purchase journal.

### Upload via email alias[](#upload-via-email-alias)

Vendor bills can be uploaded via an email alias associated with the relevant journal in two ways:

- 

scanned from a connected scanner configured to send email to an email alias;

- 

sent directly to an email alias.

Each PDF attached to the email is automatically converted into a new draft vendor bill.

Note

- 

 Only PDF and XML formats are processed via an email alias associated with a journal.

- 

JPEG files must be processed via[ email alias in the Documents app](../../../productivity/documents.html#documents-email-aliases).

To add an email alias to a journal, follow these steps:

- 

Make sure an[ alias domain](../../../websites/website/configuration/domain_names.html)has been configured.

- 

The default email alias` vendor-bills@`followed by the alias domain is automatically created and available in the Advanced Settings tab of the Vendor Bills journal.

- 

To change a default email alias, go to Accounting ‣ Configuration ‣ Journals, select the corresponding journal, and edit the Email Alias in the Advanced Settings tab.

- 

Configure the connected scanner to send scanned documents to the email alias, if needed.

Note

 Alternatively, an[ email alias in the Documents app](../../../productivity/documents.html#documents-email-aliases)can be used to automatically send vendor bills to the Finance[ folder](../../../productivity/documents.html#documents-folders)(e.g.,`inbox-financial@example.odoo.com`).

### Automatic vendor bill posting[](#automatic-vendor-bill-posting)

Note

 To use the Auto-post bills option, the Digitize automatically setting in the[ Document Digitization](#accounting-bill-digitization-configuration)section must be enabled for vendor bills.

To automatically post digitized vendor bills for specific vendors, go to Accounting ‣ Vendors ‣ Vendors and click the desired vendor. In the Accounting tab of the contact form, select an Auto-post bills option in the Automation section:

- 

Always

- 

 Ask after 3 validations without edits: When the third uploaded bill is confirmed without any edits, an Autopost Bills window appears. The following options can be chosen:Activate auto-validation,Ask me later, or Never for this vendor.

- 

Never

 Note

 Since automation is triggered after three validated bills without edits, the contact name must already exist in the database, and each uploaded vendor bill must include a bill date.

## Digitization and data recognition with AI[](#digitization-and-data-recognition-with-ai)

Depending on the[ settings](#accounting-bill-digitization-configuration), documents are either automatically digitized or require manual processing if digitization is set to on-demand only.

To manually digitize an[ uploaded document](#accounting-bill-digitization-vendor-bills-upload), click Digitize document.

Once the document has been digitized, a blue banner appears; click** Refresh. Review and correct any information uploaded during digitization: click on the related field(s) to edit them, or click Reload AI data to refresh the data.

Then, click Confirm to post the document.

Tip

 Once a document has been digitized, the Vendor field remains empty if the vendor doesn’t exist in the database. To add it, click the**(down arrow)in the Vendor field; the vendor name appears highlighted in the document preview on the right. Click it to open a new vendor form with the name pre-filled.

Note

 The following vendor bill fields are recognized by OCR:

- 

Vendor,Bill Reference,Bill Date,Payment Reference(only in the Belgian +++xxx/xxxx/xxxxx+++ format),Recipient Bank,Due Date, and the currency (in a[ multi-currency](../get_started/multi_currency.html)environment and if the currency is activated).

- 

From the Invoices Lines tab:Product description/label,Quantity, unit Price,Taxes(if the[ tax is activated](../taxes.html#taxes-list-activation); this field is not recognized by OCR for the[ Indian localization](../../fiscal_localizations/india.html)),Untaxed Amount, and Total.

## Purchase order matching[](#purchase-order-matching)

When a digitized vendor bill is recognized by OCR, Odoo searches the database for a matching purchase order. If found, the vendor bill can be manually matched with the existing open purchase order lines.

Once a vendor bill has been[ uploaded](#accounting-bill-digitization-vendor-bills-upload)and[ digitized](#accounting-bill-digitization-digitization), click the Purchase matching smart button to access the Purchase matching list view, displaying all purchase order lines linked to the vendor assigned to the vendor bill. Then, select the relevant purchase order lines and the draft vendor bill (shown in grey), and click Match.

Tip

 In the Purchase Matching list view, update the Quantity and Price in the purchase order lines, if necessary.

If there is no existing purchase order related to the vendor of the uploaded vendor bill, a new purchase order can be directly created from the vendor bill lines. To do so, follow these steps:

- 

Once the vendor bill is uploaded, make sure the Vendor field is filled in with the correct vendor.

- 

Click the Purchase matching smart button, select the draft vendor bill in the list (shown in grey), and click Add to PO.

- 

In the Add to Purchase Order window, start typing in the Purchase Order field and select Create and edit.

- 

In the Create Purchase Order window, select the vendor assigned to the vendor bill, then complete all[ required fields](../../../inventory_and_mrp/purchase/manage_deals/rfq.html#purchase-manage-deals-create-new-rfq)and click Confirm.

- 

In the Purchase Matching list view, select the relevant purchase order lines and the draft vendor bill (shown in grey), and click Match.

Note

 If any information required for the purchase order fields is missing, click Save and Close in the Create Purchase Order window. Then, open the Purchase app to fill in the fields and[ confirm the purchase order](../../../inventory_and_mrp/purchase/manage_deals/rfq.html#purchase-manage-deals-confirm-order).

Tip

- 

 Electronic vendor bills with embedded XML ensure more accurate and efficient processing.

- 

Alternatively, the[ Auto-complete](../vendor_bills.html#accounting-vendor-bills-bill-completion)feature can transfer information from the purchase order to the vendor bill, without requiring OCR.

## Pricing[](#pricing)

The document digitization feature is an In-App Purchase (IAP) service requiring prepaid credits. Digitizing one document uses one credit.

To buy credits,[go to the Settings app](../../../essentials/in_app_purchase.html#iap-buying-credits)or Accounting ‣ Configuration ‣ Settings, navigate to the Digitization section, and click Buy credits.

Note

- 

 Odoo Enterprise users with a valid subscription get free credits to test IAP features before purchasing more credits for the database. This includes demo/training databases, educational databases, and one-app-free databases.

- 

XML files don’t require OCR credits because they contain structured data that can be processed directly, without OCR.

See also

- 

[ Odoo In-App Purchase Privacy Policy](https://iap.odoo.com/privacy#header_6)

- 

[In-app purchases (IAP)](../../../essentials/in_app_purchase.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/vendor_bills/invoice_digitization.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](assets.html)|
- [previous](../vendor_bills.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Vendor bills](../vendor_bills.html)»
- [Document digitization]()