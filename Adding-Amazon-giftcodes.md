Adding new Amazon giftcodes to the payment system im CrowdControl is very easy. 
The requirements are just an amazon.de or amazon.at account.

1. Click [here](https://www.amazon.de/gp/product/B0054PDOV8/gcrnsts?ie=UTF8&keywords=geschenkgutschein&qid=1458675196&ref_=sr_1_2&sr=8-2)
2. Select as many giftcodes as you want with a monetary value greater than 15ct (EUR). 
3. Enter the `admin` mail address as receiver of the giftcode and `parsingPassword` as message. `parsingPassword` and `admin` are the values from the config file of your local, running object-service.
4. Proceed with your order and pay for the giftcodes
5. The next time, CrowdControl will pay the workers, it will fetch the giftcodes from the mailbox.  

Please note, that adding giftcodes is just required for crowdworking platforms, that don't implement an own payment service (e.g. pybossa or the local platform from CrowdControl)