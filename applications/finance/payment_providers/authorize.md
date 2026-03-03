> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/authorize.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/authorize.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/authorize.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/authorize.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/authorize.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/authorize.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/authorize.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/authorize.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/authorize.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/authorize.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/authorize.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/authorize.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/authorize.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/authorize.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/authorize.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/authorize.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/authorize.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/authorize.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/authorize.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/authorize.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/authorize.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](buckaroo.html)|
- [previous](asiapay.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Authorize.Net]()

# Authorize.Net[](#authorize-net)

[Authorize.Net](https://www.authorize.net)is a United States-based online payment solution provider, allowing businesses to accept** credit cards**.

## Configuration[](#configuration)

See also

- 

[ Enabling a payment provider](../payment_providers.html#payment-providers-add-new)

### Credentials tab[](#credentials-tab)

Odoo needs your** API Credentials & Keys** to connect with your Authorize.Net account, which comprise:

- 

**API Login ID**: The ID solely used to identify the account with Authorize.Net.

- 

**API Transaction Key**

- 

** API Signature Key**

- 

** API Client Key**

 To retrieve them, log into your Authorize.Net account, go to Account ‣ Settings ‣ Security Settings ‣ API Credentials & Keys, generate your** Transaction Key** and** Signature Key**, and paste them on the related fields in Odoo. Then, click on** Generate Client Key**.

Important

 To test Authorize.Net with a* sandbox* account, change the State to Test Mode. We recommend doing this on a test Odoo database, rather than on your main database.

If you use the Test Mode with a regular account, it results in the following error:*The merchant login ID or password is invalid or the account is inactive*.

### Configuration tab[](#configuration-tab)

#### Place a hold on a card[](#place-a-hold-on-a-card)

With Authorize.Net, you can enable the[ manual capture](../payment_providers.html#payment-providers-manual-capture). If enabled, the funds are reserved for 30 days on the customer’s card, but not charged yet.

Warning

 After** 30 days**, the transaction is** voided automatically** by Authorize.Net.

See also

- 

[ Online payments](../payment_providers.html)

## ACH payments (USA only)[](#ach-payments-usa-only)

ACH is an electronic funds transfer system used between bank accounts in the United States.

### Configuration[](#id2)

To give customers the possibility to pay using ACH,[sign up for Authorize.Net eCheck’s service](https://www.authorize.net/payments/echeck.html). Once eCheck is activated, duplicate the previously configured Authorize.Net payment provider on Odoo by going to Accounting ‣ Configuration ‣ Payment Providers ‣ Authorize.net. Then, click the cog icon (⛭) and select Duplicate. Change the provider’s name to differentiate both versions (e.g.,`Authorize.net-Banks`).

When ready, change the provider’s State to Enabled for a regular account or Test Mode for a sandbox account.

## Import an Authorize.Net statement[](#import-an-authorize-net-statement)

### Export from Authorize.Net[](#export-from-authorize-net)

Template

[` Download the Excel import template.`](../../../_downloads/c61874efc4dd43ccc23268a2a42abe08/authorize-net-magic-sheet.xlsx)

- 

Log in to Authorize.Net.

- 

Go to Account ‣ Statements ‣ eCheck.Net Settlement Statement.

- 

Define an export range using an* opening* and* closing* batch settlement. All transactions within the two batch settlements will be exported to Odoo.

- 

Select all transactions within the desired range, copy them, and paste them into the Report 1 Download sheet of the[ Excel import template](#authorize-import-template).

Example

 In this case, the first batch (01/01/2021) of the year belongs to the settlement of 12/31/2020, so the** opening** settlement is from 12/31/2020.

Once the data is in the Report 1 Download sheet:

- 

Go to the Transaction Search tab on Authorize.Net.

- 

Under the Settlement Date section, select the previously used range of batch settlement dates in the From:and To:fields and click Search.

- 

When the list has been generated, click Download to File.

- 

In the pop-up window, select Expanded Fields with CAVV Response/Comma Separated, enable Include Column Headings, and click Submit.

- 

Open the text file, select All, copy the data, and paste it into the Report 2 Download sheet of the[ Excel import template](#authorize-import-template).

- 

Transit lines are automatically filled in and updated in the transit for report 1 and transit for report 2 sheets of the[ Excel import template](#authorize-import-template). Make sure all entries are present, and** if not**, copy the formula from previously filled-in lines of the transit for report 1 or 2 sheets and paste it into the empty lines.

Important

 To get the correct closing balance,**do not remove** any line from the Excel sheets.

### Import into Odoo[](#import-into-odoo)

To import the data into Odoo:

- 

Open the[ Excel import template](#authorize-import-template).

- 

Copy the data from the transit for report 2 sheet and use* paste special* to only paste the values in the Odoo Import to CSV sheet.

- 

Look for* blue* cells in the Odoo Import to CSV sheet. These are chargeback entries without any reference number. As they cannot be imported as such, go to Authorize.Net ‣ Account ‣ Statements ‣ eCheck.Net Settlement Statement.

- 

Look for Charge Transaction/Chargeback, and click it.

- 

Copy the invoice description, paste it into the Label cell of the Odoo Import to CSV sheet, and add` Chargeback/`before the description.

- 

If there are multiple invoices, add a line into the[ Excel import template](#authorize-import-template)for each invoice and copy/paste the description into each respective Label line.

Note

 For** combined chargeback/returns** in the payouts, create a new line in the[ Excel import template](#authorize-import-template)for each invoice.

Example

- 

 Next, delete* zero transaction* and* void transaction* line items, and change the format of the Amount column in the Odoo Import to CSV sheet to* Number*.

- 

Go back to eCheck.Net Settlement Statement ‣ Search for a Transaction and search again for the previously used batch settlements dates.

- 

Verify that the batch settlement dates on eCheck.Net match the related payments’ dates found in the Date column of the Odoo Import to CSV.

- 

If it does not match, replace the date with the one from eCheck.Net. Sort the column by* date*, and make sure the format is` MM/DD/YYYY`.

- 

Copy the data - column headings included - from the Odoo Import to CSV sheet, paste it into a new Excel file, and save it using the CSV format.

- 

Open the Accounting app, go to Configuration ‣ Journals, tick the Authorize.Net box, and click Favorites ‣ Import records ‣ Load file. Select the CSV file and upload it into Odoo.

Tip

 List of[ eCheck.Net return codes](https://support.authorize.net/knowledgebase/Knowledgearticle/?code=000001293)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/authorize.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](buckaroo.html)|
- [previous](asiapay.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Authorize.Net]()