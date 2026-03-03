> Source: https://www.odoo.com/documentation/19.0/applications/hr/referrals/rewards.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/referrals/rewards.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/referrals/rewards.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/referrals/rewards.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/referrals/rewards.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/referrals/rewards.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/referrals/rewards.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/referrals/rewards.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/referrals/rewards.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/referrals/rewards.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/referrals/rewards.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/referrals/rewards.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/referrals/rewards.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/referrals/rewards.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/referrals/rewards.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/referrals/rewards.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/referrals/rewards.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/referrals/rewards.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/referrals/rewards.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/referrals/rewards.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/referrals/rewards.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](alerts.html)|
- [previous](points.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Referrals](../referrals.html)»
- [Rewards]()

# Rewards[](#rewards)

After employees have successfully earned referral points, they can exchange their points by purchasing rewards in Odoo’s** Referrals** application. Rewards** must** be[ created and configured](#referrals-create)before employees can[ redeem points for rewards](#referrals-redeem).

## Create rewards[](#create-rewards)

Rewards are the only configurations needed when setting up the** Referrals** application.

Important

 Only users with[ Administrator rights](../../general/users/access_rights.html)for the** Recruitment** application can create or modify rewards.

To add rewards, navigate to Referrals app ‣ Configuration ‣ Rewards. Click New, and a reward form loads. Enter the following information on the form:

- 

Product Name: Enter the name as it should appear for the reward. This field is required.

- 

Cost: Enter the amount of points required to redeem the reward.

- 

Company: Select the company the reward is configured for using the drop-down menu. If a reward is available for multiple companies, each company** must** configure a reward for their specific company. This field** only** appears in multi-company databases; if this field appears, it is required.

Example

 A database set up for three different companies offers a gift card as a reward. In the database, there are three separate rewards listed for a gift card, one for each of the three companies.

- 

Gift Responsible: Select the person responsible for procuring and delivering the reward to the recipient using the drop-down menu. This person is alerted when the reward is bought in the** Referrals** app, so they know when to deliver the reward to the recipient.

- 

Photo: Add a photo of the reward, which appears on the rewards page.

- 

Description tab: Type in the description for the reward. This is visible on the reward card, beneath the title. This field is required.

Important

 It is advised to enter a Cost and add a Photo. If a cost is not entered, the default cost is listed as zero, which would list the reward as free in the reward shop. If a photo is not selected, a placeholder icon is displayed on the rewards page.

## Redeem rewards[](#redeem-rewards)

In order to redeem a reward, points must be earned. These points can then be used to purchase a reward.

To purchase a reward, click the Rewards button on the main Referrals dashboard. All the configured rewards are listed in individual reward cards.

The required point amount needed to purchase a reward is listed in the top-right corner of the card.

If the user has enough points to purchase a reward, a** Buy button appears at the bottom of the reward card. If they do not have enough points for a reward, the reward card displays You need another (x) points to buy this, instead of a** Buy button.

Click the** Buy button on a reward to purchase it. A* Confirmation* pop-up window appears, asking if the user is sure they want to purchase the reward. Click Ok to purchase the item, or Cancel to close the window, and cancel the purchase.

After Ok is clicked, the pop-up window closes, and the points used to purchase the reward are subtracted from the user’s available points. The rewards presented are now updated to reflect the user’s current available points.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/referrals/rewards.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](alerts.html)|
- [previous](points.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Referrals](../referrals.html)»
- [Rewards]()