The value one element carries for one data point: one element has criticality "High", for example.

One record is one value. `valueId` is the primary key. `elementPath` points to the model-element that carries it, and `pointName` points to the data-point-declaration it answers. `content` is the value as written, a list value exactly as declared. An element has many values, one for each point it carries; a declaration has many values, one for each element.

A value is authored on the element in `.arch` or `.data` files, edited in the Inspector or a table of the Viewer, and read by the Kernel's cascades, filters and search. A cascade writes its result under a derived point named `<point>-from`, which is never written by hand.
