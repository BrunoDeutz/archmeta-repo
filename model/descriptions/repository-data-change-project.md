A dated change to the model, kept apart from the baseline until it is closed: a new application, a retirement, a migration. Decided, delivered and closed are its three dates.

One record is one project. `projectName` is the primary key. `decidedOn` is the date it was decided, when its changes become the plan. `deliveryOn` is the planned delivery date, required when the project is created. `closedOn` is the date its changes were written into the baseline. A project has many saved-views and many changed elements and relationships, which are marked with the project's name and date.

A project is created and decided in the Viewer, and the Kernel stores it in a `.project` file; its changes are marked with its name inside the files of the elements they touch. The roadmap, the filters and the website read it to show the architecture as it stands on a date: a section of the site may publish the model as of the delivery day.
