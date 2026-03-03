> Source: https://www.odoo.com/documentation/19.0/applications/productivity/sign/request_signatures.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/sign/request_signatures.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/sign/request_signatures.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/sign/request_signatures.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/sign/request_signatures.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/sign/request_signatures.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/sign/request_signatures.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/sign/request_signatures.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/sign/request_signatures.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/sign/request_signatures.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/sign/request_signatures.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/sign/request_signatures.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/sign/request_signatures.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/sign/request_signatures.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/sign/request_signatures.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/sign/request_signatures.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/sign/request_signatures.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/sign/request_signatures.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/sign/request_signatures.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/sign/request_signatures.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/sign/request_signatures.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](sign_document.html)|
- [previous](../sign.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Sign](../sign.html)»
- [Request a signature]()

# Request a signature[](#request-a-signature)

Via the Odoo Sign app or directly from an Odoo record, you can:

- 

request the signature of one or more signers on[ a one-off document or envelope of multiple one-off documents](#sign-request-signatures-one-off)

- 

[use templates](#sign-request-signatures-templates)to request the signature of one or more signers on frequently used documents

 Once a document or[ document envelope](#sign-prepare-document-create-envelope)has been fully signed, i.e., completed and signed by all signers, the signed document(s) and the[ certificate of completion](security_authentication.html#sign-security-certificate-of-completion)are sent via email to the requestor, and to any contacts added in CC when the signature request was[ configured](#sign-configure-signature-request).

## One-off documents[](#one-off-documents)

### From the Sign app[](#from-the-sign-app)

To request the signature of a one-off document or[ document envelope](#sign-prepare-document-create-envelope)from the Sign app:

- 

Go to Sign ‣ Documents ‣ My Documents or‣ All Documents, click Upload PDF, then select and open the relevant`.pdf` document(s). If the document needs to be imported from the[ Documents](../documents.html)app, click the**(Actions)icon beside the name of the view, then Import from Documents.

Tip

 If you are creating a document envelope that includes one document saved in the Documents app, import that document* before*[ adding subsequent documents](#sign-prepare-document-create-envelope).

- 

[Prepare the document(s) for signing](#sign-prepare-document)by adding the relevant fields; add additional signers and/or documents, if relevant.

- 

Click Send.

- 

Complete the relevant fields of the[ New Signature Request](#sign-configure-signature-request)window.

- 

If you are:

  - 

one of the signers and you are ready to sign the document directly, click Sign Now, then[ complete and sign the document(s)](sign_document.html#sign-sign-document-signature-request).

  - 

not one of the signers or a signing order has been defined and you need to sign the document* after* other signers, click Send.

### From an Odoo record[](#from-an-odoo-record)

To request the signature of a one-off document or[ document envelope](#sign-prepare-document-create-envelope)from an Odoo record:

- 

With the relevant record open, click the**(Actions)icon in the upper-left corner, then** Request Signature.

- 

In the New Signature Request window, click Upload PDF, select the relevant`.pdf` document(s), then click Open.

- 

[Prepare the document(s) for signing](#sign-prepare-document)by adding the relevant fields; add additional signers and/or documents, if relevant.

- 

Click Send.

- 

Complete the relevant fields of the[ New Signature Request](#sign-configure-signature-request)window.

Note

 When sending a signature request from an Odoo record, the related customer (or the relevant party) is automatically added as a signer.

- 

If you are:

  - 

one of the signers and you are ready to sign the document directly, click Sign Now, then[ complete and sign the document(s)](sign_document.html#sign-sign-document-signature-request).

  - 

not one of the signers or a signing order has been defined and you need to sign the document* after* other signers, click Send.

Note

 Once a document or[ document envelope](#sign-prepare-document-create-envelope)has been fully signed, the signed document(s) and the certificate of completion are also added to the record’s chatter.

## Templates[](#templates)

When the same single document or[ envelope of multiple documents](#sign-prepare-document-create-envelope)needs to be used regularly, creating and using a template can save time and streamline the workflow. Templates are prepared for signing in the same way as one-off documents, by adding the necessary fields, signers, documents, and tags, as relevant.

### Create a template[](#create-a-template)

To create a template:

- 

Go to Sign ‣ Templates.

- 

Click Upload PDF, then select and open the relevant`.pdf` document(s). If the document needs to be imported from the[ Documents](../documents.html)app, click the**(Actions)icon beside the name of the view, then Import from Documents.

Tip

 If you need to upload multiple documents, i.e., create a[ document envelope](#sign-prepare-document-create-envelope), and one of the documents is saved in the Documents app, import that document* before*[ adding subsequent documents](#sign-prepare-document-create-envelope).

Once you have created the template, you can start[ editing it](#sign-templates-edit).

### Edit a template[](#edit-a-template)

A template can be edited at any time, provided it has* not yet been used* to send a signature request.

To edit a template, go to Sign ‣ Templates and click on the relevant template to open it. Alternatively, hover over the template, click the**(vertical ellipsis)icon in the top-right corner of the card, then click Edit.

Note

 When you open a template that has already been used to send a signature request, the template is in* visualization mode*. Clicking** Edit Template in this case creates a copy of the template, which can then be edited.

Edit the template:

- 

[Prepare the document(s) for signing](#sign-prepare-document)by adding or editing fields, and, if relevant, adding or removing signers and/or documents.

- 

Optionally,[define or edit settings for specific signers](#sign-prepare-document-signer-settings), such as requiring additional authentication, allowing a signer to delegate signing, or assigning a fixed signer.

- 

Optionally, define or edit general settings for the template by clicking the**(cog)icon beside the template name, then clicking** Configuration:

  - 

By default, the** name of the template** is the name of the document that was uploaded, or, in the case of a[ document envelope](#sign-prepare-document-create-envelope), the name of the first document uploaded. If desired, edit the name of the template.

  - 

Tags: Add[ tags](configuration.html#sign-configuration-tags)to categorize the template.

  - 

Model: Select the[ Odoo model](../../studio/models_modules_apps.html)to which the template is linked to restrict the template to[ signatures requests made from records of that model](#sign-templates-use-odoo-record). Leave the field empty to make the template available from any model.

  - 

Redirect Link: Add a url to which the user is redirected after signing the document, e.g., to a* Thank you* page, or to your company’s homepage.

  - 

Documents folder: Define in which[ folder in the Documents app](../documents.html#documents-folders)the documents using this template should be saved once fully signed.

  - 

Documents tags: Determine which[ Documents-app tags](../documents.html#documents-tags)should be assigned to documents using this template once fully signed.

  - 

Authorized Users: Determine which specific users are authorized to view and use this template.

  - 

Valid for: Set a default number of days after which signature requests using this template expire; enter` 0` if signature requests should not expire.

Note

 The validity date of a signature request can always be modified when[ configuring the signature request](#sign-configure-signature-request).

  - 

In the Communication tab, type a default text that will be added when a signature request using this template is sent via email; the text can still be edited before sending.

Tip

 Type`/`to open the[ powerbox](../../essentials/html_editor.html#essentials-html-editor-commands), then use commands to insert headings, bulleted lists, documents, images, etc.

  - 

If Manage template access is enabled in the[ main Sign settings](configuration.html#sign-configuration-settings), it is also possible to configure the following fields:

    - 

Authorized Groups: Define user groups whose members are authorized to view and use this template.

    - 

Responsible user: By default, this is set to the user who created the template, but a different user can be selected.

### Use templates[](#use-templates)

Templates can be used when initiating a signature request[ from the Sign app](#sign-templates-use-sign-app)or directly[ from an Odoo record](#sign-templates-use-odoo-record).

#### From the Sign app[](#sign-templates-use-sign-app)

When using a template, there are two ways a signature request can be sent from the Sign app:

- 

**via direct email** to one or more specific signers; or

- 

** via a shareable link**, provided the document or document envelope has* only one signer*. This option is useful when multiple individuals need to sign a personal copy of a document that requires a single signature, e.g., a non-disclosure agreement.

Note

 Each time a template is used to send a signature request via direct email, and each time a recipient of a link signs a document, a new document is created within Odoo Sign and appears in Sign ‣ All Documents.

To send a signature request using a template to one or more specific signers from the Sign app:

- 

Go to Sign ‣ Templates to see all existing templates.

- 

From the Kanban or list view, click Send on the line of the relevant template. Alternatively, from the Kanban view, click on a template to open it, then click Send.

- 

Complete the relevant fields of the[ New Signature Request](#sign-configure-signature-request)window.

- 

If you are:

  - 

one of the signers and you are ready to sign the document directly, click Sign Now, then[ complete and sign the document(s)](sign_document.html#sign-sign-document-signature-request).

  - 

not one of the signers or a signing order has been defined and you need to sign the document* after* other signers, click Send.

To copy a link to a templated document or document envelope:

- 

Go to Sign ‣ Templates to see all existing templates.

- 

From the Kanban or list view, click Share on the line of the relevant template. Alternatively, from the Kanban view, click on a template to open it, then click Share.

- 

Optionally, update the Valid Until date if the signature request link should expire; leave this blank if the signature request does not expire.

- 

Click** to copy the link to your clipboard.

Tip

- 

 After a link has been shared, a Shared tag appears on the card of the relevant template in the Templates Kanban view.

- 

To stop sharing a link, from the Templates Kanban view, click Share on the line of the relevant template, then click Stop sharing. Alternatively, hover over the relevant template, click the**(vertical ellipsis)icon in the top-right corner of the card, then click Stop sharing.

#### From an Odoo record[](#sign-templates-use-odoo-record)

To send a signature request using a template from an Odoo record:

- 

With the relevant record open, click the**(Actions)icon in the upper-left corner, then** Request Signature.

- 

In the New Signature Request window, select the relevant Template from the dropdown.

- 

Complete the relevant fields of the[ New Signature Request](#sign-configure-signature-request)window.

- 

If you are:

  - 

one of the signers and you are ready to sign the document directly, click Sign Now, then[ complete and sign the document(s)](sign_document.html#sign-sign-document-signature-request).

  - 

not one of the signers or a signing order has been defined and you need to sign the document* after* other signers, click Send.

Note

- 

 Templates linked to the current[ Odoo model](../../studio/models_modules_apps.html)can be selected, as well as templates that are not linked to any model.

- 

When sending a signature request from an Odoo record, the related customer (or the relevant party) is automatically added as a signer.

- 

Once a document or[ document envelope](#sign-prepare-document-create-envelope)has been fully signed, the signed document(s) and the certificate of completion are also added to the record’s chatter.

### Manage templates[](#manage-templates)

Manage templates by going to Sign ‣ Templates. By default, templates are shown in a Kanban view, with cards shown horizontally.

Tip

- 

 Remove the My Favorites[ filter](../../essentials/search.html#search-preconfigured-filters)to view all document templates in the database.

- 

A panel on the left side allows the view to be filtered by[ tag](configuration.html#sign-configuration-tags), if the displayed templates have been assigned tags. Click the** icon to close or open the panel.

For each template, the following information is shown:

- 

the name of the template

- 

 the month and year in which the template was created

- 

 the avatar of the Responsible user for the template; this is by default the user who created the template, but this can be changed in the configuration settings of the template if Manage template access is enabled in the[ main Sign settings](configuration.html#sign-configuration-settings)

- 

any tags assigned to the template

- 

 the number of documents created using the template for which a signature request is In Progress

- 

 the number of documents created using the template that have been fully Signed

 Tip

 Templates you created yourself are automatically marked as favorites for quicker access. To favorite templates created by others, click the**(star)in front of the template name.

Hovering over the template’s card reveals a**(vertical ellipsis)icon in the top-right corner. Click the icon to:

- 

[Edit a template](#sign-templates-edit)that has* not yet been used* to send a signature request. Alternatively, click on a template to open it for editing.

- 

Duplicate a template. The duplicated template can then be[ edited](#sign-templates-edit)as needed.

- 

Archive a template that is not currently needed.

- 

Select a Color to add a colored bar to the left side of a card to visually differentiate it.

## Prepare a document for signing[](#prepare-a-document-for-signing)

To prepare any document for signing,[add the relevant fields](#sign-prepare-document-add-fields)for each signer.

It is also possible to:

- 

[add additional documents](#sign-prepare-document-create-envelope)

- 

[configure and add signers](#sign-prepare-document-signers)

- 

[add tags](#sign-prepare-document-add-tags)

### Add fields to a document[](#add-fields-to-a-document)

To add a field to a document, drag it from the left panel and drop it in the appropriate place in the document.

Note

 Various fields are available by default. These fields can be[ edited and additional fields can be created](configuration.html#sign-fields-create-edit-fields)if needed.

Fields of the following[ field types](configuration.html#sign-fields-field-types)require some additional configuration when they are added to a document:

- 

Initial: When this field is added to a multi-page document, a pop-up message asks if the field should be added to all pages of the document, or only the current page.

- 

Radio: By default, two radio buttons are added; there must always be a minimum of two options. To increase or decrease the number of options, click on one of the radio buttons, then under Options, use the**(increase)or**(decrease)icons as needed. Each radio button can be repositioned independently by clicking and dragging it.

- 

Selection: To define options, type each option on a new line in the Options text box, ensuring you have pressed` Enter` after each option. To delete options, remove the corresponding text from the text box.

- 

Strikethrough: To use this field to allow signers to reject a certain phrase or phrases, position the field on top of the relevant text by dragging it. Ensure that the field is not Mandatory to allow the signer to freely decide which phrases to reject.

Once a field has been added, it is possible to:

- 

**Reposition the field**: Hover over the field until the**(hand)icon appears, then click and drag the field to the desired position.

- 

**Change the size of the field**: Hover over the bottom edge, right edge, or bottom-right corner to reveal resize arrows. Drag the vertical or horizontal resize arrows to adjust the height or width, respectively, or drag the diagonal resize arrows to scale both dimensions simultaneously.

- 

**Modify certain attributes of the field**: Click on the field to open it, make the necessary changes, then click Save.

Depending on the[ field type](configuration.html#sign-fields-field-types), attributes that can be modified include:

  - 

the Placeholder text, i.e., the temporary text the signer sees before starting to complete the field

  - 

 whether or not a field is a Mandatory field

  - 

 whether or not a field that is[ configured to be auto-completed](configuration.html#sign-fields-auto-fill)is Read-only

  - 

 the horizontal alignment of the text within the field

 Note

 Any changes made to the attributes of a field after adding the field to a document apply* to the current document only*. To make permanent changes to the field,[edit the field](configuration.html#sign-fields-create-edit-fields).

- 

**Remove a field**: Click on the field to open it, then click**(remove)to remove the field from the document.

- 

**Duplicate a field**: Click on the field to open it, then click**(duplicate)to create a copy of the field. Alternatively, use your regular keyboard shortcuts to copy and paste a field.

Tip

 To reposition or duplicate multiple fields at once, select the fields by drawing a selection area around them with your mouse. Then:

  - 

to reposition the fields, hover over one of the selected fields until the**(hand)icon appears, then click and drag the fields to the desired position.

  - 

to copy and paste the fields, use your regular keyboard shortcut to copy the fields, place your cursor where you want to paste the fields, then use your regular keyboard shortcut to paste them.

### Document envelopes[](#document-envelopes)

A document envelope allows for multiple documents to be signed at the same time or sent for signing in a single signature request. It is possible to create a one-off document envelope or a[ template](#sign-request-signatures-templates)based on a document envelope.

To create a document envelope* during* the initial file upload, after clicking Upload PDF, select the relevant`.pdf` documents and click Open.

Tip

 If, when creating a document envelope via the Sign app, you need to include one document saved in the Documents app, import that document* before* adding subsequent documents. To do so, click the**(Actions)icon beside the name of the view, then Import from Documents.

To add one or more documents* after* the initial file upload:

- 

Open the initial document or document envelope, then click Add in the Documents section.

- 

Select the relevant`.pdf` document(s), then click Open.

Tip

 To change the order in which documents are presented to the signer, click the**(vertical ellipsis)icon beside the relevant document in the Documents section, then click** Move Up or** Move Down as appropriate. To remove a document from the envelope, click** Delete.

### Add and configure signers[](#add-and-configure-signers)

By default, a document or document envelope has one signer. Additional[ signers can be added](#sign-prepare-document-add-signers)and[ advanced configuration can be defined](#sign-prepare-document-signer-settings)for one or more signers.

#### Add signers[](#add-signers)

To add additional signers to a document or document envelope:

- 

Open the document or document envelope, then click Add in the Signers section.

- 

Optionally, edit the name of the signer by hovering over the name, e.g.,`Signer 2`, clicking the**(pencil)icon, then typing the new name.

Tip

- 

 Each signer is assigned a unique color and all fields associated with a specific signer have the same background color.

- 

When a document or document envelope has multiple signers, it is possible to define the order in which signers receive and sign when[ configuring the signature request](#sign-configure-signature-request).

#### Signer settings[](#signer-settings)

To define additional configuration for signers, click the**(vertical ellipsis)icon on the row of the signer.

For each signer, the following options are available:

- 

Authentication: Require the signer to[ authenticate using a specific authentication method](security_authentication.html#sign-security-authentication).

- 

Can delegate: Enable this option to allow the signer to delegate signing to another person. The person to whom signing is delegated then signs the document in their own name.

- 

Assign to: Assign a specific contact as signer by selecting them from the dropdown.

### Add tags[](#add-tags)

To add[ tags](configuration.html#sign-configuration-tags)to a document or document envelope* before sending a signature request*, select the relevant tags from the Tags dropdown in the upper-right corner above the document.

Tags can also be added to, or removed from, a document[ after a signature request has been sent](#sign-request-signatures-manage-update-tags).

## Configure the signature request[](#configure-the-signature-request)

After[ preparing a one-off document or document envelope for signing](#sign-prepare-document)or selecting a template, click Send, then configure the signature request in the New Signature Request window.

For each signer, select a contact or type an email address. Optionally, enable[ Signing Order](#sign-configure-request-signing-order)to control the order in which the document or document envelope is signed.

It is also possible to:

- 

[set a Valid Until date](#sign-configure-request-validity)after which the signature request expires

- 

[ set Reminders](#sign-configure-request-validity)to be sent at fixed intervals

- 

 enable Add certificate on each page to add the reference of the[ certificate of completion](security_authentication.html#sign-security-certificate-of-completion)to each page of the document(s)

- 

have one or more parties notified when the document is fully signed by adding the relevant contact(s) or email address(es) in the CC field

- 

 add a message to the signature request email

 Tip

 When[ creating a template](#sign-request-signatures-templates), it is possible to define a default message to be added to the signature request; this can still be edited before sending.

- 

add attachments to the signature request via the**(paperclip)icon at the bottom of the window, or, to add an attachment saved in the Documents app, click the Documents app icon

- 

 schedule the sending of the signature request via the**(clock)icon

###  Signing order[](#signing-order)

When a document or document envelope needs to be signed by multiple parties, and the order of signing is important, it is possible to define the Signing order when configuring the signature request. This controls the order in which your recipients receive the document(s) for signature.

To define a signing order:

- 

In the New Signature Request window, enable Signing Order.

- 

Change the order by editing the number beside each signer, e.g., changing a` 3` to a` 2` in the first column.

The signer indicated in position` 1` receives the signature request first, and each recipient receives the request only once the previous recipient has signed the document.

Example

 In the example, the AB & Co Legal contact will receive the signature request first, the AB & Co CEO second, and Mitchell Admin last.

### Validity dates and reminders[](#validity-dates-and-reminders)

For documents that need to be signed within a certain timeframe, you can indicate the last possible signing date using the Valid Until field when configuring the signature request. After this date, the document is no longer accessible via the link in the signature request email.

If the signature request does not expire, leave this field blank.

Note

 When using a[ template](#sign-request-signatures-templates)for which a default validity period has been defined, the Valid Until date is updated automatically in the signature request email; this date can be changed if desired.

To set automatic reminders, enable Reminders, then define the interval, in days, at which reminders should be sent until the document has been signed by the signer.

## Manage signature requests and signed documents[](#manage-signature-requests-and-signed-documents)

All signature requests that have been sent are visible in Sign ‣ Documents ‣ All Documents. The list view and Kanban view offer different possiblities:

In the list view:

- 

see the overall Status of the signature request, e.g.,To Sign,Signed,Cancelled

- 

** Resend a signature request manually

- 

** Sign a document or document envelope

- 

** Download the fully signed document(s)

- 

for a cancelled signature request, click** Details to see the details of the cancelled request

 Tip

 Click the**(slider)icon in the upper-right corner to see more information for each request, such as each document included, tags, and, in the case of documents sent using a template, the[ Odoo model](../../studio/models_modules_apps.html)the template is linked to.

In the Kanban view:

- 

see the status of individual signers, per signature request:

  - 

when a signer has fully signed the document(s), the checkbox is ticked, the signer’s name appears in green, and the date of the signature is added after the name

  - 

 when a signature request is cancelled, the signers name appears in red with a**(cross)beside it, followed by the date on which the signature request was cancelled

- 

 see any tags added to the document(s)

- 

click the**(clock)icon to schedule an activity related to the signature request

- 

 click the**(vertical ellipsis)icon in the top-right of the card to reveal more options:

  - 

see the Details of the signature request, including the expiry date, if relevant, whether or not reminders have been set, activity logs, and more

  - 

 Cancel a signature request that* has not been* fully signed

  - 

 Archive a signature request

  - 

 select a color dot to add a a colored bar to the left side of a card to visually differentiate it

###  Update the tags of a sent or signed document[](#update-the-tags-of-a-sent-or-signed-document)

To add tags to, or remove tags from, a document or document envelope for which a signature request has already been sent:

- 

Go to Sign ‣ Documents ‣ All Documents, then switch to the Kanban view.

- 

Hover over the relevant card, click the**(vertical ellipsis)in the top-right corner of the card, then click Details.

- 

Beside the Tags field, add new tags by selecting them from the dropdown or delete tags by clicking the**(cross)on the tag.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/sign/request_signatures.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](sign_document.html)|
- [previous](../sign.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Sign](../sign.html)»
- [Request a signature]()