A type of relationship, declared by a metamodel: serving, composition, association, uses, and so on. It says how a link is drawn and whether it means nesting.

One record is one type. `typeName` is the primary key, written with its metamodel prefix. `metamodelName` is the metamodel that declares it. `lineStyle` is the line it is drawn with, from a closed list of line styles. `nesting` says whether links of this type make one element the child of another, which is how a parent and its children are read. A type is declared once and used by many model-relationships; each relationship has exactly one type.

The Kernel reads these declarations from `.metamodel` files when a repository loads. It warns about a look word the vocabulary does not know. The Viewer reads them to offer the types of relationship a person may draw, and both renderers read the line style.
