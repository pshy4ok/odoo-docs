> Source: https://www.odoo.com/documentation/19.0/applications/productivity/sign/configuration.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/sign/configuration.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/sign/configuration.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/sign/configuration.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/sign/configuration.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/sign/configuration.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/sign/configuration.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/sign/configuration.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/sign/configuration.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/sign/configuration.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/sign/configuration.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/sign/configuration.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/sign/configuration.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/sign/configuration.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/sign/configuration.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/sign/configuration.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/sign/configuration.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/sign/configuration.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/sign/configuration.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/sign/configuration.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/sign/configuration.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](validity.html)|
- [previous](security_authentication.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Sign](../sign.html)»
- [Configuration]()

# Configuration[](#configuration)

## Settings[](#settings)

Sign’s general settings, available via Sign ‣ Configuration ‣ Settings, allow you to:

- 

add[ Default Terms & Conditions](#sign-configuration-settings-t-and-c)to the signature request email

- 

 Manage template access; once enabled, it is possible to restrict access to a template to specific user groups when[ creating or editing the template](request_signatures.html#sign-request-signatures-templates)

- 

enable the following additional authentication methods, manage the service, and buy credits:

  - 

[Aadhaar eSign](security_authentication.html#sign-security-authentication-aadhaar)(available in India)

  - 

[itsme®](security_authentication.html#sign-security-authentication-itsme)(available in the EU, the UK, Norway, and Iceland)

- 

manage authentication via SMS and[ buy credits](../../essentials/in_app_purchase.html#in-app-purchase-credits)

- 

upload a`.p12` or`.pfx` file containing a personal digital certificate, allowing you to add a[ cryptographic, or digital, signature](security_authentication.html#sign-security-cryptographic)to a document

###  Default terms and conditions[](#default-terms-and-conditions)

Terms and conditions allow a business to standardize the legal relationship with its clients, define obligations and expectations, manage risk, and protect its interests by setting clear rules for aspects such as liability and dispute resolution.

To add default terms and conditions to signature requests:

- 

Go to Sign ‣ Configuration ‣ Settings and enable Sign Default Terms & Conditions.

- 

Choose the desired option:

  - 

Terms in Email: This option is selected by default and places the terms and conditions at the bottom of the signature request email. Add your terms and conditions to the text box.

  - 

Terms as Web Page: This option displays the terms and conditions on a web page; the link to that page is then added as a link in the signature request email. Click Save, then click Update Terms. Add your terms and conditions to the text box, then click Save. Click Preview to see how the terms and conditions will be displayed.

Tip

 In the text box, type`/`to open the[ powerbox](../../essentials/html_editor.html#essentials-html-editor-commands), then use commands to insert headings, bulleted lists, etc.

- 

Click Save.

Note

 It is also possible to manually attach files, such as terms and conditions, when[ configuring a signature request](request_signatures.html#sign-configure-signature-request). For[ templates](request_signatures.html#sign-request-signatures-templates), files can be attached by default in the Communication section of the template Configuration when creating or editing the template.

## Fields[](#fields)

Fields are[ added to documents](request_signatures.html#sign-prepare-document-add-fields)to indicate what information must be completed by the signers. Various fields are available by default. These fields can be[ edited and additional fields can be created](#sign-fields-create-edit-fields)if needed.

### Create and edit fields[](#create-and-edit-fields)

To create or edit a field:

- 

Go to Sign ‣ Configuration ‣ Fields.

- 

Click New to create a new field or click on a field to open and edit it.

- 

Complete or edit the following fields:

  - 

Field Name: Enter or edit the field name. This is visible in the list of fields in the left panel when a document is being[ prepared for signature](request_signatures.html#sign-prepare-document).

  - 

Type: Choose the relevant[ field type](#sign-fields-field-types)from the dropdown; there are nine possible field types.

  - 

Placeholder: Optionally, specify a placeholder text that provides the signer with a hint or example[ during the signing process](sign_document.html#sign-sign-document-signature-request). If this field is left blank, the Field Name is used as placeholder text.

  - 

Tip: Add a tip that will be displayed inside an arrow to the left of the document during the signing process to help the signer understand what action to take (e.g., “Sign here”).

  - 

For Text fields only, optionally change the default Field Size from Regular Text to Short Text or Long Text.

Note

 The size of any field can be modified manually when[ adding the field to a document](request_signatures.html#sign-prepare-document-add-fields).

  - 

For Text and Multiline Text fields only, optionally use the Linked to field to[ configure auto-completion](#sign-fields-auto-fill)so the field can be auto-completed during the signing process.

#### Field types[](#field-types)

- 

Signature: Signers enter their signature either by generating an automatic signature based on their name, drawing it using their mouse, or uploading a local file (usually an image). Each subsequent Signature field in a document reuses the data entered in the first field.

- 

Initial: Signers enter their initials, in a similar way to the Signature field.

- 

Text and Multiline Text: Signers can enter text on a single line or on multiple lines, respectively. These field types can be[ configured to be auto-completed](#sign-fields-auto-fill)during the signing process.

- 

Checkbox: Signers can tick a box (e.g., to confirm they accept the terms and conditions).

- 

Radio: Signers can select a single option from a series of options (defined when the field is[ added to the document](request_signatures.html#sign-prepare-document-add-fields)) by clicking the radio button beside the desired option.

- 

Selection: Signers can select a single option from a series of options (defined when the field is[ added to the document](request_signatures.html#sign-prepare-document-add-fields)) via a dropdown menu.

- 

Strikethrough: Signers can reject certain phrases by clicking the strikethrough field, which adds a visible line through the text.

- 

Stamp: Signers can add a company stamp (defined when the field is[ added to the document](request_signatures.html#sign-prepare-document-add-fields)).

#### Configure auto-complete fields[](#configure-auto-complete-fields)

To reduce the need for manual input and ensure accurate and consistent information, it is possible to have certain fields automatically completed with data from your database[ during the signing process](sign_document.html#sign-sign-document-signature-request). This is done by linking a Sign field to a field from a specific[ Odoo model](../../studio/models_modules_apps.html).

To enable auto-completion for a Sign field:

- 

Go to Sign ‣ Configuration ‣ Fields.

- 

Open the relevant field.

- 

From the dropdown beside Linked to select the model, e.g.,*Contact*, that contains the field you want to link to.

- 

Click beside Linked Field, then use the field selector to select the relevant field, e.g., Email.

Note

 When a document containing this field is being signed, the field is auto-completed. By default, field can still be edited after auto-completion. However, this can be prevented by editing the field* after it has been added to the document* and setting it to Read-only.

Example

 In the example, the** Email field in the Sign app is linked to the Email field in the* Contact* model. When the contact completes the document, their email address, as it appears in their record in the Odoo database, is automatically added to the document.

## Tags[](#tags)

Tags can be used to categorize and organize documents and templates within the Sign app, allowing users to quickly search for and filter documents and templates based on specific criteria.

To create a new tag:

- 

Go to Sign ‣ Configuration ‣ Tags.

- 

Click New.

- 

On the new line that is added at the bottom of the list of tags, type the Tag Name and select a Color Index for your tag.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/sign/configuration.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](validity.html)|
- [previous](security_authentication.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Sign](../sign.html)»
- [Configuration]()