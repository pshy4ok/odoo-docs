> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/switzerland.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/switzerland.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/switzerland.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/switzerland.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/switzerland.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/switzerland.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/switzerland.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/switzerland.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/switzerland.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/switzerland.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/switzerland.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/switzerland.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/switzerland.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/switzerland.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/switzerland.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/switzerland.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/switzerland.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/switzerland.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/switzerland.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/switzerland.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/switzerland.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](thailand.html)|
- [previous](spain.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Switzerland]()

# Switzerland[](#switzerland)

## ISR (In-payment Slip with Reference number)[](#isr-in-payment-slip-with-reference-number)

The ISRs are payment slips used in Switzerland. You can print them directly from Odoo. On the customer invoices, there is a new button called* Print ISR*.

Tip

 The button* Print ISR* only appears there is well a bank account defined on the invoice. You can use CH6309000000250097798 as bank account number and 010391391 as CHF ISR reference.

Then you open a pdf with the ISR.

There exists two layouts for ISR: one with, and one without the bank coordinates. To choose which one to use, there is an option to print the bank information on the ISR. To activate it, go in Accounting ‣ Configuration ‣ Settings ‣ Customer Invoices and enable** Print bank on ISR**:

### ISR reference on invoices[](#isr-reference-on-invoices)

To ease the reconciliation process, you can add your ISR reference as** Payment Reference** on your invoices.

To do so, you need to configure the Journal you usually use to issue invoices. Go to Accounting ‣ Configuration ‣ Journals, open the Journal you want to modify (By default, the Journal is named* Customer Invoices*), click en* Edit*, and open the* Advanced Settings* tab. In the** Communication Standard** field, select* Switzerland*, and click on* Save*.

## Currency Rate Live Update[](#currency-rate-live-update)

You can update automatically your currencies rates based on the Federal Tax Administration from Switzerland. For this, go in Accounting ‣ Settings, activate the multi-currencies setting and choose the service you want.

## Updated VAT for January 2018[](#updated-vat-for-january-2018)

Starting from the 1st January 2018, new reduced VAT rates will be applied in Switzerland. The normal 8.0% rate will switch to 7.7% and the specific rate for the hotel sector will switch from 3.8% to 3.7%.

### How to update your taxes in Odoo Enterprise (Odoo Online or On-premise)?[](#how-to-update-your-taxes-in-odoo-enterprise-odoo-online-or-on-premise)

If you have the V11.1 version, all the work is already been done, you don’t have to do anything.

If you have started on an earlier version, you first have to update the module “Switzerland - Accounting Reports”. For this, you go in Apps ‣ remove the filter “Apps” ‣ search for “Switzerland - Accounting Reports” ‣ open the module ‣ click on “upgrade”.

Once it has been done, you can work on creating new taxes for the updated rates.

Tip

** Do not suppress or modify the existing taxes**(8.0% and 3.8%). You want to keep them since you may have to use both rates for a short period of time. Instead, remember to archive them once you have encoded all your 2017 transactions.

The creation of such taxes should be done in the following manner:

- 

**Purchase taxes**: copy the origin tax, change its name, label on invoice, rate and tax group (effective from v10 only)

- 

**Sale taxes**: copy the origin tax, change its name, label on invoice, rate and tax group (effective from v10 only). Since the vat report now shows the details for old and new rates, you should also set the tags accordingly to

  - 

 For 7.7% taxes: Switzerland VAT Form: grid 302 base, Switzerland VAT Form: grid 302 tax

  - 

 For 3.7% taxes: Switzerland VAT Form: grid 342 base, Switzerland VAT Form: grid 342 tax

 You’ll find below, as examples, the correct configuration for all taxes included in Odoo by default
 | 

** Tax Name**
 | 

** Rate**
 | 

** Label on Invoice**
 | 

** Tax Group (effective from V10)**
 | 

**Tax Scope**
 | 

** Tag**
 | 

 TVA 7.7% sur achat B&S (TN)
 | 

7.7%
 | 

7.7% achat
 | 

 TVA 7.7%
 | 

Purchases
 | 

 Switzerland VAT Form: grid 400
 | 

 TVA 7.7% sur achat B&S (Incl. TN)
 | 

7.7%
 | 

7.7% achat Incl.
 | 

TVA 7.7%
 | 

Purchases
 | 

 Switzerland VAT Form: grid 400
 | 

 TVA 7.7% sur invest. et autres ch. (TN)
 | 

7.7%
 | 

7.7% invest.
 | 

TVA 7.7%
 | 

Purchases
 | 

 Switzerland VAT Form: grid 405
 | 

 TVA 7.7% sur invest. et autres ch. (Incl. TN)
 | 

7.7%
 | 

7.7% invest. Incl.
 | 

TVA 7.7%
 | 

Purchases
 | 

 Switzerland VAT Form: grid 405
 | 

 TVA 3.7% sur achat B&S (TS)
 | 

3.7%
 | 

3.7% achat
 | 

 TVA 3.7%
 | 

Purchases
 | 

 Switzerland VAT Form: grid 400
 | 

 TVA 3.7% sur achat B&S (Incl. TS)
 | 

3.7%
 | 

3.7% achat Incl.
 | 

TVA 3.7%
 | 

Purchases
 | 

 Switzerland VAT Form: grid 400
 | 

 TVA 3.7% sur invest. et autres ch. (TS)
 | 

3.7%
 | 

3.7% invest
 | 

 TVA 3.7%
 | 

Purchases
 | 

 Switzerland VAT Form: grid 405
 | 

 TVA 3.7% sur invest. et autres ch. (Incl. TS)
 | 

3.7%
 | 

3.7% invest Incl.
 | 

TVA 3.7%
 | 

Purchases
 | 

 Switzerland VAT Form: grid 405
 | 

 TVA due a 7.7% (TN)
 | 

7.7%
 | 

7.7%
 | 

TVA 7.7%
 | 

Sales
 | 

 Switzerland VAT Form: grid 302 base, Switzerland VAT Form: grid 302 tax
 | 

 TVA due à 7.7% (Incl. TN)
 | 

7.7%
 | 

7.7% Incl.
 | 

TVA 7.7%
 | 

Sales
 | 

 Switzerland VAT Form: grid 302 base, Switzerland VAT Form: grid 302 tax
 | 

 TVA due à 3.7% (TS)
 | 

3.7%
 | 

3.7%
 | 

TVA 3.7%
 | 

Sales
 | 

 Switzerland VAT Form: grid 342 base, Switzerland VAT Form: grid 342 tax
 | 

 TVA due a 3.7% (Incl. TS)
 | 

3.7%
 | 

3.7% Incl.
 | 

TVA 3.7%
 | 

Sales
 | 

 Switzerland VAT Form: grid 342 base, Switzerland VAT Form: grid 342 tax

 If you have questions or remarks, please contact our support using odoo.com/help.

Tip

 Don’t forget to update your fiscal positions. If you have a version 11.1 (or higher), there is nothing to do. Otherwise, you will also have to update your fiscal positions accordingly.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/switzerland.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](thailand.html)|
- [previous](spain.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Switzerland]()