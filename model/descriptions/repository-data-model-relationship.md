One named link between two elements: serving, realization, composition, any type a metamodel declares. Its name is its identity, so two links of the same type between the same elements stay distinct.

One record is one link. `relationshipId` is the primary key. `typeName` points to the relationship-type. `fromPath` and `toPath` point to the two model-elements the link joins, source and target. An element has many relationships; each relationship has exactly one type and two ends. A link that names several elements on one end is held as several branches of one relationship, which this logical model does not draw.

A relationship is created in a `.arch` file, or by drawing it in the Viewer, and the Kernel reads it with the elements. Cascades follow these links to carry a value along the layers, and views draw them as lines.
