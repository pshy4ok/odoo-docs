> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/malaysia.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/malaysia.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/malaysia.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/malaysia.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/malaysia.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/malaysia.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/malaysia.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/malaysia.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/malaysia.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/malaysia.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/malaysia.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/malaysia.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/malaysia.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/malaysia.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/malaysia.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/malaysia.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/malaysia.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/malaysia.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/malaysia.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/malaysia.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/malaysia.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](mexico.html)|
- [previous](luxembourg.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Malaysia]()

# Malaysia[](#malaysia)

## Configuration[](#configuration)

### Modules installation[](#modules-installation)

[Install](../../general/apps_modules.html#general-install)the following modules to get all the features of the Malaysian localization:
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 Malaysia - Accounting
 | 

` l10n_my`
 | 

 This module includes the default[ fiscal localization package](../fiscal_localizations.html#fiscal-localizations-packages).
 | 

Malaysia - Accounting Reports
 | 

` l10n_my_reports`
 | 

 This module includes the accounting reports for Malaysia.
 | 

Malaysia - UBL PINT
 | 

` l10n_my_ubl_pint`
 | 

 This module includes the features required to export invoices in PINT format.
 | 

Malaysia - E-invoicing
 | 

` l10n_my_edi`
 | 

 This module includes the features required for integration with MyInvois under IRBM.
 | 

Malaysia - E-invoicing (POS)
 | 

`l10n_my_edi_pos`
 | 

 This module includes the features required to send invoices and consolidated invoices to the MyInvois system when using the POS app.

### Company information[](#company-information)

To configure your company information, go to the Contacts app, search for your company, and select it. Then configure the following fields:

- 

Name

- 

 Address, including the City,State,Zip Code, and Country.

  - 

In the Street field, enter the street name, number, and any additional address information.

  - 

In the Street 2 field, enter the neighborhood.

- 

Tax ID: Tax identification number

- 

 SST: Malaysian Sales and Service Tax Number, if applicable

- 

 TTx: Malaysian Tourism Tax Number, if applicable

- 

 Phone

##  Sales and Service Tax (SST)[](#sales-and-service-tax-sst)

The** Sales and Service Tax (SST)**is a single-stage tax regime in Malaysia. Default taxes are created automatically when the Malaysia - Accounting(`l10n_my`) and Malaysia - Accounting Reports(`l10n_my_reports`) modules are[ installed](../../general/apps_modules.html#general-install). These[ taxes](#malaysia-sst-taxes)are used to generate the[ tax report](#malaysia-sst-tax-reports).

### Taxes[](#taxes)

The following categories of[ taxes](../accounting/taxes.html)are installed and linked to the relevant account:

- 

Sales and Purchase Goods: 5% and 10%

- 

Sales and Purchase Services: 6% and 8%

- 

Exempt: Sales exempted from tax (e.g., export or specific schedules)

- 

Not Applicable: 0% NA

 Note

- 

** Sales and Purchase Services** taxes can be configured for[ Cash Basis](../accounting/taxes/cash_basis.html).

- 

**0% NA** is applied to transactions where tax is not applicable (out of scope), distinct from legally exempted transactions, but for which an e-invoice is still required.

### Product[](#product)

The[ SST-02 report (Section B1)](#malaysia-sst-tax-reports)uses the Malaysian Tariff or Service Code to group transactions. Ensure to configure products correctly:

- 

For Goods: In the General Information tab, enter the relevant HS code in the Malaysian Customs Tariff Code field.

- 

For Services: In the General Information tab, enter the code corresponding to the service type in the Malaysian Service Type Code field.

### Tax reports[](#tax-reports)

The following tax reports are available under Malaysia localization:

- 

SST-02 (B1);

- 

SST-02 (B2, C, D, E);

- 

SST-02A.

To access them, navigate to Accounting ‣ Reporting ‣ Tax Report.

## E-invoicing integration with MyInvois[](#e-invoicing-integration-with-myinvois)

The MyInvois portal is a platform provided by the IRBM that facilitates the implementation of e-invoices for Malaysian taxpayers. Odoo supports integration with MyInvois to submit the invoices generated in Odoo.

Note

- 

 The Malaysia - E-invoicing module(`l10n_my_edi`) must be installed to submit invoices to MyInvois.

- 

Each company in the database requires an individual connection to the MyInvois portal using its own TIN.

### Set-up[](#set-up)

#### MyInvois registration[](#myinvois-registration)

To send electronic invoices to MyInvois, you first need to register and log in to the MyInvois portal to grant Odoo the** right to invoice** as an intermediary for your company.

Note

 If this is the first time you log into the MyInvois portal, click User Manual on[ MyTax](https://mytax.hasil.gov.my)to learn more about the registration process. Both the** pre-production**(testing environment to try the functions before using the actual (production) environment) and** production**(actual environment to submit e-invoices with accurate information) environments are supported.

- 

Log into[ MyTax](https://mytax.hasil.gov.my). Choose the ID Type and the corresponding identification number used to register for the digital certificate.

- 

From the dashboard, click the**(angle-down)icon in the top-right corner and select View Taxpayer Profile.

- 

In the Representatives section, click Add Intermediary in the top-right corner.

- 

Add` ODOO S.A.`as an intermediary using the following information:

  - 

TIN:`C57800417080`

  - 

 BRN:`BE0477472701`

  - 

 Name:

    - 

Production:`ODOO S.A.`

    - 

Pre-production:`OXXX_XXXXA.`

- 

Grant the following permissions by clicking the**(toggle-on)icon:

  - 

Representation From

  - 

 Document - Submit

  - 

 Document - Cancel

  - 

 Document - Request Rejection

 Note

  - 

 Access can be revoked in the future if needed.

  - 

Odoo, as an intermediary, does not store invoices sent on behalf of the client on the proxy server.

- 

Click Save. The status for` ODOO S.A.`is then Active.

#### Configuration in Odoo[](#configuration-in-odoo)

##### Company[](#company)

Open the Settings app, navigate to the Companies section, and click Update Info. Make sure the Tax ID is entered and complete the following fields in the E-invoicing section:

- 

Identification: Select the ID Type and enter the associated Identification number used to register for the digital certificate.

- 

Ind. Classification: Input the 5-digit numeric code that represents the nature and activity of the business.

##### Electronic invoicing[](#electronic-invoicing)

Go to Accounting ‣ Configuration ‣ Settings. In the Malaysian Electronic Invoicing section, select the relevant MyInvois mode based on the environment used for the company’s MyInvois registration.

Make sure to allow Odoo to process e-invoices by checking the box, then click Register.

Note

 To change the TIN reference, click Unregister, change the company’s information and make sure the number registered on MyInvois matches, then Register again.

Important

 For taxpayers with a TIN starting with “IG” and a ROB number, combine the TIN and ROB in the** TIN:ROB** format for the Tax ID field.

To register, go to Accounting ‣ Configuration ‣ Settings, and in the Malaysian Electronic Invoicing section, click Register. Once the registration is complete, the**:ROB** can be removed from the Tax ID.

Additionally, remember to log into[ MyTax account](https://mytax.hasil.gov.my/)and set the Type of Role as Business Owner.

##### Contacts[](#contacts)

Access the contact’s form and fill in the following fields:

- 

Country

- 

 State

- 

 Phone

- 

 Tax ID

- 

 Identification: the ID Type and the corresponding Identification number of the contact registered on MyTax.

Note

 For specific use cases—such as transactions with buyers without a TIN or foreign customers—refer to the list of general TINs provided in the** Appendix** of the[ e-Invoice Specific Guideline](https://www.hasil.gov.my/en/e-invoice/reference-for-the-implementation-of-e-invoice/guidelines/).

##### Products[](#products)

All products to be included in e-invoices require a Malaysian classification code. To add it, access the Product form and in the General Information tab, fill in the Malaysian classification code field.

##### Malaysian tax type[](#malaysian-tax-type)

To configure a tax’s Malaysian Tax Type field, go to Accounting ‣ Configuration ‣ Accounting ‣ Taxes and open the relevant tax in the Taxes list view.

When an invoice or bill includes a tax with the Malaysian Tax Type set to** Tax Exempt**, a Tax Exemption Reason must be specified in the MyInvois tab before the document is sent.

### Workflow[](#workflow)

#### Send invoices to MyInvois[](#send-invoices-to-myinvois)

Invoices can be sent to MyInvois once they have been confirmed. To do so, click Send to MyInvois.

Note

 For invoices in foreign currencies, the exchange rate applied to the invoice is sent to MyInvois.

#### Send bills to MyInvois[](#send-bills-to-myinvois)

Sending a bill to MyInvois is necessary when issuing an e-Invoice on behalf of a supplier. Once a bill is confirmed, click Send To MyInvois.

Note

- 

 In[ MyInvois](https://preprod.myinvois.hasil.gov.my/content), these vendor bills are categorized as Self-billed Invoice.

- 

If a Bill Reference field is empty, Odoo’s vendor bill number is used as the MyInvois number. If a reference is entered in the Bill Reference field, that reference is used instead.

##### MyInvois status[](#myinvois-status)

The current MyInvois status of an invoice or bill is shown in the MyInvois State field within the MyInvois tab.

- 

Validation in Progress: the validation is being processed by MyInvois. A blue Processing banner is also displayed.

- 

Valid: it is validated by MyInvois. The Submission UID,MyInvois and Validation Time are automatically updated with information from MyInvois.

Note

 Odoo[ automatically checks and updates](../../sales/subscriptions/scheduled_actions.html)the status every hour. To update it manually at any time, click Update MyInvois Status.

#### Invoice cancellation[](#invoice-cancellation)

Sent invoices can be canceled within 72 hours from Validation time. In this case, open the invoice and click Request Cancel. In the Cancel document window, include the cancellation Reason, then click Update Invoice. The MyInvois State is updated to cancelled.

#### Send credit notes to MyInvois[](#send-credit-notes-to-myinvois)

Before sending a credit note, the original invoice must be successfully submitted to MyInvois. Otherwise, the credit note’s MyInvois State is updated to Invalid.

While Odoo uses a single credit note document, MyInvois categorizes these into two types:credit note and refund note, depending on how they are reconciled.

- 

MyInvois Credit Note: This is created when an Odoo credit note is reconciled with the original invoice.

- 

MyInvois Refund Note: This is created when an Odoo credit note is reconciled with a full payment instead of the original invoice.

Note

 If a credit note is reconciled with only a partial payment before being sent, it is still categorized as a credit note in MyInvois.

Tip
 To issue both a credit note and a refund note for the same original invoice:
- 

Create two separate credit notes in Odoo from the original invoice.

- 

For a MyInvois Refund Note: Register a payment before sending it.

- 

For a MyInvois Credit Note: Do not register a payment before sending it.

Note

 The same logic applies to credit notes created from bills: if reconciled with a full payment, the credit note becomes a Self-billed Refund Note; otherwise, it becomes a Self-billed Credit Note.

#### Send debit notes to MyInvois[](#send-debit-notes-to-myinvois)

[Issue a debit note from an existing bill or invoice](../accounting/customer_invoices/credit_notes.html#accounting-credit-notes-issue-debit-note)and click Send To MyInvois. In MyInvois, it appears then as a Debit Note if issued from an invoice or a Self-billed Debit Note from a vendor bill.

### POS workflow[](#pos-workflow)

Two workflows are available to issue e-invoices in[ Point of Sale](../../sales/point_of_sale.html):

- 

[Individual e-invoice](#malaysia-myinvois-pos-workflow-submit): Issue an e-invoice immediately for a specific order using the customer’s details.

- 

[Consolidated e-invoice](#malaysia-myinvois-pos-workflow-consolidated): Create orders as usual, then aggregate them periodically into a single consolidated e-invoice.

#### Individual e-invoice[](#individual-e-invoice)

To issue an individual e-invoice and send it to MyInvois,[create an invoice](../../sales/point_of_sale/use/pos_invoices.html), and ensure the selected customer has a valid TIN or** Identification Number**.

Note

 If the QR code does not appear on the invoice, the MyInvois validation is still in progress. Odoo automatically retrieves the status in the background. Simply reopen the invoice later to retrieve the validated version with the QR code.

#### Consolidated e-invoice[](#consolidated-e-invoice)

Orders that are not e-invoiced individually can be aggregated into a consolidated e-invoice.

- 

Navigate to Point of Sale ‣ Orders ‣ Consolidated Invoice.

- 

Click Consolidate Orders and set the Date From and Date To.

- 

Click Submit to MyInvois.

Odoo automatically fetches all eligible POS orders within that timeframe that have not been individually[ invoiced](#malaysia-myinvois-pos-workflow-submit)nor[ refunded](#malaysia-myinvois-pos-workflow-refund).

Note

 Orders belonging to an[ open POS register](../../sales/point_of_sale/use.html#pos-use-open-register)are not included in the consolidation.[Close the register](../../sales/point_of_sale/use.html#pos-use-register-close)to include them.

To submit the consolidation, click Submit to MyInvois on the form view. For multiple records, click Consolidated Invoices to go back to the list view, and select the relevant consolidated invoices. Then, click Submit to MyInvois. Consolidated e-invoices are issued to the pre-configured General Public contact.

#### Refunds[](#refunds)

To refund a customer,[process a return](../../sales/point_of_sale/use.html#pos-use-refund).

Refunds for orders e-invoiced individually or via consolidation must be issued as e-invoices (Refund Notes). To do so, click Invoice before processing the refund.

### Access invoices via QR code[](#access-invoices-via-qr-code)

When a document is successfully submitted to MyInvois, a QR code is added to its PDF version. Scanning this code links directly to the validated document in MyInvois.

To download the PDF from an invoice or bill:

- 

Click the**(gear)icon

- 

 Select Download

- 

 Choose either PDF or PDF without Payment

##  Employment Hero payroll[](#employment-hero-payroll)

If your business is already up and running with[ Employment Hero](../../hr/payroll/payroll_localizations/employment_hero.html), you can use our connector as an alternative payroll solution.

Important

 To[ configure the Employment Hero API](../../hr/payroll/payroll_localizations/employment_hero.html#employment-hero-configuration)for** Malaysia**, use the following value as Payroll URL:`https://apimy.yourpayroll.io/`.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/malaysia.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](mexico.html)|
- [previous](luxembourg.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Malaysia]()