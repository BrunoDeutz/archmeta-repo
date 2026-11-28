The Order service records an order, computes the price and the VAT, opens the payment, and asks for the licence once it is paid. It arrives with the project "Customers, download and shop" (delivery 2027-03-01).

It is the part of the Shop that applies the business rules, so that the company invoices and accounts to a legal standard. It realises the Checkout and Invoicing services. The Function runtime realises it.

The Checkout page calls it. It keeps orders in the Order store and in Website data, where an order carries its tier, amount and VAT rate. It passes the payment to the Payment provider, asks the Licence signer for the licence and uses the Email service to send the licence and the invoice.
