> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/bank/loans.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/bank/loans.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/bank/loans.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/bank/loans.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/bank/loans.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/bank/loans.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/bank/loans.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/bank/loans.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/bank/loans.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/bank/loans.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/bank/loans.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/bank/loans.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/bank/loans.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/bank/loans.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/bank/loans.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/bank/loans.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/bank/loans.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/bank/loans.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/bank/loans.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/bank/loans.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/bank/loans.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../reporting.html)|
- [previous](foreign_currency.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Bank and cash accounts](../bank.html)»
- [Loans management]()

# Loans management[](#loans-management)

Odoo’s loan management gives a comprehensive list of all loans undertaken by your company in order to maintain a holistic and forecasted view of upcoming due dates (e.g., cash forecast). Set up amortization schedules—or import them—and let Odoo automatically handle monthly interest and principal adjustments so that your financial reports are always accurate with minimal effort.

## Create a new loan[](#create-a-new-loan)

Create a new loan by going to Accounting ‣ Accounting ‣ Loans. When creating a new loan, there are three options for how to create amortization schedules:

- 

importing it from a supported file;

- 

calculating it from multiple input values (e.g., the Amount Borrowed, the Duration, etc.) using the Compute button;

- 

manually filling in the lines of the schedule.

In each case, three different fields are required for each line of the amortization schedule: the Date, the Principal, and the Interest.

The Amount Borrowed,Interest, and Duration fields will be red if the sum of the lines does not match the total of the amortization schedule lines.

## Loan entries mechanism[](#loan-entries-mechanism)

When the amount borrowed is credited to a bank account, it should be transferred to a long-term account (defined in the Loan Settings tab). Then, upon the validation of the loan, Odoo creates the necessary journal entries so that there is always a holistic and forecasted view of upcoming due dates. The entire process is completely automated with a long-term and short-term principal reclassification mechanism.

For each line of the amortization schedule, Odoo creates the following entries:
A payment entry on the same date that
- 

 debits the principal amount to the long-term account;

- 

debits the interest amount to the expense account;

- 

credits the payment amount to the short-term account: this is the amount that will be withdrawn by the bank.
A reclassification entry on the same date that
- 

 debits the sum of the principal amounts of the next 12 months to the long-term account;

- 

credits the sum of the principal amounts of the next 12 months to the short-term account.

A reversed entry of the reclassification entry on* the next day* that simply reverses the previous one.

With this mechanism, month after month, the short-term account is always up to date with the current short-term due amounts.

## Closing a loan[](#closing-a-loan)

By default, a loan will be closed whenever its last payment entry is posted. However, it can also be manually closed (e.g., because it is being paid off early) by clicking on the Close button. A wizard will appear asking from which date the loan should be closed. All draft entries after this date will be deleted too.

A loan can also be cancelled. In that case, all entries will be deleted even if they were already posted.

## Loans Analysis Report[](#loans-analysis-report)

By going to Accounting ‣ Review ‣ Loans Analysis, you can access a report with a pivot view of your ongoing loans. By default, the report shows the principal, interest, and total payment for each year for the duration of the loan.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/bank/loans.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../reporting.html)|
- [previous](foreign_currency.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Bank and cash accounts](../bank.html)»
- [Loans management]()