One order: a single purchase of a licence by one customer account. It is part of the project "Customers, download and shop", delivered on 2027-03-01, and gives structure to the "Order record".

One record is one paid order. `orderId` is a generated unique identifier and the primary key. `accountEmail` points to the customer-account that placed it. `tier` is the licence tier bought. `amount` is what was charged and `vatRate` the VAT rate applied to it, so the invoice can be reproduced. `paidAt` is the payment date and `paymentReference` the identifier the payment provider returned. `licensee` points to the licence the order produced.

Each order belongs to exactly one account and produces one licence; an account has many orders. An invoice names its order through `orderId`. "Checkout" handles the order record it structures, and "Order service" uses Website data.
