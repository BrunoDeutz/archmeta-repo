A saved drawing: a named selection of elements, placed on a canvas, kept in a `.view` file. The Viewer draws it and the Publisher publishes it as a page of the website.

One record is one view. `viewId` is the primary key. `viewKind` says what sort of drawing it is: a diagram, a roadmap or a report. `hierarchyPath` places it in the tree of views the Viewer shows. `projectName` points to the change-project the view belongs to, when it is a drawing made inside a project; it is empty for a view of the baseline. A view has many placements and one project at most; a project has many views.

A view is created in the Viewer, which writes its file, and is read by the Viewer, by the Kernel when it serves a view and by the Publisher. A view keeps the placements of elements, never copies of them.
