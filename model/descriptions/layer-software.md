# Software

The Software layer names the software that B9 Solutions builds, runs and depends on: the ArchMeta product itself, the systems around it that sell and ship it, and the outside services those systems call. It sits between the business and the machines. Its job is to say which piece of software provides each application service, and which piece of infrastructure it runs on.

## How it is organised

Elements follow the C4 model, in two levels:

- **Software systems** are the large blocks: ArchMeta, Build pipeline, Licensing, Public website and, later, Shop.
- **Containers** are the parts inside a system that run or store something: the Kernel, the Viewer, the Order service.
- **External systems** are outside B9: the Email service, and later the Payment provider, the AI assistant and the Customer's identity provider.

A system owns its containers by composition, so each part has one parent system. Containers call each other with "uses" relationships, and use two data sets, Repository data and Website data.

## How it connects

- **Upward**, containers and the Email service realise the application services of the Application layer. The Viewer realises Model authoring, the Publisher Site generation, the Build job Build and release, the Source repository Source control, the Public site Site publishing, the Licence signer Licence issuing, the Email service Mail handling.
- **Sideways**, the layer uses the data layer: the Kernel uses Repository data; the Licence signer, Order service and Account page use Website data.
- **Downward**, the software is placed on infrastructure, which the Infrastructure layer describes.

## The main elements

ArchMeta, the product, has the Desktop launcher, Kernel, Viewer and Publisher. The Desktop launcher starts the Kernel and opens the Viewer; the Viewer and the Publisher read the model through the Kernel. This is the principle that the repository is plain text owned by the customer, served by one program.

Build pipeline, the way a version is made, has the Source repository and the Build job.

Licensing signs licences: the Licence signer today, plus the Licence store later.

Public website, what a Visitor uses: the Public site, and later the Account page, Download page, FAQ and Support agent.

## Views

The published Business views draw no software. The project "Customers, download and shop" holds the views that draw it: Archmeta (the product and its parts), Release and Packaging Full, Sales and Licensing-full (published on the site), infrastructure (the Order service and the Support agent on their machines), and repository model for the Kernel's data.

## What the projects change

- **Customers, download and shop** (delivery 2027-03-01) adds the Shop with the Checkout page, Order service and Order store, plus the Account page, Download page, Download store, Licence store and the Payment provider. Customers can then sign up, download and buy a licence. The Build job begins filling the Download store.
- **Client-server with an identity provider** (delivery 2027-09-01) adds the Shared Kernel and the Customer's identity provider, so a team can use one Kernel with its own sign-in.
- **Support automation** (delivery 2027-12-01) adds the FAQ, the Support agent and the AI assistant, which answer customers before they write to the founder.

Elements the projects add are marked as future until delivery.
