> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/vendor_bills/assets.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/vendor_bills/assets.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/vendor_bills/assets.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/vendor_bills/assets.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/vendor_bills/assets.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/vendor_bills/assets.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/vendor_bills/assets.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/vendor_bills/assets.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/vendor_bills/assets.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/vendor_bills/assets.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/vendor_bills/assets.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/vendor_bills/assets.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/vendor_bills/assets.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/vendor_bills/assets.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/vendor_bills/assets.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/vendor_bills/assets.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/vendor_bills/assets.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/vendor_bills/assets.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/vendor_bills/assets.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/vendor_bills/assets.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/vendor_bills/assets.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](deferred_expenses.html)|
- [previous](invoice_digitization.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Vendor bills](../vendor_bills.html)»
- [Non-current assets and fixed assets]()

# Non-current assets and fixed assets[](#non-current-assets-and-fixed-assets)

**Non-current Assets**, also known as** long-term assets**, are investments that are expected to be realized after one year. They are capitalized rather than being expensed and appear on the company’s balance sheet. Depending on their nature, they may undergo** depreciation**.

**Fixed Assets** are a type of Non-current Assets and include the properties bought for their productive aspects, such as buildings, vehicles, equipment, land, and software.

For example, let’s say we buy a car for $ 27,000. We plan to amortize it over five years, and we will sell it for $ 7,000 afterward. Using the linear, or straight-line, depreciation method, $ 4,000 are expensed each year as** depreciation expenses**. After five years, the** Accumulated Depreciation** amount reported on the balance sheet equals $ 20,000, leaving us with $ 7,000 of** Not Depreciable Value**, or Salvage value.

Odoo Accounting handles depreciation by creating all depreciation entries automatically in* draft mode*. They are then posted periodically.

Odoo supports the following** Depreciation Methods**:

- 

Straight Line

- 

 Declining

- 

 Declining Then Straight Line

 Note

 The server checks once a day if an entry must be posted. It might then take up to 24 hours before you see a change from* draft* to* posted*.

## Prerequisites[](#prerequisites)

Such transactions must be posted on an** Assets Account** rather than on the default expense account.

### Configure an Assets Account[](#configure-an-assets-account)

To configure your account in the** Chart of Accounts**, go to Accounting ‣ Configuration ‣ Chart of Accounts, click on* Create*, and fill out the form.

Note

 This account’s type must be either* Fixed Assets* or* Non-current Assets*.

### Post an expense to the right account[](#post-an-expense-to-the-right-account)

#### Select the account on a draft bill[](#select-the-account-on-a-draft-bill)

On a draft bill, select the right account for all the assets you are buying.

#### Choose a different Expense Account for specific products[](#choose-a-different-expense-account-for-specific-products)

Start editing the product, go to the* Accounting* tab, select the right** Expense Account**, and save.

