Adding new Amazon GiftCodes to the payment system in CrowdControl is very easy. The requirements are just an Amazon.de or Amazon.at account.

1. Visit [the Amazon page to buy giftcodes](https://www.amazon.de/gp/product/B0054PDOV8/gcrnsts?ie=UTF8&keywords=geschenkgutschein&qid=1458675196&ref_=sr_1_2&sr=8-2)
2. Select as many giftcodes as you want with a monetary value greater than 15 cents (EUR).
3. Enter the `moneyReceiver` e-mail address as receiver of the giftcodes and `parsingPassword` as message. `parsingPassword` and `moneyReceiver` are the values from the config file of your running object-service.
4. Proceed with your order and pay for the giftcodes
5. The next time CrowdControl executes a payment transaction it will fetch the giftcodes from the mailbox.  

Please note that adding giftcodes is required for crowdworking platforms, which don't implement an own payment service (e.g. PyBossa or the local platform of CrowdControl).