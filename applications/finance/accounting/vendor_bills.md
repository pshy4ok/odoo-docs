> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/vendor_bills.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/vendor_bills.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/vendor_bills.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/vendor_bills.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/vendor_bills.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/vendor_bills.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/vendor_bills.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/vendor_bills.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/vendor_bills.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/vendor_bills.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/vendor_bills.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/vendor_bills.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/vendor_bills.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/vendor_bills.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/vendor_bills.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/vendor_bills.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/vendor_bills.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/vendor_bills.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/vendor_bills.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/vendor_bills.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/vendor_bills.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](vendor_bills/invoice_digitization.html)|
- [previous](customer_invoices/incoterms.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Accounting and Invoicing](../accounting.html)»
- [Vendor bills]()

# Vendor bills[](#vendor-bills)

Vendor bills can be registered either** manually** or** automatically** in Odoo. The[ Aged Payable report](#accounting-vendor-bills-age-payable-report)provides an overview of all outstanding bills to help ensure timely payment of the correct amounts.

See also

- 

 Tutorial[ Registering a vendor bill](https://www.odoo.com/slides/slide/register-a-vendor-bill-6582)

- 

[Manage vendor bills](../../inventory_and_mrp/purchase/manage_deals/manage.html)

- 

[Credit notes and refunds](customer_invoices/credit_notes.html)

## Bill creation[](#bill-creation)

### Manually[](#manually)

To create a vendor bill manually, go to Accounting ‣ Vendors ‣ Bills and click New.

Tip

 Alternatively, it is possible to create a vendor bill from the Accounting dashboard:

- 

either click New on the Purchases journal;

- 

or click the**(vertical ellipsis)icon of the Purchases journal, then Bill under the New section.

### Automatically[](#automatically)

Vendor bills can be automatically created by sending an email to an[ email alias](vendor_bills/invoice_digitization.html#accounting-bill-digitization-email-alias)associated with the purchase journal, or by[ uploading a PDF](vendor_bills/invoice_digitization.html#accounting-bill-digitization-manual-upload).

Note

- 

 Once the bill is uploaded, the PDF document appears on the right side of the screen, making it easy to fill in the bill information.

- 

Bills can be[ digitized](vendor_bills/invoice_digitization.html)for automatic completion and[ matched with purchase orders](vendor_bills/invoice_digitization.html#accounting-bill-digitization-vendor-bills-matching-po)to replace OCR-detected data with the existing purchase order’s details.

- 

Services such as digitizing scanned or PDF vendor bills in Odoo require[ In-App Purchase (IAP)](../../essentials/in_app_purchase.html)credits.

To automatically post bills from selected vendors, go to Accounting ‣ Vendors ‣ Vendors and select the relevant vendor. In the Accounting tab, under the General section, update the Auto-post bills field with one of the following options:

- 

Always

- 

 Ask after 3 validations without edits

- 

 Never

 See also

[ Vendor bills matching with purchase orders](vendor_bills/invoice_digitization.html#accounting-bill-digitization-vendor-bills-matching-po)

## Bill completion[](#bill-completion)

Whether the bill is created manually or automatically, make sure the following fields are appropriately completed:

- 

Vendor: Odoo automatically fills in some information based on the information on the vendor’s contact record as well as previous purchase orders and bills.

- 

Bill Reference: Add the sales order reference provided by the vendor. This field is used to[ match](payments.html#accounting-payments-payments-matching)the products when they are received.

- 

Auto-Complete: Select a past bill/purchase order to complete the document automatically. The Vendor field should be completed before completing this field.

- 

Bill Date: Select the document’s issuance date.

- 

Accounting Date: Update the document’s accounting registration date if needed.

- 

Payment Reference: The Memo field automatically includes the payment reference once the payment is registered.

- 

Recipient Bank: Indicates the account number to which the payment will be made. This field is required when paying via batch payment files (such as[ NACHA](../fiscal_localizations/united_states.html#l10n-us-ach-electronic-transfers)and[ SEPA](payments/pay_sepa.html)).

- 

Due Date or Payment Terms must be specified for the bill payment.

- 

Journal: Select which journal should record the bill and in which[ currency](get_started/multi_currency.html).

In the Invoice Lines tab:

- 

To access the product catalog, click[ Catalog](../../inventory_and_mrp/inventory/warehouses_storage/inventory_management/product_catalog.html).

- 

Select the products and quantities, then click Back to Bill to return to the vendor bill; the selected catalog items will appear in the vendor bill lines.

- 

Update the Quantity,Price, and[ Taxes](taxes.html)fields if needed.

Tip

 If the bill line does not correspond to an existing product in the database, click Add a line and enter a description for the bill line without linking it to a product.

Note

 Multiple bills for the same purchase order may be issued if the vendor is on back-order and sends invoices as products are shipped or if the vendor sends partial bills or requests a deposit. In this case, multiple bills may have the same Bill Reference.

## Bill confirmation[](#bill-confirmation)

Click Confirm when the document is completed. The status changes to Posted, and a journal entry is generated based on the vendor bill information. On confirmation, Odoo assigns each vendor bill a unique number from a defined[ sequence](vendor_bills/sequence.html).

Note

 Once confirmed, a vendor bill can no longer be updated. Click Reset to draft if changes are required.

## Payment and reconciliation[](#payment-and-reconciliation)

To register a payment, click on Pay. In the Pay window, select the Journal, the Payment Method, the Amount, and the Currency.

When the Amount paid is less than the total remaining amount on the vendor bill, the payment is[ partial](payments.html#accounting-payments-partial-payment), and the Payment Difference field displays the outstanding balance.

The Memo field is filled automatically if the Payment Reference has been set correctly on the vendor bill. If the field is empty, select the vendor invoice number as a reference.

Then click Create payment. An In Payment/Partial banner appears on the bill until it is[ reconciled](bank/reconciliation.html)and its status updates to Paid.

See also

- 

[ Payments](payments.html)

- 

[Bank reconciliation](bank/reconciliation.html)

## Aged payable report[](#aged-payable-report)

For an overview of the open vendor bills and their due dates, go to Accounting ‣ Reporting ‣ Aged payable.

Click the**(right arrow)icon next to a vendor to view the details of all their outstanding bills, including the due dates and amounts.

Note

 Click PDF or XLSX to generate a PDF or XLSX file, respectively.

- [Document digitization](vendor_bills/invoice_digitization.html)
- [Non-current assets and fixed assets](vendor_bills/assets.html)
- [Deferred expenses](vendor_bills/deferred_expenses.html)
- [Vendor bill sequence](vendor_bills/sequence.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/vendor_bills.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](vendor_bills/invoice_digitization.html)|
- [previous](customer_invoices/incoterms.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Accounting and Invoicing](../accounting.html)»
- [Vendor bills]()