Tip

 It is possible to[ automate the creation of assets entries](#assets-automation)for these products.

#### Change the account of a posted journal item[](#change-the-account-of-a-posted-journal-item)

To do so, open your Purchases Journal by going to Accounting ‣ Accounting ‣ Purchases, select the journal item you want to modify, click on the account, and select the right one.

## Assets entries[](#assets-entries)

### Create a new entry[](#create-a-new-entry)

An** Asset entry** automatically generates all journal entries in* draft mode*. They are then posted one by one at the right time.

To create a new entry, go to Accounting ‣ Accounting ‣ Assets, click on* Create*, and fill out the form.

Click on** select related purchases** to link an existing journal item to this new entry. Some fields are then automatically filled out, and the journal item is now listed under the** Related Purchase** tab.

Once done, you can click on* Compute Depreciation*(next to the* Confirm* button) to generate all the values of the** Depreciation Board**. This board shows you all the entries that Odoo will post to depreciate your asset, and at which date.

#### What does “Prorata Temporis” mean?[](#what-does-prorata-temporis-mean)

The** Prorata Temporis** feature is useful to depreciate your assets the most accurately possible.

With this feature, the first entry on the Depreciation Board is computed based on the time left between the* Prorata Date* and the* First Depreciation Date* rather than the default amount of time between depreciations.

For example, the Depreciation Board above has its first depreciation with an amount of $ 241.10 rather than $ 4,000.00. Consequently, the last entry is also lower and has an amount of $ 3758.90.

#### What are the different Depreciation Methods[](#what-are-the-different-depreciation-methods)

The** Straight Line Depreciation Method** divides the initial Depreciable Value by the number of depreciations planned. All depreciation entries have the same amount.

The** Declining Depreciation Method** multiplies the Depreciable Value by the** Declining Factor** for each entry. Each depreciation entry has a lower amount than the previous entry. The last depreciation entry doesn’t use the declining factor but instead has an amount corresponding to the balance of the depreciable value so that it reaches $0 by the end of the specified duration.

The** Declining Then Straight Line Depreciation Method** uses the Declining Method, but with a minimum Depreciation equal to the Straight Line Method. This method ensures a fast depreciation at the beginning, followed by a constant one afterward.

### Assets from the Purchases Journal[](#assets-from-the-purchases-journal)

You can create an asset entry from a specific journal item in your** Purchases Journal**.

To do so, open your Purchases Journal by going to Accounting ‣ Accounting ‣ Purchases, and select the journal item you want to record as an asset. Make sure that it is posted in the right account (see:[Change the account of a posted journal item](#journal-assets-account)).

Then, click on* Action*, select** Create Asset**, and fill out the form the same way you would do to[ create a new entry](#create-assets-entry).

## Modification of an Asset[](#modification-of-an-asset)

You can modify the values of an asset to increase or decrease its value.

To do so, open the asset you want to modify, and click on* Modify Depreciation*. Then, fill out the form with the new depreciation values and click on* Modify*.

A** decrease in value** posts a new Journal Entry for the** Value Decrease** and modifies all the future* unposted* Journal Entries listed in the Depreciation Board.

An** increase in value** requires you to fill out additional fields related to the account movements and creates a new Asset entry with the** Value Increase**. The Gross Increase Asset Entry can be accessed with a Smart Button.

## Disposal of Fixed Assets[](#disposal-of-fixed-assets)

To** sell** an asset or** dispose** of it implies that it must be removed from the Balance Sheet.

To do so, open the asset you want to dispose of, click on* Sell or Dispose*, and fill out the form.

Odoo Accounting then generates all the journal entries necessary to dispose of the asset, including the gain or loss on sale, which is based on the difference between the asset’s book value at the time of the sale and the amount it is sold for.

Note

 To record the sale of an asset, you must first post the related Customer Invoice so you can link the sale of the asset with it.

## Assets Models[](#assets-models)

You can create** Assets Models** to create your Asset entries faster. It is particularly useful if you recurrently buy the same kind of assets.

To create a model, go to Accounting ‣ Configuration ‣ Assets Models, click on* Create*, and fill out the form the same way you would do to create a new entry.

Tip

 You can also convert a* confirmed Asset entry* into a model by opening it from Accounting ‣ Accounting ‣ Assets and then, by clicking on the button* Save Model*.

### Apply an Asset Model to a new entry[](#apply-an-asset-model-to-a-new-entry)

When you create a new Asset entry, fill out the** Fixed Asset Account** with the right asset account.

New buttons with all the models linked to that account appear at the top of the form. Clicking on a model button fills out the form according to that model.

## Automate the Assets[](#automate-the-assets)

When you create or edit an account of which the type is either* Non-current Assets* or* Fixed Assets*, you can configure it to create assets for the expenses that are credited on it automatically.

You have three choices for the** Automate Assets** field:

- 

**No:**this is the default value. Nothing happens.

- 

**Create in draft:**whenever a transaction is posted on the account, a draft* Assets entry* is created, but not validated. You must first fill out the form in Accounting ‣ Accounting ‣ Assets.

- 

**Create and validate:**you must also select an Asset Model (see:[Assets Models](#assets-models)). Whenever a transaction is posted on the account, an* Assets entry* is created and immediately validated.

Tip

 You can, for example, select this account as the default** Expense Account** of a product to fully automate its purchase. (see:[Choose a different Expense Account for specific products](#product-assets-account)).

See also

- 

[ Chart of accounts](../get_started/chart_of_accounts.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/vendor_bills/assets.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](deferred_expenses.html)|
- [previous](invoice_digitization.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Vendor bills](../vendor_bills.html)»
- [Non-current assets and fixed assets]()