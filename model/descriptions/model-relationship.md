A link between two elements, with a type of its own.

A relationship has a name that is its identity when it has one, a source and a target (a relationship may name several elements on one end), and a type such as serving, realization or association from the metamodel. Because the link is a first-class object, it can carry data points and a description, and several links of the same type may join the same two elements.

A model relationship is associated with the Model elements it joins, and lives in the Repository like every other part of the model. The Repository data model stores it as the model-relationship entity. The Viewer draws it as a line between two boxes on a view, and the Kernel uses it to carry a value, for example a requirement, from one layer to the next.
