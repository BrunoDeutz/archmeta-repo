One element of the model: a business function, an application, a server, anything the architect describes. Its path is its identity, and its type comes from a metamodel the customer owns.

One record is one element. `elementPath` is the dotted path and the primary key, which never changes with the file the element is written in. `typeName` points to its element-type. `label` is the name shown on screen and in the site. `summary` is its short text. `documentFile` names the Markdown description file that explains it, kept byte for byte. `parentPath` points to the element that contains it; an element has at most one parent, and a parent has many children.

An element has many relationships, in or out, many data-point-values and many placements. It is read from `.arch` files by the Kernel when a repository loads, edited in the Viewer and written back by the Kernel. It is associated with the "Architecture repository".
