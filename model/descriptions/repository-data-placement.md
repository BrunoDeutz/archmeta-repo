One element placed on one view: the box that stands for it at a position on the canvas. The element exists once in the model, and a placement is only where one drawing puts it.

One record is one placement. `placementId` is the primary key. `viewId` points to the saved-view and `elementPath` to the model-element it shows. `posX` and `posY` are its position on the canvas. A view has many placements, an element has many, and one placement belongs to one view and one element.

A placement is created by dragging an element onto a view, or by exploring from an element and adding the result, and is read by both renderers, the Viewer's canvas and the Publisher's page. Deleting the placement removes the box from the drawing and leaves the element in the model.
