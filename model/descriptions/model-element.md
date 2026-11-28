One thing of the architecture: a capability, a process, an application, a server. Its type comes from a metamodel.

The model element is the basic unit of the repository. It has an identity, a type, a display name, optional descriptions and data points, and sits in a text file that the customer owns and AI can read. Because the type comes from a metamodel the customer can change, the same concept serves C4, ArchiMate or a custom profile.

A model element is associated with the Model relationship that links it to others, and it is placed by an Architecture view and changed by an Architecture project. The Repository holds all of them. The Kernel stores each one as the model-element entity of the Repository data model, and that entity is associated with the Architecture repository data object. The Viewer creates and edits elements, and the Kernel reads them.
