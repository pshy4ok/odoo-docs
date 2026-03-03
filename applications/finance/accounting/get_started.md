> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/get_started.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/get_started.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/get_started.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/get_started.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/get_started.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/get_started.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/get_started.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/get_started.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/get_started.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/get_started.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/get_started.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/get_started.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/get_started.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/get_started.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/get_started.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/get_started.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/get_started.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/get_started.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/get_started.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/get_started.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/get_started.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](get_started/cheat_sheet.html)|
- [previous](../accounting.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Accounting and Invoicing](../accounting.html)»
- [Get started]()

# Get started[](#get-started)

When you first open your Odoo Accounting app, the Accounting Dashboard welcomes you with a step-by-step onboarding banner, a wizard that helps you get started. This onboarding banner is displayed until you choose to close it.

The settings visible in the onboarding banner can still be modified later by going to Accounting ‣ Configuration ‣ Settings.

Note

 Odoo Accounting automatically installs the appropriate** Fiscal Localization Package** for your company, according to the country selected at the creation of the database. This way, the right accounts, reports, and taxes are ready-to-go.[Click here](../fiscal_localizations.html#fiscal-localizations-packages)for more information about Fiscal Localization Packages.

## Accounting onboarding banner[](#accounting-onboarding-banner)

The step-by-step Accounting onboarding banner is composed of four steps:

- 

[Accounting Periods](#accounting-setup-periods)

- 

[Bank Account](#accounting-setup-bank)

- 

[Taxes](#accounting-setup-taxes)

- 

[Chart of Accounts](#accounting-setup-chart)

### Accounting Periods[](#accounting-periods)

Define the** Fiscal Years**’ opening and closing dates, which are used to generate reports automatically, and set your** Tax Return Periodicity**, along with a reminder to never miss a tax return deadline.

By default, the opening date is set on the 1st of January and the closing date on the 31st of December, as this is the most common use.

Note

 You can also change these settings by going to Accounting ‣ Configuration ‣ Settings ‣ Fiscal Periods and updating the values.

### Bank Account[](#bank-account)

Connect your bank account to your database and have your bank statements synced automatically. To do so, find your bank in the list, click Connect, and follow the instructions on-screen.

Note

[ Click here](bank/bank_synchronization.html)for more information about this feature.

If your Bank Institution can’t be synchronized automatically, or if you prefer not to sync it with your database, you can also configure your bank account manually by typing its name, clicking Create your Bank Account, and filling out the form.

- 

Name: the bank account’s name, as displayed in Odoo.

- 

Account Number: your bank account number (IBAN in Europe).

- 

Bank: click Create and edit to configure the bank’s details. Add the bank institution’s Name and its Identifier Code(BIC or SWIFT).

- 

Code: this code is your Journal’s Short Code, as displayed in Odoo. By default, Odoo creates a new Journal with this short code.

- 

Journal: This field is displayed if you have an existing bank journal that is not linked yet to a bank account. If so, then select the Journal you want to use to record the financial transactions linked to this bank account or create a new one by clicking Create and Edit.

Note

- 

 You can add as many bank accounts as needed with this tool by going to Accounting ‣ Configuration ‣ Add a Bank Account.

- 

[Click here](bank.html)for more information about Bank Accounts.

### Taxes[](#taxes)

This menu allows you to create new taxes, (de)activate, or modify existing taxes. Depending on the[ localization package](../fiscal_localizations.html)installed on your database, taxes required for your country are already configured.

Note

[ Click here](taxes.html)for more information about taxes.

### Chart of Accounts[](#chart-of-accounts)

With this menu, you can add accounts to your** Chart of Accounts** and indicate their initial opening balances.

Basic settings are displayed on this page to help you review your Chart of Accounts. To access all the settings of an account, click on the Setup button at the end of the line.

Note

[ Click here](get_started/chart_of_accounts.html)for more information on how to configure your Chart of Accounts.

## Invoicing onboarding banner[](#invoicing-onboarding-banner)

There is another step-by-step onboarding banner that helps you take advantage of your Odoo Invoicing and Accounting apps. The Invoicing onboarding banner is the one that welcomes you if you use the Invoicing app rather than the Accounting app.

If you have Odoo Accounting installed on your database, you can reach it by going to Accounting ‣ Customers ‣ Invoices.

The Invoicing onboarding banner consists of four main steps:

- 

[Company Data](#invoicing-setup-company)

- 

[Documents Layout](#invoicing-setup-layout)

- 

[Create Invoice](#invoicing-setup-invoice)

- 

[Online Payments](#invoicing-setup-payments)

### Company Data[](#company-data)

Add your company’s details, such as the name, address, logo, website, phone number, email address, and Tax ID or VAT number. These details are then displayed on your documents, such as invoices.

Note

 You can also change the company’s details by going to Settings ‣ General Settings, scrolling down to the Companies section, and Update Info.

### Documents Layout[](#documents-layout)

Customize the[ default invoice layout](../../studio/pdf_reports.html#studio-pdf-reports-default-layout).

Note

 You can also change the invoice layout by going to Settings ‣ General Settings, scrolling down to the Companies section, and clicking Configure Document Layout.

### Create Invoice[](#create-invoice)

Create your first invoice.

Tip

 Add your** bank account number** and a link to your** General Terms & Condition** in the footer. This way, your contacts can find the full content of your GT&C online without having to print them on the invoices you issue.

### Online Payments[](#online-payments)

Get started with Stripe and enable secure integrated credit and debit card payments within Odoo.

Tip

 To use other payment providers, go to Invoicing –> Configuration –> Payment Providers and[ enable the desired providers](../payment_providers.html).

See also

- 

[ Bank and cash accounts](bank.html)

- 

[Chart of accounts](get_started/chart_of_accounts.html)

- 

[Consolidation](get_started/consolidation.html)

- 

[Bank synchronization](bank/bank_synchronization.html)

- 

[Fiscal localizations](../fiscal_localizations.html)

- 

[Odoo Tutorials: Accounting and Invoicing - Getting started [video]](https://www.odoo.com/slides/slide/getting-started-7063)

- [Accounting cheat sheet](get_started/cheat_sheet.html)
- [Chart of accounts](get_started/chart_of_accounts.html)
- [Consolidation](get_started/consolidation.html)
- [Journals](get_started/journals.html)
- [Multi-currency system](get_started/multi_currency.html)
- [Average price on returned goods](get_started/avg_price_valuation.html)
- [Tax units](get_started/tax_units.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/get_started.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](get_started/cheat_sheet.html)|
- [previous](../accounting.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Accounting and Invoicing](../accounting.html)»
- [Get started]()