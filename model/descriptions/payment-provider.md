The Payment provider is the outside service that takes the payment for an order. B9 never sees a card number.

It is an external system, outside B9. It arrives with the project "Customers, download and shop" (delivery 2027-03-01).

The Order service uses it: it opens a payment, then goes on to request the licence from the Licence signer. The payment reference an order keeps in Website data identifies the payment.
