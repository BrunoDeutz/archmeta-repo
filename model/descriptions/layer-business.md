# Business

The Business layer holds the services B9 Solutions offers and the processes that deliver them. It is where the company's abilities in the Strategy layer are turned into work that a person can follow, measure and improve. It also carries the recovery time objectives that the repository's cascades take down to the software and infrastructure, so a requirement stated here can be checked against what is built.

## How it is organised

Two kinds of element, linked by realization:

- **Business services** are what a person outside the company receives. They are stable promises, and each states a recovery time objective.
- **Business processes** are the work that realizes a service. They change when the company changes how it works, so they are the elements that the projects retire or add.

Each process realizes a service, or a capability directly (Develop a feature, Describe the architecture, Release a version), and each service realizes a capability of the Strategy layer. Services serve an actor from the People layer, and processes touch the business objects Licence, Release, Support request, Repository, Order, Customer and Invoice.

## Main elements

- **Product engineering work**: Develop a feature, Describe the architecture.
- **Release and web work**: Release a version, Publish the website, and the service Product information.
- **Sales and licensing**: the services Licence delivery and Software delivery, with the processes Issue a licence by hand and Deliver a build by mail.
- **Support**: the service Support and the process Answer a support request.

## Connection to the layers around it

- **Above**: processes and services realize the five capabilities of the Strategy layer.
- **Beside**: the B9 founder is assigned to the processes. The Visitor and the Customer architect are served by the services.
- **Below**: applications serve each process, for example Build and release serves Release a version and Mail handling serves Answer a support request. The business objects are realized by application data such as the Licence file and the Release package.

## Views

Five of the six views in the site's section Archmeta Business show this layer: Customer Support, Sales and Licensing, Web Presence, Release and Packaging and Product Engineering. The sixth, Archmeta Business Capability, shows only the capabilities. The project views Sales and Licensing-full and Release and Packaging Full also show its processes.

## What the projects change

- Customers, download and shop (delivery 2027-03-01) adds the services Customer account and Licence purchase and the processes Onboard a customer, Sell a licence and Issue the invoice. It retires Issue a licence by hand and Deliver a build by mail, which are marked deprecated at that date.
- Support automation (delivery 2027-12-01) adds Answer a support request at once and retires Answer a support request.
- Client-server with an identity provider (delivery 2027-09-01) changes nothing in this layer.
