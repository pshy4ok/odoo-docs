> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/sales_quotations/pdf_quote_builder.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/sales_quotations/pdf_quote_builder.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/sales_quotations/pdf_quote_builder.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/sales_quotations/pdf_quote_builder.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../invoicing.html)|
- [previous](orders_and_variants.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Sales quotations](../sales_quotations.html)»
- [PDF quote builder]()

# PDF quote builder[](#pdf-quote-builder)

The* PDF Quote Builder* in Odoo** Sales** app provides the opportunity to send customers a fully customized PDF file for quotes, showcasing the company and products, with various information and design elements, instead of showing the price and total.

The PDF Quote Builder groups header pages, product descriptions, prices, and footer pages to create a detailed quote. It can also inject dynamic texts or custom notes in the PDF to personalize the offer for the customer.

Having a customized PDF in quotes provides a heightened conclusion to the shopping experience for customers, and adds an elegant level of professionalism to a company.

See also

[ Odoo Quick Tips - Create a PDF quote [video]](https://www.youtube.com/watch?v=tQNydBZt-VI)

Note

 It is recommended to edit PDF forms with Adobe software. The form fields on the header and footer PDF templates are necessary to get dynamic values with Odoo.

## Configuration[](#configuration)

In order to add custom PDF files for quotes, the PDF Quote builder feature* must* be configured.

To do that, navigate to Sales app ‣ Configuration ‣ Settings and scroll to the Quotations & Orders section. Tick the PDF Quote builder checkbox feature, then click Save.

Once enabled, a**(right arrow)icon for Headers/Footers appears beneath it.

## Add PDF as Header/Footer[](#add-pdf-as-header-footer)

Important

 Odoo does** not** allow PDF field names to have a space in them. Only use alphanumerics, hyphens, or underscores.

In Odoo** Sales** app allows for the addition a custom PDF, which serves as either as a header or a footer. Activating the PDF quote builder in a quotation, enables the selection of multiple headers and footers, which are inserted into the final PDF.

To add a custom PDF as header or footer, start by navigating to Sales app ‣ Configuration. Click the**(right arrow)icon for Headers/Footers and all available templates appear in a default Kanban view.

Click New or Upload. Clicking Upload instantly provides the opportunity to upload the desired document.

Then, the document can be further configured on the document card, or by clicking the**(vertical ellipsis)icon in the top-right corner of the document card, and then clicking Edit.

Clicking New reveals a blank documents form, in which the desired PDF can be uploaded via the Upload your file button on the form, located in the File Content field.

Various information and configurations related to the uploaded document can be modified here.

The first field on the documents form is for the Name of the document, and it is grayed-out (not clickable) until a document is uploaded. Once a PDF has been uploaded, the Name field is auto-populated with the name of the PDF, and it can then be edited.

Then, in the Document Type field, click the drop-down menu, and select either:Header, or Footer to define whether these files are selectable at the beginning or at the end of the quote.

Under this, in the Quotation Templates section, this PDF can be restricted quotation templates only.

Note

 Alternatively, navigate to Sales app ‣ Configuration ‣ Quotation Templates, select a template and directly Add or Upload a PDF to it in the Quote Builder tab.

Lastly, beside the File Content field, the Configure dynamic fields option is available.

## Dynamic text in PDFs[](#dynamic-text-in-pdfs)

While creating custom PDFs for quotes, use* dynamic text* for Odoo to auto-fill the PDF content with information related to the quote from the Odoo database, like names, prices, etc.

Dynamic text values are form components (text inputs) that can be added in a PDF file, and Odoo automatically fills those values in with information related to the quote.

### Dynamic text values[](#dynamic-text-values)

Below are common dynamic text values used in custom PDFs that are already mapped to the correct fields, and what they represent.

For headers and footers PDF:

- 

name: Sales Order Reference

- 

 partner_id__name: Customer Name

- 

 user_id__name: Salesperson Name

- 

 amount_untaxed: Untaxed Amount

- 

 amount_total: Total Amount

- 

 delivery_date: Delivery Date

- 

 validity_date: Expiration Date

- 

 client_order_ref: Customer Reference

 For product PDF:

- 

description: Product Description

- 

 quantity: Quantity

- 

 uom: Unit of Measure (UoM)

- 

price_unit: Price Unit

- 

 discount: Discount

- 

 product_sale_price: Product List Price

- 

 taxes: Taxes name joined by a comma (`,`)

- 

tax_excl_price: Tax Excluded Price

- 

 tax_incl_price: Tax Included Price

 After uploading a PDF, click Configure dynamic fields. This allows the mapping of any field name found in the PDF to the desired displayed field by writing down any existing path. Headers and footers start from the current* sale_order* model, while product documents follow their path from their sale_order_line. Leaving that path empty fills a custom note directly from the specific quote that requires it.

Example

 When a PDF is built, it is best practice to use common dynamic text values (name and partner_id_name). When uploaded into the database, Odoo auto-populates those fields with the information from their respective fields.

In this case, Odoo would auto-populate the Sales Order Reference in the name dynamic text field, and the Customer Name in the partner_id_name field.

Once the PDF files are complete, save them to the computer’s hard drive. Next, navigate to Sales app ‣ Configuration ‣ Headers/Footers, and click Upload. Select the PDF file to be uploaded, then click Open. The PDF is added to the database, and appears in the first Kanban card.

Note

 The Kanban template cards can be rearranged by clicking and dragging the template into the desired location.

Example

 When uploading PDF containing the form field invoice_partner_country, which is an information available in the sales order, configure the path of the Form Field Name to:

- 

partner_invoice_id.country_id.name for a header or footer document

- 

 order_id.partner_invoice_id.country_id.name for a product document fills the form with the invoice partner country’s name when the PDF is built.

Tip

 When uploading any PDF containing the form field custom_note, leaving the path empty allows the seller to write down any note where that form field is in that document and shown when the PDF is built.

## Add PDF to product[](#add-pdf-to-product)

In the Odoo** Sales** app, it is also possible to add a custom PDF to a product form. When a PDF is added to a product, and that product is used in a quotation, that PDF is also inserted in the final PDF.

To add a custom PDF to a product, start by navigating to Sales app ‣ Products ‣ Products, and select the desired product to add a custom PDF to.

Note

 A document could also be added to a product variant, instead of a product. If there are documents on a product* and* on its variant,**only** the documents in the variant are shown.

To add a custom document to a product variant, navigate to Sales app ‣ Products ‣ Product Variants. Select the desired variant, click the Documents smart button, and proceed to upload the custom document to the specific product variant.

On the product page, click the Documents smart button at the top of the page to navigate to a Documents page for that product, where files related to that product can be uploaded. From this page, either click New or Upload.

Clicking Upload opens the computer’s local file directory. An uploaded document can be further configured on the document card, or by clicking the**(vertical ellipsis)icon in the top-right corner of the document card, and then clicking Edit.

Clicking New reveals a blank documents form, in which the desired PDF can be uploaded via the Upload your file button on the form, located in the File Content field.

### PDF form configuration[](#pdf-form-configuration)

The first field on the documents form is for the Name of the document, and it is grayed-out (not clickable) until a document is uploaded. Once a PDF has been uploaded, the Name field is auto-populated with the name of the PDF, and it can then be edited.

Prior to uploading a document, there’s the option to designate whether the document is a File or URL from the Type drop-down field menu.

Note

 If a PDF is uploaded, the Type field is auto-populated to File, and it cannot be modified.

Then, in the Sales section, click the drop-down menu in the Visible at field, and select either:On quotation,On confirmed order, or Inside quote pdf.

- 

Quotation: The document is sent to (and accessible by) customers at any time.

- 

Confirmed order: The document is sent to customers upon the confirmation of an order. This is best for user manuals and other supplemental documents.

- 

Inside quote: The document is included in the PDF of the quotation, between the header pages and the Pricing section of the quote.

Example

 When the Inside quote option for the Visible at field is chosen, and the custom PDF file,`Corner Desk.pdf` is uploaded, the PDF is visible on the quotation in the* customer portal* under the Documents field.

Beside the File Content field, is the Configure dynamic fields option. When doing so, remember that the starting model is the sale_order_line, unlike for headers and footers that start from the sale_order.

Lastly, in the E-Commerce section, decide whether or not to Publish on Website so that the PDF appears on the product page in the online store.

Example

 When the Publish on Website option is enabled, a link to the uploaded document,`Corner Desk.pdf`, appears on the product’s page in the online store.

It appears beneath a Documents heading, with a link showcasing the name of the uploaded document.

## PDF quote[](#pdf-quote)

On a sales order, in the Quote Builder tab, select additional documents to be merged into the final PDF. If a selected document has custom fields, they appear as editable text boxes to be filled in.

Once a quote with a preconfigured PDF has been confirmed, Odoo provides the option to print the confirmed quote to check for errors, or to keep for records.

To print the PDF quote, navigate to the confirmed quote, and click** Actions to reveal a drop-down menu. From this drop-down menu, select Print, then select PDF Quote.

Doing so instantly downloads the PDF quote. When opened, the PDF quote, along with the configured product PDF that was set to be visible inside the quote, can be viewed and printed.

Note

 Download these[` PDF quote builder examples`](../../../../_downloads/c2c6ce32294dfddffcfefcf2775f7a09/pdfquotebuilderexamples.zip)or download[` sample quotation`](../../../../_downloads/312a470653db882b08ad72eb30cb4088/sample_quotation.pdf)for added reference.

See also

- 

[ Quotation templates](quote_template.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/sales_quotations/pdf_quote_builder.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../invoicing.html)|
- [previous](orders_and_variants.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Sales quotations](../sales_quotations.html)»
- [PDF quote builder]()