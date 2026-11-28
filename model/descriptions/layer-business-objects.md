# Business objects

This layer holds the things the business talks about: the information B9 Solutions sells, issues, receives and keeps. It exists so that the processes above it and the data below it share one vocabulary. A process says "Sell a licence" and the layer says what a licence and an order are, and the application layer then says where each is stored.

## How it is organised

The layer has two groups, and the description of its file says so: the commercial side and the inside of ArchMeta.

- **The commercial side**: what the company sells and delivers. These are Licence, Release and Support request today, and Customer, Order and Invoice once the shop exists.
- **ArchMeta's own concepts**: what the product itself manages. Repository, Model element, Model relationship, Architecture view and Architecture project.

The second group is the product's metamodel in miniature, and it is the logic that holds the layer together. The Repository is the centre. Its associations run to the Model element, the Architecture view and the Architecture project, and a Model element is associated with the Model relationship that joins it to others. A view and a project each refer back to the Model elements they place or change. The Licence is associated with the Repository, because a licence limits what a repository may hold. All links are associations: the layer says what is related, not how.

## Connection to the layers above and below

Above, the business processes in the business layer access these objects: Describe the architecture accesses the Repository, Release a version the Release, Issue a licence by hand the Licence, and Answer a support request the Support request.

Below, the application layer realizes them with data objects. The Architecture repository realizes the Repository, the Licence file the Licence, the Release package the Release. The data models complete the picture: the Repository data model stores the Model element, Model relationship, Architecture view (as saved-view) and Architecture project (as change-project), and the Website data entities record the licence, order, invoice and release.

## Main elements

- Repository, Model element, Model relationship, Architecture view, Architecture project
- Licence, Release, Support request
- Customer, Order, Invoice, added by a project

## Views

The Sales and Licensing view shows the Licence, Order, Invoice and Customer with their processes. Customer Support shows the Support request; Release and Packaging shows the Release. Web Presence shows the Customer. The Web Site data model view and the repository model view show the data entities that store them.

## Projects

The project Customers, download and shop, delivered 2027-03-01, adds the Customer, the Order and the Invoice. It associates the Customer with the Order, the Order with the Invoice and the Order with the Licence, which gives the sale a legal and traceable form. Before it, no such object exists and licences are issued by hand. The project Support automation changes how the Support request is answered, not the object itself.
