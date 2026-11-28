# Application

This layer holds the application services B9 Solutions needs and the data they handle. It sits between the business processes above, which say what must happen, and the software and infrastructure below, which say what runs it. It is where the company decides what a piece of software must offer before it decides what to build, so a service is described by what it gives its user, not by how it is made.

## How it is organised

Two kinds of element, each with its own link type:

- **Application services**, which serve a business process. A service is linked to its process by a serving relationship.
- **Data objects**, which each realize a business object. A data object is a customer's or the company's information in the form an application handles it, and a service reaches it through an access relationship.

Services fall into three groups by purpose.

- **Building and shipping the product**: Source control, Build and release, Site publishing. They serve the processes Develop a feature, Release a version and Publish the website.
- **The product's own work**: Model authoring and Site generation, the Viewer and Publisher seen as services. Both serve Describe the architecture and both access the Architecture repository.
- **Selling and supporting**: Licence issuing and Mail handling. Licence issuing produces the Licence file. Mail handling is the manual channel, serving Issue a licence by hand, Deliver a build by mail and Answer a support request.

## Connection to the layers above and below

Above, each service serves a process of the business layer, and each data object realizes a business object: Architecture repository realizes the Repository, Licence file the Licence, Release package the Release.

Below, the software layer realizes the services: the Viewer realizes Model authoring, the Publisher Site generation, the Build job Build and release, the Licence signer Licence issuing and the Email service Mail handling. The Website data and Repository data entities are associated with the data objects.

## Views

These views belong to the project Customers, download and shop. Sales and Licensing-full shows the services from the business capability down to the applications. Release and Packaging Full shows Build and release with its package, and the Archmeta view shows the software behind the services.

## What the projects change

- **Customers, download and shop**, delivered 2027-03-01: adds Account and sign-in, Software download, Checkout and Invoicing, with the data objects Customer record, Order record and Invoice record. Licence issuing begins to serve Sell a licence. The processes of manual delivery that Mail handling serves, Issue a licence by hand and Deliver a build by mail, are deprecated.
- **Client-server with an identity provider**, delivered 2027-09-01: adds the Shared Kernel as a second realization of Model authoring, so a team shares one Kernel. The desktop version stays.
- **Support automation**, delivered 2027-12-01: adds Self-service support, which serves the process Answer a support request at once.
