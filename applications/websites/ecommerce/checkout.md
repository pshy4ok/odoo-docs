> Source: https://www.odoo.com/documentation/19.0/applications/websites/ecommerce/checkout.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/ecommerce/checkout.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/ecommerce/checkout.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/ecommerce/checkout.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/ecommerce/checkout.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/ecommerce/checkout.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/ecommerce/checkout.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/ecommerce/checkout.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/ecommerce/checkout.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/ecommerce/checkout.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/ecommerce/checkout.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/ecommerce/checkout.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/ecommerce/checkout.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/ecommerce/checkout.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/ecommerce/checkout.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/ecommerce/checkout.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/ecommerce/checkout.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/ecommerce/checkout.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/ecommerce/checkout.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/ecommerce/checkout.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/ecommerce/checkout.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](shipping.html)|
- [previous](ecommerce_design/additional_features.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [eCommerce](../ecommerce.html)»
- [Ordering and checkout]()

# Ordering and checkout[](#ordering-and-checkout)

Odoo eCommerce provides several options to organize the ordering and checkout process. It offers different[ order button](#ecommerce-checkout-order-buttons)options and sequential[ checkout steps](#ecommerce-checkout-steps), some of which support additional features. The related buttons and checkout pages can be customized using the[ website editor](../website/web_design.html).

## Order buttons[](#order-buttons)

To customize the ordering process in Odoo eCommerce, you can:

- 

change the[ Add to Cart](#ecommerce-checkout-add-to-cart)button’s behavior;

- 

replace it with a[ customized](#ecommerce-checkout-prevent-sale)button;

- 

add a[ Buy now](#ecommerce-checkout-buy-now)button.

### Add to cart options[](#add-to-cart-options)

#### Default add to cart behavior[](#default-add-to-cart-behavior)

When clicking the Add to cart button, different actions can be triggered. To configure them, go to Website ‣ Configuration ‣ Settings, scroll down to the eCommerce section, and select one of the following options for the Add to cart feature:

- 

Stay on Product Page: The customer can choose if they want to Add to cart and continue shopping or Go to the Checkout.

- 

Go to cart: The customer is immediately redirected to the cart.

#### Button customization[](#button-customization)

You can replace the Add to Cart button with a Contact Us button, which redirects users to the default contact form.

Note

 Removing the ability to add products to the cart is often used by businesses that want to display an online catalog but cannot share prices publicly (e.g., to offer custom or variable pricing).

To display the Contact Us button and a note saying` Not Available For Sale`, you need to[ hide prices](configuration/prices.html#ecommerce-prices-hide-prices)on the product page. When the customer clicks the Contact Us button, they are redirected to the contact form where the Subject field is already auto-filled with the requested product’s name.

Note

 The Contact Us button label, URL, and the* Not Available For Sale* text beneath the product title and description can be modified on the product’s page while in Edit mode.

#### Additional add to cart buttons[](#additional-add-to-cart-buttons)

You can add additional Add to Cart buttons and link them to specific products on any website page.

To add them, open the website editor and place the Add to Cart Button inner content building block. Once placed, click the button, scroll to the Add to Cart Button section, and configure the following:

- 

Product: Select the product to link the button with.

- 

Action: Choose if it should be an Add to Cart or[ Buy Now](#ecommerce-checkout-buy-now)button.

Note

- 

 If the product has variants, either choose one or leave the option on Visitor’s Choice, which prompts the customer to select a variant and then Add to Cart and continue shopping or Go to Checkout.

- 

The default Add to Cart button does not offer those options, but its label can be changed.

Tip

 In the website editor, it is also possible to show or hide the**(cart) icon in the page’s header. Click the header and then the**(cart) button next to the Show Empty option under the Style tab.

### Buy now[](#buy-now)

To let customers choose to go to the[ Order summary](#ecommerce-checkout-review-order)step directly, you can add an additional Buy now button. To do so, go to any product’s page, open the website editor, go to the Style tab, and click the** Buy Now button next to the Purchase Options.

### Reorder products[](#reorder-products)

Customers can reorder items from a previous sales order:

- 

from their customer portal, using the Order Again button. All products from the selected order are automatically added to the cart, and customers can then Remove any items they don’t want to reorder.

- 

from the cart, by clicking Quick reorder at the[ Order summary step](#ecommerce-checkout-review-order). Customers can then adjust quantities as needed and click the**(cart)button next to the product(s) they want to reorder.

## Checkout steps[](#checkout-steps)

During the checkout process, customers are taken through the following steps:

- 

[Order summary](#ecommerce-checkout-review-order)

- 

[Address and delivery](#ecommerce-checkout-delivery)

- 

[Extra info (if enabled)](#ecommerce-checkout-extra-step)

- 

[Payment](#ecommerce-checkout-payment)

- 

[Order confirmation](#ecommerce-checkout-order-confirmation)

Each step can be customized using the website editor by adding[ building blocks](../website/web_design/building_blocks.html)or opening the Style tab to enable various checkout options.

Note

 Content added through building blocks is** specific** to each step.

Tip

 Restrict access to the[ shop](configuration/customer_accounts.html#ecommerce-customer-accounts-shop-access)and[ checkout](configuration/customer_accounts.html#ecommerce-customer-accounts-checkout-access)for specific customers, e.g., in a[ B2B](configuration/b2b_b2c.html)business setup.

### Order summary[](#order-summary)

The Order summary step allows customers to see the items they added to their cart, adjust quantities,Remove products, and[ reorder products from a previous order](#ecommerce-checkout-reorder). Information related to the product prices and taxes applied are also displayed. Customers can then click the Checkout button to continue to the[ Address and delivery](#ecommerce-checkout-delivery)step.

Open the website editor to[ enable](#ecommerce-checkout-customize-steps)checkout options such as:

- 

Suggested Accessories: to showcase[ accessory products](configuration/products.html#ecommerce-products-cross-upselling);

- 

Promo Code: to allow customers to redeem[ gift cards](../../sales/sales/products_prices/ewallets_giftcards.html#ewallet-gift-gift-cards)or apply[ discount codes](../../sales/sales/products_prices/loyalty_discount.html);

- 

Add to Wishlist:[Enable wishlists](ecommerce_design/additional_features.html#ecommerce-products-additional-features-wishlists)to allow signed-in users to remove a product from their cart and add it to their wishlist using the Save for later option.

Note

- 

 If a[ fiscal position](../../finance/accounting/taxes/fiscal_positions.html)is detected automatically, the product tax is determined based on the customer’s IP address.

- 

If the installed[ payment provider](../../finance/payment_providers.html)supports[ express checkout](../../finance/payment_providers.html#payment-providers-express-checkout), a dedicated button is displayed, allowing customers to go straight from the cart to the confirmation page without filling out the contact form.

### Address and delivery[](#address-and-delivery)

Once they have reviewed their order:

- 

Unsigned-in customers are prompted to Sign in or enter their Email address, along with their delivery address and phone details;

- 

Signed-in customers can select the appropriate Delivery address.

They can then[ choose a delivery method](shipping.html), select or enter their Billing Address(or toggle the Same as delivery address switch if the billing and delivery addresses are identical), and click Confirm to proceed to the next step.

Tip

- 

 For B2B customers, you can also[ enable](#ecommerce-checkout-customize-steps)optional[ B2B fields](configuration/b2b_b2c.html#ecommerce-b2b-b2c-b2b-fields)in the website editor.

- 

You can add a checkbox for users without an account to sign up for a newsletter. To do so, go to Website ‣ Configuration ‣ Settings, scroll down to the eCommerce section, enable the Newsletter feature, and select a Newsletter List.

### Extra info[](#extra-info)

You can add an Extra Info step in the checkout process to collect additional customer information through an online form, which is then included in the[ sales order](order_handling.html#ecommerce-handling-sales). To do so,[enable](#ecommerce-checkout-customize-steps)the Extra Step option in the website editor. The form can be[ customized](../website/web_design/building_blocks.html#website-building-blocks-form)as needed.

### Payment[](#payment)

At the Payment step, customers can Choose a payment method, enter their payment details, and click Pay now.

To make payment methods available to customers, configure and enable one or more[ payment provider(s)](../../finance/payment_providers.html). To do so, go to Website ‣ Configuration ‣ Payment Providers,Activate the relevant payment provider, and[ configure](../../finance/payment_providers.html#payment-providers-add-new)it.

Tip

 The options displayed at checkout depend on the active payment providers, the enabled[ payment methods](../../finance/payment_providers.html#payment-providers-payment-methods), the[ customer’s country and currency](../../finance/payment_providers.html#payment-providers-currencies-countries), and, optionally, the[ maximum amount](../../finance/payment_providers.html#payment-providers-maximum-amount)set for the provider.

To display an[ availability](../../finance/payment_providers.html#payment-providers-availability)report for payment providers and payment methods and help diagnose potential availability issues on the payment form, enable the[ developer mode](../../general/developer_mode.html#developer-mode)and click the**(bug)icon.

#### Terms and conditions[](#terms-and-conditions)

To require customers to agree to the[ terms and conditions](../../finance/accounting/customer_invoices/terms_conditions.html)before payment, open the website editor and toggle the Accept Terms switch in the Style tab.

#### eWallets and gift cards[](#ewallets-and-gift-cards)

Customers can pay with an eWallet or gift card during checkout. To offer these options, go to Website ‣ Configuration ‣ Settings and enable Discounts, Loyalty & Gift Card in the eCommerce section. Then, go to Website ‣ eCommerce ‣ Gift cards & eWallet and[ create a gift card and/or eWallet program](../../sales/sales/products_prices/ewallets_giftcards.html).

### Order confirmation[](#order-confirmation)

The final step of the checkout process is the Order confirmation, which provides a summary of the customer’s purchase details. A sales order is automatically created in the backend. Enable the[ Automatic Invoice](order_handling.html#ecommerce-handling-invoices)setting to automatically send an invoice to the customer.

See also

[ Order handling](order_handling.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/ecommerce/checkout.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](shipping.html)|
- [previous](ecommerce_design/additional_features.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [eCommerce](../ecommerce.html)»
- [Ordering and checkout]()