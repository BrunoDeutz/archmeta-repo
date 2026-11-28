A rule that carries a data point's value along the layers: a requirement set on the business travels down to the infrastructure, and a value achieved there travels up.

One record is one rule. `cascadeName` is the primary key. `readsPoint` points to the data-point-declaration it reads. `layerSet` names the ordered layers along which the value travels, for example business to infrastructure. `mergeRule` says how values that meet in one element combine. A rule reads one declaration and writes a derived point named `<point>-from`; a declaration may be read by many rules.

A cascade is written in a `.cascade` file and edited in the Viewer's Workbench. The Kernel runs it when the repository loads and follows relationships between the layers, so a value arrives only where elements are linked. Unlike a filter, which only reads and runs when asked, a cascade introduces data.
