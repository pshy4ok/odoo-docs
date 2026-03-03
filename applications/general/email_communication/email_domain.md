> Source: https://www.odoo.com/documentation/19.0/applications/general/email_communication/email_domain.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/email_communication/email_domain.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/email_communication/email_domain.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/email_communication/email_domain.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/email_communication/email_domain.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/email_communication/email_domain.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/email_communication/email_domain.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/email_communication/email_domain.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/email_communication/email_domain.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/email_communication/email_domain.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/email_communication/email_domain.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/email_communication/email_domain.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/email_communication/email_domain.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/email_communication/email_domain.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/email_communication/email_domain.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/email_communication/email_domain.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/email_communication/email_domain.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/email_communication/email_domain.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/email_communication/email_domain.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/email_communication/email_domain.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/email_communication/email_domain.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](azure_oauth.html)|
- [previous](email_servers_outbound.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Communication in Odoo by email](../email_communication.html)»
- [Configure DNS records to send emails in Odoo]()

# Configure DNS records to send emails in Odoo[](#configure-dns-records-to-send-emails-in-odoo)

This documentation presents three complementary authentication protocols (SPF, DKIM, and DMARC) used to prove the legitimacy of an email sender. Not complying with these protocols will greatly reduce chances of your emails to reach their destination.

**Odoo Online** and** Odoo.sh** databases using the** default Odoo subdomain address**(e.g.,`@company-name.odoo.com`) are pre-configured to** send authenticated emails** compliant with the SPF, DKIM, and DMARC protocols.

If choosing to use a** custom domain** instead,**configuring SPF and DKIM records correctly is essential** to prevent emails from being quarantined as spam or not being delivered to recipients.

