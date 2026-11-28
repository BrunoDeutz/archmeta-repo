Customers create an account, download ArchMeta for PC or Mac and buy a licence online. The manual delivery of builds and licences is retired. Decided on 2026-11-25, delivery planned for 2027-03-01.

Today the founder sends each build by mail and signs each licence by hand. Every sale therefore waits for one person. The project lets a customer buy and start without that wait. It serves the goal *cheaper than building your own*: buying stays simpler than the alternative. It also serves *financially sustainable*: every order produces an invoice the books can rely on.

What it adds, layer by layer:

- **Business:** the services *Customer account* and *Licence purchase*, and the processes *Onboard a customer*, *Sell a licence* and *Issue the invoice*. It also adds the business objects *Customer*, *Order* and *Invoice*.
- **Application:** *Account and sign-in*, *Software download*, *Checkout* and *Invoicing*, and the data they keep: the customer, order and invoice records.
- **Software:** an *Account page* and a *Download page* on the Public website, and a *Shop* made of a *Checkout page*, an *Order service* and an *Order store*. It also adds a *Licence store* in Licensing, a *Download store* fed by the Build pipeline, and the external *Payment provider*.
- **Infrastructure:** *Identity*, *Function runtime*, *Database* and *Object storage*, all in the Cloud account.
- **Data:** the website data's *customer-account*, *order*, *invoice* and *release* entities.

What it retires: the processes *Deliver a build by mail* and *Issue a licence by hand*, deprecated when the project is delivered.

The project's own views show the result: Archmeta, Release and Packaging Full, Sales and Licensing-full, infrastructure and repository model.
