The invoice of one order: the document the company must issue and keep to a legal standard. It belongs to the project "Customers, download and shop", delivered on 2027-03-01, and gives structure to the "Invoice record".

One record is one invoice. `invoiceNumber` is the primary key, a number that identifies the invoice in the company's accounts. `orderId` points to the order it bills. `issuedOn` is the date of issue and `total` the amount billed. Customer, tier and VAT rate are not repeated here: they are read from the order and its account.

Each invoice belongs to exactly one order. "Invoicing" handles the invoice record it structures, and serves the process "Issue the invoice". The Order service sends the invoice with the licence after the payment.