If using[ the default Odoo email server to send emails from a custom domain](email_servers_outbound.html#email-outbound-custom-domain-odoo-server), the SPF and DKIM records must be configured as presented below. If using an outgoing email server, it is required to use the SPF and DKIM records specific to that email service and a custom domain.

Note

 Email service providers apply different rules to incoming emails. An email may be classified as spam even if it passes the SPF and DKIM checks.

## SPF (Sender Policy Framework)[](#spf-sender-policy-framework)

The Sender Policy Framework (SPF) protocol allows the owner of a domain name to specify which servers are allowed to send emails from that domain. When a server receives an incoming email, it checks whether the IP address of the sending server is on the list of allowed IPs according to the sender’s SPF record.

In Odoo, the** SPF test is performed on the bounce address** defined under the Alias Domain field found under the database’s General Settings. If using a custom domain as Alias Domain, it is necessary to configure it to be SPF-compliant.

The SPF policy of a domain is set using a TXT record. The way to create or modify this record depends on the provider hosting the DNS zone of the domain name.

If the domain name does not yet have an SPF record, create one using the following input:

```
v=spf1 include:_spf.odoo.com ~all

```

If the domain name** already has an SPF record, the record must be updated**. Do not create a new one, as a domain must have only one SPF record.

Example

 If the TXT record is` v=spf1 include:_spf.google.com~all`, edit it to add` include:_spf.odoo.com`:`v=spf1 include:_spf.odoo.com include:_spf.google.com~all`

 Check the SPF record using a tool like[ MXToolbox SPF Record Check](https://mxtoolbox.com/spf.aspx). The process to create or modify an SPF record depends on the provider hosting the DNS zone of the domain name. The[ most common providers](#email-domain-providers-documentation)and their documentation are listed below.

## DKIM (DomainKeys Identified Mail)[](#dkim-domainkeys-identified-mail)

The DomainKeys Identified Mail (DKIM) allows a user to authenticate emails with a digital signature.

When sending an email, the Odoo email server includes a unique DKIM signature in the headers. The recipient’s server decrypts this signature using the DKIM record in the database’s domain name. If the signature and the key contained in the record match, it proves the message is authentic and has not been altered during transport.

Enabling DKIM is** required** when sending emails** from a custom domain** using the Odoo email server.

### Add a CNAME record for domain[](#add-a-cname-record-for-domain)

To enable DKIM, add a canonical name (CNAME) record to the domain name system (DNS) zone of the domain name:

```
odoo._domainkey IN CNAME odoo._domainkey.odoo.com.

```

If the domain name is* company-name.com*, make sure to create a CNAME record where the CNAME record (key/name) is` odoo._domainkey.company-name.com`, and the canonical name (value/content) is` odoo._domainkey.odoo.com.`. For example, note the differences between each key/value in italics:
Example CNAME record[](#id1) | 

Key
 |  | 

 odoo._domainkey
 |  | 

 Value
 |  | 

 odoo._domainkey.*odoo.com.*
 |  |  | 

OR
 | 

 odoo._domainkey.*dbname*.odoo.com.
 | 

… where* dbname* is the name of the Odoo database.

On most DNS platforms, the DNS provider adds the custom domain (e.g.,*company-name.com*) by default. In this case, the key looks different while the value remains the same:
Example CNAME record with custom domain[](#id2) | 

Key
 |  | 

 odoo._domainkey.*company-name.com*
 | 

… where* company-name.com* is the custom domain.
 | 

Value
 |  | 

 odoo._domainkey.*odoo.com.*
 |  |  | 

OR
 | 

 odoo._domainkey.*dbname*.odoo.com.
 | 

… where* dbname* is the name of the Odoo database.

Note

 If the DNS provider does not add the custom domain by default, make sure to include it.

### Add a CNAME record for subdomain[](#add-a-cname-record-for-subdomain)

If there’s a* subdomain*(e.g.,*marketing* in* marketing*.company-name.com), add a CNAME record to include it for compliance as well:
Example CNAME record with subdomain[](#id3) | 

Key
 |  | 

 odoo._domainkey.*marketing*
 | 

… where* marketing* is the subdomain.
 |  | 

OR
 | 

 odoo._domainkey.marketing.*company-name.com*
 | 

… where* company-name.com* is the custom domain.
 | 

Value
 |  | 

 odoo._domainkey.*odoo.com.*
 |  |  | 

OR
 | 

 odoo._domainkey.*dbname*.odoo.com.
 | 

… where* dbname* is the name of the Odoo database.

### See DNS provider documentation[](#see-dns-provider-documentation)

The way to create or modify a CNAME record depends on the provider hosting the DNS zone of the domain name. The[ most common providers](#email-domain-providers-documentation)and their documentation are listed below.

Check if the DKIM record is valid using a tool like[ MXToolbox DKIM Record Lookup](https://mxtoolbox.com/dkim.aspx). Enter` example.com:odoo` in the DKIM lookup tool, specifying that the selector being tested is* odoo* for the custom domain* example.com*.

## DMARC (Domain-based Message Authentication, Reporting and Conformance)[](#dmarc-domain-based-message-authentication-reporting-and-conformance)

The DMARC record is a protocol that unifies SPF and DKIM. The instructions contained in the DMARC record of a domain name tell the destination server what to do with an incoming email that fails the SPF and/or DKIM check.

Note

 The aim of this documentation is to help** understand the impact DMARC has on the deliverability of emails**, rather than give precise instructions for creating a DMARC record. Refer to a resource like[ DMARC.org](https://dmarc.org/)to set the DMARC record.

There are three DMARC policies:

- 

`p=none`

- 

` p=quarantine`

- 

` p=reject`

` p=quarantine` and` p=reject` instruct the server that receives an email to quarantine that email or ignore it if the SPF or DKIM check fails.

Note

** For the DMARC to pass, the DKIM or SPF check needs to pass** and the domains must be in alignment. If the hosting type is Odoo Online, DKIM configuration on the sending domain is required to pass the DMARC.

Passing DMARC generally means that the email will be successfully delivered. However, it’s important to note that** other factors like spam filters can still reject or quarantine a message**.

`p=none` is used for the domain owner to receive reports about entities using their domain. It should not impact the deliverability.

Example

`_dmarc IN TXT“v=DMARC1;p=none;rua=mailto:postmaster@example.com”`means that aggregate DMARC reports will be sent to` postmaster@example.com`.

## SPF, DKIM and DMARC documentation of common providers[](#spf-dkim-and-dmarc-documentation-of-common-providers)

- 

[OVH DNS](https://docs.ovh.com/us/en/domains/web_hosting_how_to_edit_my_dns_zone/)

- 

[GoDaddy TXT record](https://www.godaddy.com/help/add-a-txt-record-19232)

- 

[GoDaddy SPF, DKIM, or DMARC records](https://www.godaddy.com/help/set-up-spf-dkim-or-dmarc-records-for-my-hosting-email-40810)

- 

[NameCheap](https://www.namecheap.com/support/knowledgebase/article.aspx/317/2237/how-do-i-add-txtspfdkimdmarc-records-for-my-domain/)

- 

[CloudFlare DNS](https://support.cloudflare.com/hc/en-us/articles/360019093151)

- 

[Squarespace DNS records](https://support.squarespace.com/hc/en-us/articles/360002101888-Adding-custom-DNS-records-to-your-Squarespace-managed-domain)

- 

[Azure DNS](https://docs.microsoft.com/en-us/azure/dns/dns-getstarted-portal)

To fully test the configuration, use the[ Mail-Tester](https://www.mail-tester.com/)tool, which gives a full overview of the content and configuration in one sent email. Mail-Tester can also be used to configure records for other, lesser-known providers.

See also

- 

[ Using Mail-Tester to set SPF Records for specific carriers](https://www.mail-tester.com/spf/)

- 

[Magic Sheet - SPF, DKIM and DMARC configuration [PDF]](https://drive.google.com/drive/folders/1TJIXQpdR0VN8UQx5JP7q7vFuAr3e1Q3r)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/email_communication/email_domain.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](azure_oauth.html)|
- [previous](email_servers_outbound.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Communication in Odoo by email](../email_communication.html)»
- [Configure DNS records to send emails in Odoo]()