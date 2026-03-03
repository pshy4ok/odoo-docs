> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/products_prices/ewallets_giftcards.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/products_prices/ewallets_giftcards.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/products_prices/ewallets_giftcards.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/products_prices/ewallets_giftcards.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](loyalty_discount.html)|
- [previous](returns.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Products & Prices](../products_prices.html)»
- [Use eWallets and gift cards]()

# Use eWallets and gift cards[](#use-ewallets-and-gift-cards)

With Odoo, customers can use** eWallets** and** gift cards** for online and in-store shopping.

To enable eWallets and gift cards for eCommerce and Point of Sale (PoS), first enable Discounts, Loyalty & Gift Card under Sales app ‣ Configuration ‣ Settings ‣ Pricing section. Once enabled, go to Sales app ‣ Products ‣ Gift cards & eWallet and Create a new eWallet or gift card program.

## eWallets[](#ewallets)

eWallets allow customers to save credits on their online account and use these credits as a payment method when buying items in an online store or a brick-and-mortar store. eWallets can also be used to centralize multiple[ gift cards](#ewallet-gift-gift-cards).

Before creating an eWallet program, it is necessary to create an eWallet** top-up** product. Top-ups are pre-defined digital credit values added to an eWallet in exchange for its equivalent in real currency. These credits can then be used as a payment method in the eCommerce shop or PoS. Top-up values can be of different amounts.

Example

 A $50 top-up can be bought for $50, and adds that same amount of credits to the eWallet.

To create a top-up product, go to Sales app ‣ Products ‣ Products and Create a new product. On the product template, configure the options as follows:

- 

Product Name: enter a name for the top-up product (for example,`$50 Top-Up`)

- 

Can be Sold: enabled

- 

 Product Type: select Service

- 

 Invoicing Policy: select Prepaid/Fixed Price

- 

 Create on Order: select Nothing

- 

 Sales Price: enter the amount of the top-up

 Note

 In order to have eWallet top-ups of different amounts, create multiple top-up products and modify the Sales Price accordingly.

Once the top-up is created, go to Sales app ‣ Products ‣ Gift cards & eWallet to Create an eWallet program. The following configuration options are available:

- 

Program Name: enter a name for the eWallet program

- 

 Program Type: select eWallet

- 

 eWallet Products: select the eWallet top-up created earlier. Repeat the process if you created top-ups of different amounts.

- 

Email template: select the email template used for the email sent to the customer. To create a new template, click on the field, select Search More, and then click Create.

- 

Currency: select the currency to use for the eWallet program

- 

 Company: select the company for which the program is valid and available

- 

 Available On: select the applications on which the program is valid and available

- 

 Website: select the website on which the program is valid and available. Leave this field empty to include all websites.

- 

Point of Sale: select the PoS in which the program is valid and available. Leave this field empty to include all PoS.

Once the program is configured, click the Generate eWallet button in the upper-left corner to generate eWallets. eWallets can be generated based on Customers and/or Customer Tags. The quantity is automatically adapted according to the Customers and Customer Tags selected. Then, set the eWallet value. Finally, set the Valid Until period if applicable.

Generated eWallets can be accessed through the eWallets smart button in the upper-right corner. From there,Send or Share the eWallets via email or a URL link.

Click on an eWallet to change the Expiration Date,Partner, or Balance. The Code of an eWallet* cannot* be changed, deleted, or duplicated.

## Gift cards[](#gift-cards)

Gift cards can be purchased by customers, and in turn used as a payment method upon checkout at an eCommerce shop or PoS.

Before creating a new gift card program, it is necessary to first create gift cards as products. To do so, go to Sales app ‣ Products ‣ Products and Create a product. On the product template, configure the options as follows:

- 

Product Name: enter a name for the gift card product

- 

 Can be Sold: enabled

- 

 Product Type: select Service

- 

 Invoicing Policy: select Prepaid/Fixed Price

- 

 Create on Order: select Nothing

- 

 Sales Price: enter the amount of the gift card

 Note

 In order to have gift cards of different amounts, create multiple gift card products and modify the Sales Price accordingly.

Once the gift card product is created, go to Sales app ‣ Products ‣ Gift cards & eWallet to Create a gift card program. The following configuration options are available:

- 

Program Name: enter a name for the gift card program

- 

 Program Type: select Gift Card

- 

 Gift Card Products: select the gift card product created earlier. Repeat the process if you created gift card products of different amounts.

- 

Email template: select the default Gift Card: Gift Card Information template, or create a new template by clicking on the field, selecting Search More, and then clicking Create.

- 

Print Report: select Gift Card

- 

 Currency: select the currency to use for the gift card program

- 

 Company: select the company for which the program is valid and available

- 

 Available On: select the applications on which the program is valid and available

- 

 Website: select the website on which the program is valid and available. Leave this field empty to include all websites.

- 

Point of Sale: select the PoS in which the program is valid and available. Leave this field empty to include all PoS.

Once the program is configured, click the Generate Gift Cards button in the upper-left corner to generate gift cards. Gift cards can be generated either for Anonymous Customers or Selected Customers. Set the Quantity to generate for Anonymous Customers, or select the Customers and/or Customer Tags for Selected Customers. Then, set the Gift Card value. Finally, set the Valid Until period if applicable.

Generated gift cards can be accessed through the Gift Cards smart button in the upper-right corner. From there,Send or Share the gift cards via email or a URL link.

Click on a gift card to change the Expiration Date,Partner, or Balance. The Code of a gift card* cannot* be changed, deleted, or duplicated.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/products_prices/ewallets_giftcards.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](loyalty_discount.html)|
- [previous](returns.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Products & Prices](../products_prices.html)»
- [Use eWallets and gift cards]()