# Repository data

This data model describes what the Kernel holds in memory once it has read an ArchMeta repository. It is ArchMeta's own concept model, drawn in the view "repository model". Nothing here is a database: every entity is read from text files in Git and written back to them, so the customer owns the content outright and an AI can read the same files the Kernel does.

## The logic

The model separates three things that the repository mixes in its files.

- **Instances**: the elements and relationships that describe the organisation. A model-element is identified by its dotted path, and a model-relationship is a named link between two of them.
- **Vocabulary**: what instances may be. A metamodel declares element-types and relationship-types; data-point-declarations name the values an element may carry. The customer owns this vocabulary, and the Kernel never builds it in.
- **Presentation and change**: how the model is drawn and how it evolves. A saved-view holds placements of elements, a change-project holds dated changes kept apart from the baseline, and a cascade-rule carries a data point's value along the layers.

An instance points to its vocabulary through a type name, and a data-point-value joins one element to one declaration. A placement joins one element to one saved-view with a position.

## Main entities

- **model-element** and **model-relationship**: the instances. An element may have one parent, which is how nesting is read.
- **element-type** and **relationship-type**: the vocabulary, with shape, colour, line style and whether a relationship nests.
- **data-point-declaration** and **data-point-value**: the declared name and the value each element carries.
- **saved-view** and **placement**: a drawing and what stands where on it.
- **change-project**: decided, delivered and closed on dates.
- **cascade-rule**: which data point a rule reads, over which layer set, with which merge.

## How it connects to the layers around it

Above, the entity "model-element" is associated with the application data object "Architecture repository", the customer's files as the application sees them. Below, the software layer uses this model: "Kernel" uses Repository data, and so does "Shared Kernel" once the project "Client-server with an identity provider" delivers on 2027-09-01. The "Viewer" and the "Publisher" reach the model only through the Kernel.

## Views and projects

- The view "repository model" shows the whole model; the published site lists it under the section "Data" with the view "Web Site data model".
- The view "repository model" belongs to the project "Customers, download and shop", which changes none of these entities.

The entities describe the logic, not the storage: how an entity is held in memory or written to a file is the Kernel's business.
