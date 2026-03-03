> Source: https://www.odoo.com/documentation/19.0/applications/websites/ecommerce/configuration/customer_accounts.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/ecommerce/configuration/customer_accounts.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/ecommerce/configuration/customer_accounts.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/ecommerce/configuration/customer_accounts.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/ecommerce/configuration/customer_accounts.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/ecommerce/configuration/customer_accounts.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/ecommerce/configuration/customer_accounts.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/ecommerce/configuration/customer_accounts.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/ecommerce/configuration/customer_accounts.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/ecommerce/configuration/customer_accounts.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/ecommerce/configuration/customer_accounts.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/ecommerce/configuration/customer_accounts.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/ecommerce/configuration/customer_accounts.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/ecommerce/configuration/customer_accounts.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/ecommerce/configuration/customer_accounts.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/ecommerce/configuration/customer_accounts.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/ecommerce/configuration/customer_accounts.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/ecommerce/configuration/customer_accounts.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/ecommerce/configuration/customer_accounts.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/ecommerce/configuration/customer_accounts.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/ecommerce/configuration/customer_accounts.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](b2b_b2c.html)|
- [previous](prices.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [eCommerce](../../ecommerce.html)»
- [Configuration](../configuration.html)»
- [Customer accounts]()

# Customer accounts[](#customer-accounts)

Using customer accounts for an e-commerce enables you to[ manage customers](#ecommerce-customer-accounts-account-creation), control access to the[ shop](#ecommerce-customer-accounts-shop-access), the[ checkout](#ecommerce-customer-accounts-checkout-access), or the[ customer portal](../../../general/users/user_portals/portal_access.html), and support both[ B2B and B2C operations](b2b_b2c.html).

After logging in, customers can access their[ customer portal](../../../general/users/user_portals.html)by clicking their username in the top-right corner of the screen and selecting My Account. From there, they can view all their documents in one place, such as quotations, orders, invoices, and more.

Tip

 The customer account page can be customized with building blocks and other features through the[ website editor](../../website/web_design.html).

## Customer account creation[](#customer-account-creation)

You can choose whether customer accounts and document access are available to everyone or restricted to invited users only. To do so, go to Website ‣ Configuration ‣ Settings, and navigate to the General section. Under Customer Account, select one of the following options:

- 

On invitation: Customers can only create an account if the website owner sends them an invitation.

- 

Free sign up: Every website visitor can create an account and sign in. They will get access to the[ portal](../../../general/users/user_portals.html)by default.

To send an email invitation to a customer:

- 

Go to Website ‣ eCommerce ‣ Customers.

- 

Select a customer or click New to create one, ensuring an Email address is set.

- 

Click the**(Actions)icon next to the record’s name at the top-left and select Grant portal access.

- 

In the Portal Access Management pop-up, click Grant Access to send the invitation.

Tip

 To invite multiple customers at once, switch to the customers** List view, select several customers, click the** Actions button, and select Grant portal access.

Once done, the customer(s) receive an email confirming their account creation, including instructions on setting a password and activating their account.

Note

- 

 When selecting the Free sign up, a clickable Don’t have an account?link appears under the login form on the website.

- 

The On invitation option is especially useful for[ B2B](b2b_b2c.html#ecommerce-b2b-b2c-prices)businesses that prefer to keep[ prices hidden](prices.html#ecommerce-prices-hide-prices)on the website and grant access only to invited customers.

Tip

 It is possible to configure a website form with a Create a Customer[ action](../../website/web_design/building_blocks.html#website-building-blocks-action)to automatically create a customer record in the backend when filled in.

## Access restriction[](#access-restriction)

Once a customer account is created, it is still possible to adjust the access rights either globally or for individual users:

- 

[Revoke access or re-invite a customer](../../../general/users/user_portals/portal_access.html)using the related buttons in the Portal Access Management pop-up.

- 

Restrict[ access to the shop](#ecommerce-customer-accounts-shop-access);

- 

Decide whether customers need to create an account to[ complete the checkout](#ecommerce-customer-accounts-checkout-access).

Tip

 It is also possible to define the types of documents customers have access to. To do so, click your username in the upper-right corner of the website, select My Account and open the[ website builder](../../website/web_design.html). On the Style tab, enable or disable access to specific documents as needed.

### Shop access[](#shop-access)

To restrict access to the entire online shop for users who are not logged-in, go to Website ‣ Configuration ‣ Settings, scroll to the eCommerce section and under Ecommerce Access, select Logged in users. Select All users if the shop should be visible to every website visitor.

Tip

 To restrict access to the shop’s pricing, use[ pricelists](prices.html#ecommerce-prices-pricelists)with[ country groups](prices.html#ecommerce-prices-country-groups).

### Checkout access[](#checkout-access)

To allow customers to checkout as guests or force them to sign in/create an account, go to Website ‣ Configuration ‣ Settings, scroll down to the eCommerce section, and configure the Sign in/up at checkout setting. The following options are available:

- 

Optional: Customers can check out as guests and register later via the order confirmation email to track their order.

- 

Disabled: Customers can checkout as guests without creating an account.

- 

Mandatory: Customers must sign in or create an account at the[ Order summary](../checkout.html#ecommerce-checkout-review-order)step to complete their purchase.

Note

- 

 Settings are specific to each website, allowing you to configure a B2C website with guest checkout and a B2B website that requires customers to sign in.

- 

To use the[ wishlist](../ecommerce_design/additional_features.html#ecommerce-products-additional-features-wishlists)feature, customers must create an account to save their favorite items for later.

## Multi-website account[](#multi-website-account)

When managing multiple websites, it is possible to make customer accounts available across* all* websites, allowing each customer to use a single account. To do so, go to Website ‣ Configuration ‣ Settings, in the General section, enable the Shared Customer Accounts option.

Note

 When operating both[ B2B and B2C online shops](b2b_b2c.html#ecommerce-b2b-b2c-multiple-websites), it is recommended to use separate websites for each business model.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/ecommerce/configuration/customer_accounts.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](b2b_b2c.html)|
- [previous](prices.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [eCommerce](../../ecommerce.html)»
- [Configuration](../configuration.html)»
- [Customer accounts]()