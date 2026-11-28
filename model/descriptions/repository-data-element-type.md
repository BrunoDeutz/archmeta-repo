A type of element, declared by a metamodel: application component, business process, node, and so on. The customer owns the metamodels, so the types are theirs to extend.

One record is one type. `typeName` is the primary key, written with its metamodel prefix. `metamodelName` is the metamodel that declares it, for example ArchiMate or C4. `shapeName` is the shape it is drawn with, taken from a closed list of shapes. `colorCode` is its colour. A type is declared once and used by many model-elements; each element has exactly one type.

Types are read by the Kernel from `.metamodel` files, which are written by hand and never regenerated. The Viewer reads them to offer the types a person may choose, and the Viewer and the Publisher read the shape and colour to draw an element the same way.
