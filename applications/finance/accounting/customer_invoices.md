> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/customer_invoices.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/customer_invoices.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/customer_invoices.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/customer_invoices.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/customer_invoices.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/customer_invoices.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/customer_invoices.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/customer_invoices.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/customer_invoices.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/customer_invoices.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/customer_invoices.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/customer_invoices.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/customer_invoices.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/customer_invoices.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/customer_invoices.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/customer_invoices.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/customer_invoices.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/customer_invoices.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/customer_invoices.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/customer_invoices.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/customer_invoices.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](customer_invoices/overview.html)|
- [previous](taxes/B2B_B2C.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Accounting and Invoicing](../accounting.html)»
- [Customer invoices]()

# Customer invoices[](#customer-invoices)

A customer invoice is a document issued by a company for products and/or services sold to a customer. It records receivables as they are sent to customers. Customer invoices can include amounts due for the goods and/or services provided, applicable sales taxes, shipping and handling fees, and other charges. Odoo supports multiple invoicing and payment workflows.

See also

[ Invoicing processes](customer_invoices/overview.html)

From draft invoice to profit and loss report, the process involves several steps once the goods (or services) have been ordered/shipped (or rendered) to a customer, depending on the invoicing policy:

- 

[Invoice creation](#accounting-invoice-creation)

- 

[Invoice confirmation](#accounting-invoice-confirmation)

- 

[Invoice sending](#accounting-invoice-sending)

- 

[Payment and reconciliation](#accounting-invoice-paymentandreconciliation)

- 

[Payment follow-up](#accounting-invoice-followup)

- 

[Reporting](#accounting-invoice-reporting)

## Invoice creation[](#invoice-creation)

Draft invoices can be created directly from documents like sales orders or purchase orders or manually from the Customer Invoices journal in the Accounting Dashboard.

An invoice must include the required information to enable the customer to pay promptly for their goods and services. Make sure the following fields are appropriately completed:

- 

Customer: When a customer is selected, Odoo automatically pulls information from the customer record like the invoice address,[preferred payment terms](customer_invoices/payment_terms.html),[fiscal positions](taxes/fiscal_positions.html), receivable account, and more onto the invoice. To change these values for this specific invoice, edit them directly on the invoice. To change them for future invoices, change the values on the contact record.

- 

Invoice Date: If not set manually, this field is automatically set as the current date upon confirmation.

- 

Due Date or[ payment terms](customer_invoices/payment_terms.html): To specify when the customer has to pay the invoice.

- 

Journal: Automatically set and can be changed if needed.

- 

[Currency](get_started/multi_currency.html). If the invoice’s currency differs from the company’s currency, the currency exchange rate is automatically displayed.

In the Invoice Lines tab:

- 

Product: Click Add a line, then search for and select the product.

- 

Quantity

- 

 Price

- 

[ Taxes](taxes.html)(if applicable)

To access the product catalog and view all items in an organized display, click[ Catalog](../../inventory_and_mrp/inventory/warehouses_storage/inventory_management/product_catalog.html). When the products and quantities are selected, click Back to Invoice to return to the invoice; the selected catalog items will appear in the invoice lines.

Tip

 To display the total amount of the invoice in words, go to Accounting ‣ Configuration ‣ Settings and activate the Total amount of invoice in letters option.

The Journal Items tab displays the accounting entries created. Additional invoice information such as the Customer Reference,Payment Reference,[Fiscal Positions](taxes/fiscal_positions.html),[Incoterms](customer_invoices/incoterms.html), and more can be added or modified in the Other Info tab.

Note

 Odoo initially creates invoices in Draft status. Draft invoices have no accounting impact until they are[ confirmed](#accounting-invoice-confirmation).

See also

[ Pro-forma invoices](../../sales/sales/invoicing/proforma.html)

## Invoice confirmation[](#invoice-confirmation)

Click Confirm when the invoice is completed. The invoice’s status changes to Posted, and a journal entry is generated based on the invoice configuration. On confirmation, Odoo assigns each invoice a unique number from a defined[ sequence](customer_invoices/sequence.html).

Note

- 

 Once confirmed, an invoice can no longer be updated. Click Reset to draft if changes are needed.

- 

If required, invoices and other journal entries can be locked once posted using the[ Secure posted entries with hash](reporting/data_inalterability.html#data-inalterability-restricted)feature.

## Invoice sending[](#invoice-sending)

To set a preferred Invoice sending method for a customer, go to Accounting ‣ Customers ‣ Customers and select the customer. In the Accounting tab of the contact form, select the preferred Invoice sending method in the Customer Invoices section.

Note

 Sending letters in Odoo requires[ In-App Purchase (IAP)](../../essentials/in_app_purchase.html)credit or tokens.

To send the invoice to the customer, navigate back to the invoice record and follow these steps:

- 

Click Send.

- 

If the[ default invoice layout](../../studio/pdf_reports.html#studio-pdf-reports-default-layout)has not been customized yet, a Configure your document layout pop-up window appears. Configure the layout and click Continue.

Note

  - 

 The document layout can be changed at any time in the general settings.

  - 

To add a QR code for banking app payments to the invoice, enable the QR Code option in the Configure Your Document Layout window. To modify this option, go to Accounting ‣ Configuration ‣ Settings, scroll down to the Customer Payments section, and enable/disable the QR Codes option.

- 

In the Send window:

  - 

If a preferred Invoice sending method was set in the contact form, it is selected by default. Select another one if needed.

  - 

If no preferred Invoice sending method was set in the contact form, select the method to use for sending the invoice to the customer.

- 

Click Send if the by Email option is selected, or click Download.

### Sending multiple invoices[](#sending-multiple-invoices)

To send and print multiple invoices, go to Accounting ‣ Customers ‣ Invoices, select them in the Invoices list view and click Send. The Send window displays the selected invoice sending methods based on the preferred method set.

A banner is added to the selected invoices to indicate they are part of an ongoing send and print batch. This helps prevent the process from being triggered manually again, as it may take some time to complete for exceptionally large batches.

To check all invoices that have not yet been sent, go to Accounting ‣ Customers ‣ Invoices. In the Invoices list view, click into the search bar and filter on Not Sent.

## Payment and reconciliation[](#payment-and-reconciliation)

In Odoo, an invoice is considered Paid when the associated accounting entry has been reconciled with a corresponding bank transaction.

See also

- 

[ Payments](payments.html)

- 

[Bank reconciliation](bank/reconciliation.html)

## Payment follow-up[](#payment-follow-up)

Odoo’s[ follow-up actions](payments/follow_up.html)help companies follow up on customer invoices. Different actions can be set up to remind customers to pay their outstanding invoices, depending on how much the customer is overdue. These actions are bundled into follow-up levels that trigger when an invoice is overdue by a certain number of days. If there are multiple overdue invoices for the same customer, the actions are performed on the most overdue invoice.

## Reporting[](#reporting)

### Partner reports[](#partner-reports)

#### Partner Ledger[](#partner-ledger)

The Partner Ledger report shows the balance of customers and suppliers. To access it, go to Accounting ‣ Reporting ‣ Partner Ledger.

#### Aged Receivable[](#aged-receivable)

To review outstanding customer invoices and their related due dates, use the[ Aged Receivable](reporting.html#accounting-reporting-aged-receivable)report. To access it, go to Accounting ‣ Reporting ‣ Aged Receivable.

#### Aged Payable[](#aged-payable)

To review outstanding vendor bills and their related due dates, use the[ Aged Payable](reporting.html#accounting-reporting-aged-payable)report. To access it, go to Accounting ‣ Reporting ‣ Aged Payable.

### Profit and Loss[](#profit-and-loss)

The[ Profit and Loss](reporting.html#accounting-reporting-profit-and-loss)statement shows details of income and expenses.

### Balance sheet[](#balance-sheet)

The[ Balance Sheet](reporting.html#accounting-reporting-balance-sheet)summarizes the company’s assets, liabilities, and equity at a specific time.

- [Invoicing processes](customer_invoices/overview.html)
- [Delivery and invoice addresses](customer_invoices/customer_addresses.html)
- [Payment terms and installment plans](customer_invoices/payment_terms.html)
- [Default terms and conditions (T&C)](customer_invoices/terms_conditions.html)
- [Cash discounts and tax reduction](customer_invoices/cash_discounts.html)
- [Credit notes and refunds](customer_invoices/credit_notes.html)
- [Cash rounding](customer_invoices/cash_rounding.html)
- [Deferred revenues](customer_invoices/deferred_revenues.html)
- [Electronic invoicing (EDI)](customer_invoices/electronic_invoicing.html)
- [Invoice sequence](customer_invoices/sequence.html)
- [Snailmail](customer_invoices/snailmail.html)
- [EPC QR codes](customer_invoices/epc_qr_code.html)
- [Incoterms](customer_invoices/incoterms.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/customer_invoices.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](customer_invoices/overview.html)|
- [previous](taxes/B2B_B2C.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Accounting and Invoicing](../accounting.html)»
- [Customer invoices]()