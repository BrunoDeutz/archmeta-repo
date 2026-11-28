A customer's repository as the application sees it: the files the Kernel reads and writes.

It realizes the business object Repository. The services Model authoring and Site generation access it: authoring writes it, and generation reads it. Nothing else holds the customer's architecture, which is the content-is-the-asset principle at application level.

In the Repository data model, the entity model-element is associated with it, so the model the Kernel holds in memory stays tied to the files it was read from.
