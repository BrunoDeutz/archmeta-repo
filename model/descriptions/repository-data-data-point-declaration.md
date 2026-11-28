A named value that elements and relationships may carry, declared once for the whole repository: lifecycle, criticality, RTO, cost, and the like.

One record is one declaration. `pointName` is the primary key. `valueType` says what a value looks like: text, a number, a date or one of a list. `hierarchyPath` says where the Viewer groups it in its pickers and trees. Declarations are kept in the order they are written in their file, and the Kernel and every picker read them in that order.

A declaration has many data-point-values, one for each element that carries it, and may be read by cascade-rules. It is declared in `.datapoint` files, which the Kernel regenerates from the model, and edited in the Viewer's Workbench. Because the declaration is data in the customer's repository, a customer adds a data point without touching the Kernel.
