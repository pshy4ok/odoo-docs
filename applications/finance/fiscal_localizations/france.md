> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/france.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/france.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/france.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/france.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/france.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/france.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/france.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/france.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/france.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/france.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/france.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/france.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/france.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/france.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/france.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/france.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/france.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/france.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/france.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/france.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/france.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](germany.html)|
- [previous](egypt.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [France]()

# France[](#france)

## Modules[](#modules)

The following modules related to the French localization are available:
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 France - Accounting
 | 

` l10n_fr_account`
 | 

 French[ fiscal localization package](../fiscal_localizations.html#fiscal-localizations-packages)that applies only to companies based in mainland France and doesn’t include DOM-TOMs.
 | 

France - Accounting Reports
 | 

` l10n_fr_reports`
 | 

 Export of the French VAT report, which can be sent to the DGFiP, an OGA, or a professional accountant.
 | 

France - Payroll with Accounting
 | 

` l10n_fr_hr_payroll_account`
 | 

 Includes the necessary accounting data for the French payroll rules.
 | 

France - Factur-X integration with Chorus Pro
 | 

` l10n_fr_facturx_chorus_pro`
 | 

 Adds fields needed for[ submitting invoices to Chorus Pro](#localizations-france-e-invoicing).
 | 

France - FEC Import
 | 

` l10n_fr_fec_import`
 | 

 Import of standard FEC files, useful for importing accounting history.
 | 

France - VAT Anti-Fraud Certification for Point of Sale (CGI 286 I-3 bis)
 | 

`l10n_fr_pos_cert`
 | 

[ Point of Sale VAT anti-fraud certification](#localizations-france-vat-anti-fraud-certification)

Note

 The localization’s core modules are installed automatically with the localization. The rest can be manually[ installed](../../general/apps_modules.html).

## Localization overview[](#localization-overview)

The French localization package ensures compliance with French fiscal and accounting regulations. It includes tools for managing taxes, fiscal positions, reporting, and a predefined chart of accounts tailored to France’s standards.

The French localization package provides the following key features to ensure compliance with local fiscal and accounting regulations:

- 

[Chart of accounts](../accounting/get_started/chart_of_accounts.html): a predefined structure tailored to French accounting standards

- 

[ Fiscal positions (tax and account mapping)](../accounting/taxes/fiscal_positions.html): automated tax adjustments based on customer or supplier registration status

- 

[ Taxes](../accounting/taxes.html): pre-configured tax rates, including standard VAT, zero-rated, and exempt options

- 

[ Payroll](../../hr/payroll.html)

- 

[Reporting](#localizations-france-reporting)

### Reporting[](#reporting)

[Installing](../../general/apps_modules.html)the France - Accounting(`l10n_fr_account`) module gives access to some accounting reports specific to France, such as:

- 

Bilan comptable (FR)(Balance Sheet)

- 

Compte de résultats (FR)(Profit and Loss)

- 

Rapport de taxes (FR)(Tax Report)

## Accounting[](#accounting)

### E-Invoicing[](#e-invoicing)

The[ Chorus Pro](https://portail.chorus-pro.gouv.fr/aife_csm)portal, managed by the AIFE (Agence pour l’Informatique financière de l’État), is the official platform for submitting electronic invoices to French public entities. It allows businesses to send and manage invoices, track their processing status, and access payment updates. Since January 2020, electronic invoicing has been mandatory for all business-to-government (B2G) transactions in France. Odoo supports integration with Chorus Pro to submit invoices generated in Odoo.

#### Configuration[](#configuration)

To send invoices to Chorus Pro, the following configuration is required:

- 

[Install](../../general/apps_modules.html)the France - Factur-X integration with Chorus Pro(`l10n_fr_facturx_chorus_pro`) module.

- 

[Register](../accounting/customer_invoices/electronic_invoicing.html#accounting-e-invoicing-peppol-registration)with Peppol, as invoices are sent from Odoo to Chorus Pro via the[ Peppol](../accounting/customer_invoices/electronic_invoicing.html#accounting-e-invoicing-peppol)network.

- 

If you don’t already have a Chorus Pro account, go to the[ Chorus Pro](https://portail.chorus-pro.gouv.fr/aife_csm)page, click Créer un compte, and create one.

- 

[Configure the relevant customers’ contact form](#localizations-france-e-invoicing-contacts).

See also

[ Chorus Pro documentation](https://portail.chorus-pro.gouv.fr/aife_documentation)

##### Customers[](#customers)

To submit invoices to Chorus Pro, configure the relevant customers’ contact form as follows:

- 

Verify the Country and VAT fields are filled out.

- 

In the Sales & Purchase tab, ensure the SIRET field is completed.

- 

In the Accounting tab, fill in the following fields in the Customer Invoices section:

  - 

eInvoice format: Select BIS Billing 3.0.

  - 

Make sure France SIRET is selected in the next field, then type` 11000201100044`, the reference used by Chorus Pro.

#### Sending invoices to Chorus Pro[](#sending-invoices-to-chorus-pro)

To send invoices to Chorus Pro, follow these steps:

- 

Go to Accounting ‣ Customers ‣ Invoices and open or create the invoice.

- 

In the Other Info tab, make sure the following fields are filled in the Chorus Pro section:

  - 

Buyer Reference:Service Exécutant in Chorus Pro

  - 

 Contract Reference:Numéro de Marché in Chorus Pro

  - 

 Purchase Order Reference:Engagement Juridique in Chorus Pro

- 

 Confirm the invoice.

- 

Click Send and, in the Send window, enable By Peppol.

- 

Click Send.

Once the invoice is sent, the Peppol status of the invoice is updated to Done.

See also

[ Peppol](../accounting/customer_invoices/electronic_invoicing.html#accounting-e-invoicing-peppol)

### FEC - Fichier des Écritures Comptables[](#fec-fichier-des-ecritures-comptables)

An FEC Fichier des Écritures Comptables audit file contains all the accounting data and entries recorded in all the accounting journals for a financial year. The entries in the file must be arranged in chronological order. Since January 2014, every French company is required to produce and transmit this file upon request by the tax authorities for audit purposes.

#### FEC Import[](#fec-import)

[Install](../../general/apps_modules.html)the France - FEC Import(`l10n_fr_fec_import`) module to import FEC files from other software.

To enable this feature, go to Accounting ‣ Configuration ‣ Settings. In the Accounting Import section, click** Import and Import FEC. Then, in the FEC Import window, upload the FEC file and click Import.

Note

 Importing FEC files from different years requires no particular actions or computations. However, if multiple files contain RAN Reports à Nouveaux with the starting balance for the year, these entries are automatically marked as unnecessary in Odoo and may need to be deleted.

##### File formats[](#file-formats)

Note

- 

 FEC files must be in CSV format, as XML format is not supported.

- 

The FEC CSV file is a plain text file structured as a data table. The first line serves as the header, defining the list of fields for each entry, and each following line represents a single accounting entry without any specific order.

FEC files must comply with the following technical specifications:

- 

**Encoding**: UTF-8, UTF-8-SIG and iso8859_15.

- 

**Separator**: any of these:`;`or`|`or`,`or` TAB`.

- 

**Line terminators**: both CR+LF (`\r\n`) and LF (`\n`) character groups are supported.

- 

**Date format**:`%Y%m%d`

#####  Fields description and use[](#fields-description-and-use)
 | 

#
 | 

Field name
 | 

 Description
 | 

 Use
 | 

 Format
 | 

 01
 | 

 JournalCode
 | 

 Journal Code
 | 

` journal.code` and` journal.name` if` JournalLib` is not provided
 | 

 Alphanumeric
 | 

 02
 | 

 JournalLib
 | 

 Journal Label
 | 

` journal.name`
 | 

 Alphanumeric
 | 

 03
 | 

 EcritureNum
 | 

 Numbering specific to each journal sequence number of the entry
 | 

` move.name`
 | 

 Alphanumeric
 | 

 04
 | 

 EcritureDate
 | 

 Accounting entry Date
 | 

` move.date`
 | 

 Date (yyyyMMdd)
 | 

05
 | 

 CompteNum
 | 

 Account Number
 | 

` account.code`
 | 

 Alphanumeric
 | 

 06
 | 

 CompteLib
 | 

 Account Label
 | 

` account.name`
 | 

 Alphanumeric
 | 

 07
 | 

 CompAuxNum
 | 

 Secondary account Number (accepts null)
 | 

`partner.ref`
 | 

 Alphanumeric
 | 

 08
 | 

 CompAuxLib
 | 

 Secondary account Label (accepts null)
 | 

`partner.name`
 | 

 Alphanumeric
 | 

 09
 | 

 PieceRef
 | 

 Document Reference
 | 

` move.ref` and` move.name` if` EcritureNum` is not provided
 | 

 Alphanumeric
 | 

 10
 | 

 PieceDate
 | 

 Document Date
 | 

` move.date`
 | 

 Date (yyyyMMdd)
 | 

11
 | 

 EcritureLib
 | 

 Account entry Label
 | 

` move_line.name`
 | 

 Alphanumeric
 | 

 12
 | 

 Debit
 | 

 Debit amount
 | 

` move_line.debit`
 | 

 Float
 | 

 13
 | 

 Credit
 | 

 Credit amount (Field name “Crédit” is not allowed)
 | 

`move_line.credit`
 | 

 Float
 | 

 14
 | 

 EcritureLet
 | 

 Accounting entry cross reference (accepts null)
 | 

`move_line.fec_matching_number`
 | 

 Alphanumeric
 | 

 15
 | 

 DateLet
 | 

 Accounting entry date (accepts null)
 | 

unused
 | 

 Date (yyyyMMdd)
 | 

16
 | 

 ValidDate
 | 

 Accounting entry validation date
 | 

 unused
 | 

 Date (yyyyMMdd)
 | 

17
 | 

 Montantdevise
 | 

 Currency amount (accepts null)
 | 

`move_line.amount_currency`
 | 

 Float
 | 

 18
 | 

 Idevise
 | 

 Currency identifier (accepts null)
 | 

`currency.name`
 | 

 Alphanumeric

 These two fields appear in the same order as the others, replacing them.
 | 

12
 | 

 Montant
 | 

 Amount
 | 

` move_line.debit` or` move_line.credit`
 | 

 Float
 | 

 13
 | 

 Sens
 | 

 Can be “C” for Credit or “D” for Debit
 | 

 determines` move_line.debit` or` move_line.credit`
 | 

 Char

#####  Implementation details[](#implementation-details)

The following accounting entities are imported from the FEC files:**Accounts, Journals, Partners**, and** Moves**. The module automatically determines the encoding, line terminator, and separator used in the file. Next, a check is performed to ensure that each line has the correct number of fields matching the header. If the check is successful, the entire file is read, stored in memory, and scanned. Accounting entities are then imported one type at a time in the following order.

###### Accounts[](#accounts)

Each accounting entry is associated with an account identified by the CompteNum field.

###### Code matching[](#code-matching)

If an account with the same code already exists, the existing one is used rather than creating a new one. In Odoo, account numbers follow the default digit length of the fiscal localization. Since the FEC module is tied to the French localization, the default account length is 6 digits. This means that trailing zeros in account codes are removed, and the comparison between the account codes in the FEC file and those already in Odoo is made based only on the first six digits of the codes.

Example

 The account code` 65800000` in the file is matched with an existing` 658000` account in Odoo, and the existing account is used instead of creating a new one.

###### Reconcilable flag[](#reconcilable-flag)

An account is technically flagged as* reconcilable* if the first line in which it appears has the EcritureLet field filled out, indicating that the accounting entry will be reconciled with another one.

Note

 The field can be left empty on the line, but the entry must still be reconciled with an unrecorded payment. The account is flagged as reconcilable once the import of the move lines requires it.

###### Account type and templates matching[](#account-type-and-templates-matching)

Since the account** type** is not specified in the FEC format,**new** accounts are created with the default type Current Assets. After the import process, they are matched against the installed Chart of Account templates. The* reconcile* flag is also determined this way.

The matching is performed by comparing the left-most digits, starting with all digits, followed by 3 digits, and then 2 digits.

Example
 | 

 Name
 | 

 Code
 | 

 Full comparison
 | 

 3-digits comparison
 | 

 2-digits comparison
 | 

 Template
 | 

` 400000`
 | 

` 400000`
 | 

` 400`
 | 

` 40`
 | 

 CompteNum
 | 

` 40100000`
 | 

` 40100000`
 | 

` 401`
 | 

` 40`
 | 

** Result**
 |  |  |  | 

 Match** found**

 The account type is then flagged as payable and reconcilable based on the account template.

###### Journals[](#journals)

Journals are checked against the existing ones in Odoo to avoid duplicates, even when importing multiple FEC files.

If a journal with the same code already exists, the existing journal is used instead of creating a new one.

New journals have the prefix FEC-added to their name. For example,ACHATS becomes FEC-ACHATS.

Note

 Journals are* not* archived, allowing the user to manage them as desired.

###### Journal type determination[](#journal-type-determination)

The journal type is not specified in the format (similar to the accounts) and is initially created with the default type general.

At the end of the import process, the journal type is determined based on the following rules regarding related moves and accounts:

- bank: Moves in these journals always include a line (debit or credit) impacting a liquidity account.
cash/bank can be interchanged, so bank is assigned when this condition is met.

- sale: Moves in these journals mostly have debit lines on receivable accounts and credit lines on tax income accounts.
Sale refund journal items are debit/credit inverted.

- purchase: Moves in these journals mostly have credit lines on payable accounts and debit lines on expense accounts.
Purchase refund journal items are debit/credit inverted.

- general: Used for everything else.

Note

- 

 A minimum of three moves is required to identify the journal type.

- 

A threshold of 70% of the moves must meet the criteria for a journal type to be determined.

Example

 Suppose we are analyzing the moves that share a certain journal_id.
 | 

Moves
 | 

 Count
 | 

 Percentage
 | 

 that have a sale account line and no purchase account line
 | 

 0
 | 

 0
 | 

 that have a purchase account line and no sale account line
 | 

 1
 | 

 25%
 | 

that have a liquidity account line
 | 

 3
 | 

** 75%**
 | 

**Total**
 | 

 4
 | 

 100%

The journal type would be bank, because the bank’s move percentage (75%) exceeds the threshold (70%).

###### Contacts[](#contacts)

Each contact keeps its Reference from the CompAuxNum field.

Note

 These fields are searchable based on previous FEC imports for fiscal/audit purposes.

Tip

 Similar and potential duplicate contacts can be merged using the Data Cleaning App.

###### Moves[](#moves)

Entries are posted and reconciled immediately upon submission, with the EcritureLet field used to match the entries.

The EcritureNum field represents the name of the moves, but it may sometimes be left empty. In such cases, the PieceRef field is used instead.

###### Rounding issues[](#rounding-issues)

A rounding tolerance is applied based on currency precision for debit and credit amounts (i.e., 0.01 for EUR). If the difference falls under this tolerance, a new line is added to the move, called Import rounding difference, targeting the following accounts:

- 

`658000` Charges diverses de gestion courante, for added debits

- 

` 758000` Produits divers de gestion courante, for added credits

######  Missing move name[](#missing-move-name)

If the the EcritureNum field is not filled out and PieceRef field is not suited to determine the move name (it may be used as an accounting move line reference), it becomes impossible to identify which lines should be grouped into a single move, and effectively preventing the creation of balanced moves.

In such cases, a final attempt is made to group all lines by the same journal and date (JournalLib,EcritureDate). If this grouping generates balanced moves (sum(credit) - sum(debit) = 0), then each different combination of journal and date creates a new move.

Example

` ACH`+`2021/05/01`–> new move on journal` ACH` with name` 20210501`.

If this attempt fails, an error message is displayed, listing all the move lines that are considered unbalanced.

###### Contact information[](#contact-information)

If a line includes contact information, it is copied to the accounting move itself, provided the targeted journal is of type payable or receivable.

#### FEC Export[](#fec-export)

To download the FEC, go to Accounting ‣ Reporting ‣ General Ledger. Click the**(gear)icon and select FEC. In the FEC File Generation window, fill in the following fields:

- 

Start Date

- 

 End Date

- 

 Test File: Enable this option to test the FEC file generation.

- 

Exclude lines at 0: Enable this option if needed.

- 

Excluded Journals: Select the journal(s) to exclude.

Then, click Generate.

See also

- 

[ Official Technical Specification (fr)](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000027804775)

- 

[Test-Compta-Demat (Official FEC Testing tool)](https://github.com/DGFiP/Test-Compta-Demat)

### Liasse fiscale[](#liasse-fiscale)

The* liasse fiscale*(tax returns) is a collection of standardized financial documents that businesses must submit annually to the tax authorities. It comprehensively summarizes the company’s financial activities and determines corporate taxes.

[Teledec](https://www.teledec.fr)is a platform used to prepare and submit tax returns using data from accounting records. To synchronize your accounting data stored in Odoo with Teledec and electronically send your company’s* liasse fiscale* to the DGFiP (Direction Générale des Finances Publiques), follow these steps:

- 

[Teledec account creation](#localization-france-teledec-account)

- 

[Company registration and fiscal year information](#localization-france-teledec-registration)

- 

[Odoo synchronization](#localization-france-teledec-synchronization)

#### Teledec account creation[](#teledec-account-creation)

To create a Teledec account, access the[ Teledec account creation page](https://www.teledec.fr/s-enregistrer)and fill in the Adresse e-mail field with an email address. Choose a secure password, accept the general terms and conditions by checking the box, and click S’enregistrer to save. Then, enter the SIREN number of the company.

Note

 If the account has already been created, click Déjà enregistré?(Already registered).

#### Company registration and fiscal year information[](#company-registration-and-fiscal-year-information)

To register the company on Teledec, go to Vos entreprises(Your companies) and click Enregistrer votre entreprise(Register your company). Make sure to fill in the following company information in the Coordonnées de l’entreprise(Company’s details) and Représentant légal(Legal representative) sections:

- 

Nom de l’entreprise: Company’s name.

- 

Forme juridique: Select the company’s legal form.

- 

Les comptes sont clôturés le: Closing date.

- 

Régime d’imposition, choix de la liasse: Select the Tax scheme and tax return option.

- 

Adresse du siège social: Head office address.

- 

Nom du représentant légal: Legal representative’s name.

- 

Agissant en qualité de: Legal representative’s function.

- 

Numéro de téléphone: Phone number.

Click Sauvegarder(Save) to display the next step Informations générales sur l’exercice déclaré(General information about the declared fiscal year). Then, fill in information on the financial year, such as the fiscal year start and end dates or the closing date and duration of the previous fiscal period. After saving, the list of documents included in the* liasse fiscale* is displayed, including both standard tax forms and those customized for the company’s tax return.

Tip

- 

 The Etat(Status) column shows the progress of the document filing.

- 

Click Compléter to fill out a document, then Sauvegarder to save.

- 

To print a blank version of the declaration, click Imprimer la déclaration and select the Imprimer la déclaration avec les notices option.

#### Odoo synchronization[](#odoo-synchronization)

To enable Odoo to automatically fill in the data for the Liasse fiscale, click Autres actions(Other actions) in the top-right corner and select Synchroniser avec un logiciel tiers(Synchronize with third-party software), then Synchroniser cette liasse avec Odoo(Synchronize this* liasse* with Odoo).

In the Synchroniser cette liasse avec Odoo window, fill in the following information to complete the synchronization:

- 

Nom / URL complète de la base de données Odoo: Odoo database name or URL. To provide the full URL of the database, enable Je voudrais donner une url complète hors .odoo.com option.

- 

Nom de l’utilisateur: User name associated with the Odoo account.

- 

Clé API:[API key](../../../developer/reference/external_rpc_api.html#api-external-api-keys)generated by the Odoo instance.

Note

 In a multi-company setup, the following configurations are required in Odoo:

- 

The user linked to the generated[ API key](../../../developer/reference/external_rpc_api.html#api-external-api-keys)must have[ access](../../general/companies.html#general-companies-users)to the company intended for synchronization.

- 

This company must also be set as the user’s Default Company, as Teledec always synchronizes with the user’s default company.

Next, click Importer to synch data from Odoo. In the Confirmation de la synchronisation de liasse avec Odoo window, review the amounts and make any necessary changes. Then click Importer la balance to confirm the synchronization of the* liasse fiscale* with Odoo and import the balance.

Important

 Clicking Importer la balance may overwrite or alter any manual updates made previously.

To make payment and send the declaration to the tax authorities, click Paiement & envoi de la déclaration.

## Point of sale[](#point-of-sale)

### VAT anti-fraud certification[](#vat-anti-fraud-certification)

Since January 2018, new anti-fraud legislation has been in effect in France and its overseas territories (DOM-TOM). This legislation establishes specific requirements for the integrity, security, storage, and archiving of sales data. Odoo complies with these legal requirements by providing a module and a downloadable certificate of conformity.

Anti-fraud cash register software, such as Odoo (CGI art. 286, I. 3° bis), is required for companies taxable in France or DOM-TOM, where some customers are private individuals (B2C). This rule applies to all company sizes, but auto-entrepreneurs exempt from VAT are unaffected.

See also

- 

[ Frequently Asked Questions](https://www.economie.gouv.fr/files/files/directions_services/dgfip/controle_fiscal/actualites_reponses/logiciels_de_caisse.pdf)

- 

[Official Statement](http://bofip.impots.gouv.fr/bofip/10691-PGP.html?identifiant=BOI-TVA-DECLA-30-10-30-20160803)

- 

[Item 88 of Finance Law 2016](https://www.legifrance.gouv.fr/affichTexteArticle.do?idArticle=JORFARTI000031732968&categorieLien=id&cidTexte=JORFTEXT000031732865)

#### Odoo certification[](#odoo-certification)

The tax administration requires all companies to provide a certificate of conformity confirming that their software complies with anti-fraud legislation. In case of non-compliance, a €7,500 fine may be imposed.

Note

 This[ certificate](https://www.odoo.com/my/contract/french-certification/)is granted by Odoo SA to Odoo Enterprise users.

To get the certification, follow these steps:

- 

[Install](../../general/apps_modules.html)the France - VAT Anti-Fraud Certification for Point of Sale (CGI 286 I-3 bis)(`l10n_fr_pos_cert`) module.

- 

Set the Country field on the[ company record](../../general/companies.html)to encrypt entries for the inalterability check.

- 

Download the mandatory[ certificate of conformity](https://www.odoo.com/my/contract/french-certification/)delivered by Odoo SA.

#### Anti-fraud features[](#anti-fraud-features)

The anti-fraud module introduces the following features:

- 

[Inalterability](#localizations-france-pos-inalterability)

- 

[Security](#localizations-france-pos-security)

- 

[Storage](#localizations-france-pos-storage)

##### Inalterability[](#inalterability)

All methods to cancel or modify key data in POS orders, invoices, and journal entries are deactivated for companies located in France or any DOM-TOM.

Note

 In a multi-company environment, only the documents of such companies are impacted.

##### Security[](#security)

To ensure inalterability, every order or journal entry is encrypted upon validation. This number (or hash) is calculated from the document’s key data and the hash of the precedent documents. The module introduces an interface to test the data’s inalterability. The test will fail if any information is modified on a document after its validation. The algorithm recomputes all the hashes and compares them against the initial ones. In case of failure, the system points out the first corrupted document recorded in the system.

Only users with[ administrator](../../general/users/access_rights.html)access rights can initiate the inalterability check:

- 

For POS orders, go to Point of Sales ‣ Reporting ‣ POS Inalterability Check;

- 

For journal entries, go to Invoicing/Accounting ‣ Configuration ‣ Settings. In the Reporting section, click Download the Data Inalterability Check Report.

##### Storage[](#storage)

The system also processes automatic sales closings daily, monthly, and annually. Such closings compute the sales total for the period and the cumulative grand totals from the very first sales entry recorded in the system.

To access closings, either go to Point of Sales ‣ Reporting ‣ Sales Closings or Invoicing/Accounting ‣ Reporting ‣ Sales Closings.

Note

- 

 Closings compute the totals for journal entries of sales journals (Journal Type = Sales).

- 

For multi-companies environments, such closings are performed by company.

- 

POS orders are posted as journal entries at the closing of the POS register. Closing the POS register can be done at any time. To prompt users to do it daily, the module prevents them from resuming a session that was opened more than 24 hours ago. Such a session must be closed before selling again.

- 

A period’s total is computed from all the journal entries posted after the previous closing of the same type, regardless of their posting date. Recording a new sales transaction for a period already closed will be counted in the very next closing.

Tip

 For test & audit purposes, closings can be manually generated in[ developer mode](../../general/developer_mode.html#developer-mode). To do so, go to Settings ‣ Technical ‣ Scheduled Actions. In the scheduled actions list view, open the desired Sale Closing action and click Run manually.

#### Responsibilities[](#responsibilities)

Uninstalling this module will reset the security hashes. This means the system will no longer guarantee the integrity of the past data.

Users are responsible for their Odoo system and must operate it carefully. Modifying source code responsible for ensuring data integrity is not allowed.

Odoo is not responsible for any issues with this module’s functionality if caused by uncertified third-party applications.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/france.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](germany.html)|
- [previous](egypt.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [France]()