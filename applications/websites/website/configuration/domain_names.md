> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/configuration/domain_names.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/configuration/domain_names.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/configuration/domain_names.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/configuration/domain_names.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/configuration/domain_names.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/configuration/domain_names.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/configuration/domain_names.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/configuration/domain_names.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/configuration/domain_names.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/configuration/domain_names.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/configuration/domain_names.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/configuration/domain_names.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/configuration/domain_names.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/configuration/domain_names.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/configuration/domain_names.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/configuration/domain_names.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/configuration/domain_names.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/configuration/domain_names.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/configuration/domain_names.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/configuration/domain_names.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/configuration/domain_names.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](address_autocomplete.html)|
- [previous](../configuration.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Domain names]()

# Domain names[](#domain-names)

Domain names are text-based addresses identifying online locations, such as websites. They provide a more memorable and recognizable way for people to navigate the internet than numerical IP addresses.

**Odoo Online** and** Odoo.sh** databases use a** subdomain** of the` odoo.com`** domain** by default (e.g.,`mycompany.odoo.com`).

However, you can use a custom domain name instead by[ registering a free domain name](#domain-name-register)(only available for Odoo Online databases) or by[ configuring a domain name you already own](#domain-name-existing).

See also

- 

[ Odoo Tutorials: Register a free domain name [video]](https://www.odoo.com/slides/slide/register-a-free-domain-name-1663)

- 

[Magic Sheet - Website domain configuration [PDF]](https://drive.google.com/drive/folders/1sXbp7sC6TKG2v-8hcRAMhA6ftKmRxba_)

## Register a free domain name with Odoo[](#register-a-free-domain-name-with-odoo)

To register a one-year free domain name for your Odoo Online database, sign in to your account and go to the[ database manager](https://www.odoo.com/my/databases). Click the**(gear) button next to the database name and select** Domain Names.

Search for the desired domain name and check its availability.

Tip

 Ensure the Website app is installed if the domain name registration option does not appear.

Select the desired domain name, fill in the Domain Owner form, and click Register. The chosen domain name is directly linked to the database.

Next, you should[ map your domain name to your Odoo website](#domain-name-website-map).

Important

 A verification email from` noreply@domainnameverification.net` will be sent to the email address provided in the Domain Owner form. It is essential to verify your email address to keep the domain active and receive the renewal quote before expiration.

The domain name registration is free for the first year. After this period, Odoo will continue to manage the domain in partnership with** Gandi.net**, the domain name registrar, and you will be charged[ Gandi.net’s renewal rate](https://www.gandi.net/en/domain). Odoo sends a renewal quotation every year to the email address mentioned in the Domain Owner form several weeks before the expiration date of the domain. The domain is renewed automatically when the quotation is confirmed.

Note

- 

 The offer is only available for** Odoo Online** databases.

- 

The offer is limited to** one** domain name per client.

- 

The offer is limited to the registration of a** new** domain name.

- 

The offer is available to* One App Free* plans. Ensure that your website contains enough original content for Odoo to verify that your request is legitimate and respects[ Odoo’s Acceptable Use Policy](https://www.odoo.com/acceptable-use). Given the high number of requests, it can take Odoo several days to review them.

### DNS records[](#dns-records)

To manage your free domain name DNS records, open the[ database manager](https://www.odoo.com/my/databases), click the**(gear) button next to the database name, select** Domain Names, and click DNS.

- 

A: the A record holds the IP address of the domain. It is automatically created and** cannot** be edited or deleted.

- 

CNAME: CNAME records forward one domain or subdomain to another domain. One is automatically created to map the` www.`subdomain to the database. If the database is renamed, the CNAME record** must** also be renamed.

- 

MX: MX records instruct servers on where to deliver emails.

- 

TXT: TXT records can be used for different purposes (e.g., to verify domain name ownership).

Any modification to the DNS records can take up to** 72 hours** to propagate worldwide on all servers.

Note

[ Contact Odoo support](https://www.odoo.com/help)if you need assistance to manage your domain name.

### Mailbox[](#mailbox)

The one-year free domain name offer does** not** include a mailbox. There are two options to link your domain name with a mailbox.

#### Use a subdomain[](#use-a-subdomain)

You can create a subdomain (e.g.,`subdomain.yourdomain.com`) to use as an alias domain for the database. It allows users to create records in the database from emails received on their` email@subdomain.yourdomain.com` alias.

To do so, open the[ database manager](https://www.odoo.com/my/databases), click the**(gear) button next to the database name and select** Domain Names. Click DNS, then Add DNS record and select CNAME. Next, enter the desired subdomain in the Name field (e.g.,`subdomain`), the original database domain with a period at the end (e.g.,`mycompany.odoo.com.`) in the Content field, and click Add record.

Then, add the alias domain as your* own domain* by clicking Use my own domain, entering the alias domain (e.g.,`subdomain.yourdomain.com`), clicking Verify, and then I confirm, it’s done.

Finally, go to your database and open the Settings. Under the Alias Domain field, enter the alias domain (e.g.,`subdomain.yourdomain.com`), click Create, and then Save.

#### Use an external email provider[](#use-an-external-email-provider)

To use an external email provider, you should configure an MX record. To do so, open the[ database manager](https://www.odoo.com/my/databases), click the**(gear) button next to the database name and select** Domain Names. Click DNS, then Add DNS record and select MX. The values you should enter for the Name,Content, and Priority fields depend on the external email provider.

See also

- 

[ Google Workspace: MX record values](https://support.google.com/a/answer/174125?hl=en)

- 

[Outlook and Exchange Online: Add an MX record for email](https://learn.microsoft.com/en-us/microsoft-365/admin/get-help-with-domains/create-dns-records-at-any-dns-hosting-provider?view=o365-worldwide#add-an-mx-record-for-email-outlook-exchange-online)

##### Google Workspace[](#google-workspace)

To use your free domain name on Gmail, register to[ Google Workspace](https://workspace.google.com).

During the registration process, select Set up using your existing domain when asked to Choose a way to set up your account, and enter your domain (e.g.,`yourdomain.com`) when asked What’s your business’s domain name?.

###### Domain ownership verification[](#domain-ownership-verification)

- 

Sign in to Google Workspace. When asked to verify you own your domain, click Switch to manual verification.

- 

Select` gandi.net` as the Domain host and click Continue.

- 

Copy the content of the Value field under TXT record. Leave the window open.

- 

Open the[ database manager](https://www.odoo.com/my/databases), click the**(gear) button next to the database name and select** Domain Names. Click DNS, then Add DNS record and select TXT.

- 

Enter`@`in the Name field, paste the Value provided by Google in the Content field, and click Add record.

- 

Go back to Google Workspace, tick the box at the bottom, and click Confirm.

See also

[ Google Workspace Admin Help: Verify your domain with a TXT record](https://support.google.com/a/answer/16018515)

###### Redirect emails to Gmail[](#redirect-emails-to-gmail)

- 

Open the[ database manager](https://www.odoo.com/my/databases), click the**(gear) button next to the database name and select** Domain Names. Click DNS, then Add DNS record, and select MX.

- 

Enter`@`in the Name field,`1` in the Priority field,`smtp.google.com.`in the Content field, and click Add record.

- 

Open the[ Google Workspace Admin console](https://admin.google.com/ac/domains/manage), click Activate Gmail for your domain, and follow the steps.

See also

[ Google Workspace Admin Help: Set up MX records for Google Workspace](https://support.google.com/a/answer/16004259)

## Configure an existing domain name[](#configure-an-existing-domain-name)

If you already have a domain name, you can use it for your Odoo website.

Warning

 To avoid potential[ SSL certificate validation](#domain-name-ssl)issues, it is strongly recommended to follow these five steps, in the specified order:

- 

Set up[ URL redirections](../structure/pages.html#website-pages-url-redirection)before transferring the domain name to preserve the website’s SEO.

- 

[Add a CNAME record.](#domain-name-cname)

- 

[Redirect your naked domain name.](#domain-name-naked)(This step is optional, but recommended.)

- 

[Map your domain name to your Odoo database.](#domain-name-db-map)

- 

[Map your domain name to your Odoo website.](#domain-name-website-map)

### Add a CNAME record[](#add-a-cname-record)

Adding a CNAME record to forward your domain name to the address of your Odoo database is required.

The CNAME record’s target address should be your database’s address as defined at its creation (e.g.,`mycompany.odoo.com`).

The CNAME record’s target address should be the project’s main address, which can be found on Odoo.sh by going to Settings ‣ Project Name, or a specific branch (production, staging or development) by going to Branches ‣ select the branch ‣ Settings ‣ Custom domains, and clicking How to set up my domain?. A message indicates which address your CNAME record should target.

The specific instructions depend on your DNS hosting service.

See also

- 

[ GoDaddy: Add a CNAME record](https://www.godaddy.com/help/add-a-cname-record-19236)

- 

[Namecheap: How to create a CNAME record for your domain](https://www.namecheap.com/support/knowledgebase/article.aspx/9646/2237/how-to-create-a-cname-record-for-your-domain)

- 

[OVHcloud: Add a new DNS record](https://docs.ovh.com/us/en/domains/web_hosting_how_to_edit_my_dns_zone/#add-a-new-dns-record)

- 

[Cloudflare: Manage DNS records](https://developers.cloudflare.com/dns/manage-dns-records/how-to/create-dns-records/)

### Redirect a naked domain[](#redirect-a-naked-domain)

Note

 Although optional, completing this step is advised.

To let visitors use your naked domain name(a domain name without any subdomains or prefixes)(`yourdomain.com`), creating a 301 redirect(a permanent redirect from one URL to another)to` www.yourdomain.com` is required:

- 

from` http://yourdomain.com` to` https://www.yourdomain.com`, and

- 

 from` https://yourdomain.com` to` https://www.yourdomain.com`.

The specific instructions depend on your DNS hosting service. However, not all of them offer to redirect a naked domain with a secure HTTPS connection. If you encounter any issue, we recommend[ using Cloudflare](#domain-name-naked-cloudflare).

#### Using Cloudflare to secure and redirect a naked domain[](#using-cloudflare-to-secure-and-redirect-a-naked-domain)

- 

[Sign up and log in to Cloudflare](https://dash.cloudflare.com/sign-up).

- 

Enter your domain name on[ Cloudflare’s dashboard](https://dash.cloudflare.com/login)and select Quick scan for DNS records.

- 

Choose a plan (the free plan is sufficient).

- 

Follow Cloudflare’s instructions and recommendations to complete the activation.

- 

Add a CNAME record to redirect your naked domain (`yourdomain.com`) to the` www` subdomain (e.g.,`www.yourdomain.com`) by clicking DNS in the navigation menu, then clicking the Add record button, and using the following configuration:

  - 

Type: CNAME

  - 

 Name:`@`(or` yourdomain.com`)

  - 

Target: e.g.,`www.yourdomain.com`

  - 

 Proxy status: Proxied

- 

 Add another second CNAME record to redirect the` www` subdomain (e.g.,`www.yourdomain.com`) to your database address (e.g.,`mycompany.odoo.com`) using the following configuration:

  - 

Type: CNAME

  - 

 Name: e.g.,`www.yourdomain.com`

  - 

 Target: e.g.,`mycompany.odoo.com`

  - 

 Proxy status: DNS only

- 

 Define a redirect rule to permanently redirect (301) your naked domain (e.g.,`yourdomain.com`) to both` http://`and` https://`by going to Rules ‣ Create rule ‣ Products, and clicking Create a Rule under Redirect Rules:

  - 

Enter any Rule name.

  - 

Under the If incoming requests match…section, select Custom filter expression and use the following configuration:

    - 

Field: Hostname

    - 

 Operator: equals

    - 

 Value: e.g.,`yourdomain.com`

  - 

 Under the Then…section, use the following configuration:

    - 

Type: Dynamic

    - 

 Expression: e.g.,`concat("https://www.yourdomain.com",http.request.uri.path)`

    - 

Status code: 301

    - 

 Preserve query string: enabled

- 

 Go to SSL/TLS and set the encryption mode to Full.

### Map a domain name to an Odoo database[](#map-a-domain-name-to-an-odoo-database)

Warning

 Ensure you have[ added a CNAME record](#domain-name-cname)to your domain name’s DNS** before** mapping your domain name to your Odoo database.

Failing to do so may prevent the validation of the[ SSL certificate](#domain-name-ssl)and could result in a* certificate name mismatch* error. Web browsers often display this as a warning, such as*“Your connection is not private”*.

If you encounter this error after mapping the domain name to your database, wait up to five days, as the validation may still happen. If not, you can[ submit a support ticket](https://www.odoo.com/help-form), including screenshots of your CNAME records.

Open the[ database manager](https://www.odoo.com/my/databases), click the**(gear) button next to the database name, select** Domain Names, and click Use my own domain. Then, enter the domain name (e.g.,`www.yourdomain.com`), click Verify and I confirm, it’s done.

On Odoo.sh, go to Branches ‣ select your branch ‣ Settings ‣ Custom domains, type the domain name to add, then click Add domain.

See also

[ Odoo.sh branches: settings tab](../../../../administration/odoo_sh/getting_started/branches.html#odoo-sh-branches-tabs-settings)

#### SSL encryption (HTTPS protocol)[](#ssl-encryption-https-protocol)

**SSL encryption** allows visitors to navigate a website through a secure connection, which appears as the* https://*protocol at the beginning of a web address rather than the non-secure* http://*protocol.

Odoo generates a separate SSL certificate for each domain[ mapped to a database](#domain-name-db-map)using[ Let’s Encrypt’s certificate authority and ACME protocol](https://letsencrypt.org/how-it-works/).

Note

- 

 Certificate generation may take up to 24 hours.

- 

Several attempts to validate your certificate are made for five days after you map your domain name to your database.

- 

If you use another service, you can keep using it or change to Odoo’s.

Important

 No SSL certificate is generated for naked domains(domain names without any subdomains or prefixes).

#### Web base URL of a database[](#web-base-url-of-a-database)

Note

 If the Website app is installed on your database, skip this section and continue from the[ Map a domain name to a website](#domain-name-website-map)section.

The* web base URL* or root URL of a database affects your main website address and all the links sent to your customers (e.g., quotations, portal links, etc.).

To make your custom domain name the* web base URL* of your database, access your database using your custom domain name and log in as an administrator(a user part of the Settings access right group under Administration).

Important

 If you access your database with the original Odoo address (e.g.,`mycompany.odoo.com`), the* web base URL* of your database will be updated accordingly. To prevent the automatic update of the* web base URL* when an administrator logs in to the database, activate the[ developer mode](../../../general/developer_mode.html#developer-mode), go to Settings ‣ Technical ‣ System Parameters ‣ New, and enter` web.base.url.freeze` as the Key and` True` as the Value.

Note

 You can also set the web base URL manually. To do so, activate the[ developer mode](../../../general/developer_mode.html#developer-mode), go to Settings ‣ Technical ‣ System Parameters, and search for the` web.base.url` key (create it if necessary) and enter the full address of your website as the value (e.g.,`https://www.yourdomain.com`). The URL must include the protocol` https://`(or` http://`) and* not* end with a slash (`/`).

### Map a domain name to an Odoo website[](#map-a-domain-name-to-an-odoo-website)

Mapping your domain name to your website is different than mapping it to your database:

- 

It defines your domain name as the main one for your website, helping search engines to index your website correctly.

- 

It defines your domain name as the base URL for your database, including portal links sent by email to your customers.

- 

If you have multiple websites, it maps your domain name to the appropriate website.

Go to Website ‣ Configuration ‣ Settings. If you have multiple websites, select the one you want to configure. In the Domain field, enter the address of your website (e.g.,`https://www.yourdomain.com`) and Save.

Warning

 Mapping your domain name to your Odoo website prevents Google Search from indexing your original database address (e.g.,`mycompany.odoo.com`).

If both addresses are already indexed, it may take some time before the indexation of the second address is removed from Google Search. You can use the[ Google Search Console](https://search.google.com/search-console/welcome)to fix the issue.

Note

 If you have multiple websites and companies on your database, make sure to select the right Company under Website ‣ Configuration ‣ Settings. Doing so indicates Odoo which URL to use as the[ base URL](#domain-name-web-base-url)according to the company in use.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/configuration/domain_names.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](address_autocomplete.html)|
- [previous](../configuration.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Domain names]()