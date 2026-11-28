Takes an order from the choice of a tier to the confirmed payment.

It is added by the project Customers, download and shop, delivered 2027-03-01, and it serves the process Sell a licence. It accesses the Order record, where the purchase is kept. The Checkout page and the Order service realize it in the software layer, and the Payment provider takes the payment.

The Checkout page calls the Order service, which records the order in the Order store and asks the Payment provider for the payment. A confirmed payment is the trigger for the rest of the sale: the Licence issuing service then produces the licence, and Invoicing the invoice.
