> Source: https://www.odoo.com/documentation/19.0/applications/productivity/sign/security_authentication.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/sign/security_authentication.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/sign/security_authentication.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/sign/security_authentication.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/sign/security_authentication.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/sign/security_authentication.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/sign/security_authentication.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/sign/security_authentication.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/sign/security_authentication.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/sign/security_authentication.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/sign/security_authentication.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/sign/security_authentication.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/sign/security_authentication.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/sign/security_authentication.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/sign/security_authentication.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/sign/security_authentication.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/sign/security_authentication.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/sign/security_authentication.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/sign/security_authentication.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/sign/security_authentication.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/sign/security_authentication.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](configuration.html)|
- [previous](sign_document.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Sign](../sign.html)»
- [Security and authentication]()

# Security and authentication[](#security-and-authentication)

Various security features are integrated into Odoo Sign by default, such as:

- 

[email verification](#sign-security-authentication), whereby the signer receives a unique link to the document or[ envelope of multiple documents](request_signatures.html#sign-prepare-document-create-envelope)via an email sent directly to their email address

- 

 a[ signatory hash](#sign-security-hash)that links the signer’s identity to the exact content of the document at the moment of signing

- 

 a[ certificate of completion](#sign-security-certificate-of-completion)that provides details of the signing process

 Additional security can be ensured by:

- 

requiring other methods of[ secured identification](#sign-security-authentication), such as SMS, Aadhaar eSign (India) or itsme® (European Union, United Kingdom, Norway and Iceland)

- 

using a[ cryptographic signature](#sign-security-cryptographic)by means of a digital certificate issued by a Certificate Authority (CA) or generated yourself

##  Signatory hash[](#signatory-hash)

When someone signs a document, a* hash*, i.e., a unique digital signature of the operation, is generated to link the signer’s identity to the exact content of the document at the moment of signing. This process guarantees that any changes made after a signature has been added can be easily detected, maintaining the document’s authenticity and integrity throughout its lifecycle.

A visual security frame displaying the beginning of the hash is added to signatures and initials.

Tip

 Internal users can hide or show it by turning the Frame option on or off when[ adding their signature or initials to the document](sign_document.html#sign-sign-document-initials-signature).

The signatory hash of each signer is provided on the[ certificate of completion](#sign-security-certificate-of-completion)that is generated when a document is fully signed.

## Certificate of completion[](#certificate-of-completion)

Each time a document or document envelope is fully signed, i.e., completed and signed by all signers, a certificate of completion is generated and sent to all signers via email, along with the fully signed document(s).

Note

 When documents are[ signed via an Odoo record’s chatter](sign_document.html), or when a signature request initiated from an Odoo record is fully completed (whether a[ one-off document](request_signatures.html#sign-request-signatures-one-off-record)or[ using a template](request_signatures.html#sign-templates-use-odoo-record)), the certificate of completion is also added to the chatter, along with the fully signed document(s).

This certificate contains details of the signing process that support the validity of the signatures and provide proof that the document has not been altered after signing.

The following information is provided:

- 

Document Details, which include when the signature request was created and by who, the file name of the`.pdf` document or documents that were signed, the number of signers, and a unique reference hash that can optionally be added to each page of a signed document.

- 

A list of Participants who have signed the document, including the verification method and a unique[ signatory hash](#sign-security-hash)that ensures traceability and integrity.

- 

Timestamped, IP, and geographically traceable records of Signing Events and Access Logs.

As well as being sent via email, a signed document’s certificate of completion can be downloaded at any time via the Sign app:

- 

Go to Sign ‣ All Documents and switch to the Kanban view.

- 

Click the**(vertical ellipsis)icon in the top-right of the card of a document, then click Details.

- 

Click Download then Certificate.

## Secured identification[](#secured-identification)

When a signature request is sent via email, the signer accesses the document by clicking on a unique link contained in the email. This default verification step serves as confirmation that the signer controls the email address associated with the signature request.

It is also possible to require additional authentication for one or more signers via one of the following methods:

- 

[Unique Code via SMS](#sign-security-authentication-sms)

- 

[Via Aadhar eSign](#sign-security-authentication-aadhaar)(available in India)

- 

[Via itsme®](#sign-security-authentication-itsme)(available in the European Union, the United Kingdom, Norway and Iceland)

Important

 These authentication methods require[ buying credits](../../essentials/in_app_purchase.html#in-app-purchase-credits). If you do not have any credits left, authentication is skipped.

See also

- 

[ In-App Purchase (IAP)](../../essentials/in_app_purchase.html)

- 

[SMS pricing and FAQ](../../marketing/sms_marketing/pricing_and_faq.html)

### Unique code via SMS[](#unique-code-via-sms)

With authentication via SMS, signers receives a one-time code by SMS, which they enter when prompted during the signing process to identify themselves.

This feature is enabled by default in Sign’s[ general settings](configuration.html#sign-configuration-settings).

Note

 Before being able to send SMS messages, you need to register your mobile phone number. To do so, go to Sign ‣ Configuration ‣ Settings and, under Authenticate by SMS, click Manage Service & Buy Credits. On the next screen, click** Register then proceed to register your phone number.

To require signer authentication via SMS:

- 

With the document or document envelope open, in the left panel, click the**(vertical ellipsis)icon next to the relevant signer, then click Edit.

- 

In the pop-up, select Unique Code via SMS as Authentication.

- 

Click Save.

Upon signing the document, an extra Final Validation window is displayed where the signer enters first their phone number, then the one-time code received.

### Aadhaar eSign[](#aadhaar-esign)

Aadhaar eSign allows signers in** India** to digitally sign documents using their Aadhaar number and OTP (One Time Password) verification. This provides a secure and legally valid way to complete signatures directly within Odoo Sign.

Important

 In Odoo Sign, Aadhaar eSign can only be used for signature requests containing a single document. Additionally, only one signer per document can be required to authenticate via Aadhaar eSign, and this party must be the last party to sign the document.

This method is therefore most suitable for a single document with a single signer, or where the first signer is the party sending the signature request.

To enable authentication with Aadhaar eSign, go to Sign ‣ Configuration ‣ Settings, then enable Sign with Aadhar eSign.

To require signer authentication via Aadhaar eSign:

- 

With the document or document envelope open, in the left panel, click the**(vertical ellipsis)icon next to the relevant signer.

- 

In the pop-up, select Via Aadhaar eSign under Authentication.

- 

Click Save.

Upon signing the document, an extra Final verification page is displayed where authentication via Aadhaar is required.

Note

 The digital certification from eMudhra is available in the downloaded document.

### Itsme®[](#itsme)

Itsme® authentication allows signers in** the European Union**,**the United Kingdom**,**Iceland** and** Norway** to prove their identity.

To enable authentication with itsme®, go to Sign ‣ Configuration ‣ Settings, then enable Identify with itsme®.

To require signer authentication via itsme®:

- 

With the document or document envelope open, in the left panel, click the**(vertical ellipsis)icon next to the relevant signer.

- 

In the pop-up, select Via itsme®under Authentication.

- 

Click Save.

Upon signing the document, an extra Final verification page is displayed where authentication via itsme® is required.

## Cryptographic signature[](#cryptographic-signature)

Odoo Sign allows you to use your own digital certificate to sign documents. A digital certificate uses cryptography, which relies on secure mathematical algorithms, to ensure a signed document’s authenticity and integrity.

Authenticity is ensured as your verified identity is linked to the signature, while integrity is ensured as the document cannot be altered without invalidating, or ‘breaking’, the cryptographic signature.

A digital certificate is stored in a file such a`.p12` or`.pfx` file. This is a secure container that contains:

- 

a* private key* that applies a unique cryptographic signature to a document; and

- 

 identifying information about the signer and a* public key* that is shared with the recipient for signature validation

 The file is always protected by a password, which is never stored in plain text. Odoo uses this password to decrypt the private key at the moment a document is signed.

### Obtain or create a digital certificate[](#obtain-or-create-a-digital-certificate)

Most businesses obtain their digital certificate from a trusted Certificate Authority (CA). In many cases, the CA provides the`.p12` or`.pfx` file directly, along with its password.

It is also possible to generate a certificate yourself.[Adobe Acrobat](https://helpx.adobe.com/be_en/acrobat/desktop/protect-documents/manage-digital-ids/create-self-signed-id.html)and[ Microsoft](https://support.microsoft.com/en-us/office/obtain-a-digital-certificate-and-create-a-digital-signature-e3d9d813-3305-4164-a820-2e063d86e512), for example, allow the creation of digital certificates.

Note

 Self-generated digital certificates do not provide the same level of trust as a certificate obtained from a trusted CA. However, they can be useful if you need to provide a digital signature urgently or for less official situations.

Once you have obtained or created a digital certificate, you can then[ upload it to your Odoo database](#sign-security-cryptographic-upload).

### Upload a digital certificate in Odoo[](#upload-a-digital-certificate-in-odoo)

To upload a digital certificate in Odoo:

- 

Go to Sign ‣ Configuration ‣ Settings.

- 

Under Cryptographic signature, click the Signing certificate dropdown and click Create.

- 

In the pop-up, complete the relevant fields:

  - 

Name: Enter a name for the certificate.

  - 

Certificate: Click Upload your file, then select the relevant certificate file in`.p12` or`.pfx` format.

  - 

Certificate Password: Enter the certificate password for the uploaded file; it must be minimum six characters. This password is used to decrypt the private key during the signing process.

- 

Click Save.

Note

- 

 After the certificate has been uploaded, two read-only fields are auto-completed: the Validity date, i.e., the date on which it starts to be valid, and the Serial number that will be added to signed documents.

- 

In a multi-company environment, one certificate can be uploaded per company.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/sign/security_authentication.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](configuration.html)|
- [previous](sign_document.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Sign](../sign.html)»
- [Security and authentication]()