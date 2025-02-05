# Application Architecture

## Overview

A simple overview of how the application **currently** works. This is subject to change.

A ``Document`` "owns" multiple ``Layer``s, which each "own" a ``NodeGraph`` containing ``Nodes``. At runtime, each ``Layer``'s ``NodeGraph`` is evaluated (subject to caching) and a list of ``CanvasItem``s are handed to the Viewport ``Canvas`` to display onscreen. The same list of ``CanvasItem``s are used for export to file.

![gimelstudio-diagram](https://github.com/user-attachments/assets/70b35b5f-c8e0-4625-ac01-6d15108e83cd)

### Ownership

The ownership is: ``Document -> Layer -> NodeGraph -> Nodes``

### Evaluation

It is worth emphasizing that ``CanvasItem``s are only the in-memory result of the layer stack evaluation. There is a one-way data flow from ``nodegraph-> layer -> canvasitems``. This means that ``CanvasItem``s should never be edited directly. Instead, for each ``CanvasItem``, the corresponding ``Layer``'s ``CanvasItem`` node should be modified (e.g: the ``Rectangle`` node for the ``CanvasRectangle``).

### Export rasterization
For export, Gimel Studio currently rasterizes the list of ``CanvasItem``s and saves it to a raster file format using the third-party ``image`` library. This library is a temporary solution for raster file I/O. 

### The ``.gimel`` document

A Gimel Studio ``Document`` (a ``.gimel`` file) differs from a normal graphic design document formats in that a ``.gimel`` document is saved as a list of nodes and their connections rather than the objects (``CanvasItem``s) that make up what is shown onscreen. Potential challenges with this approach are file size and versioning with changes in the nodes, but at the moment none of these challenges seem insurmountable.

### Properties panel

![properties-panel-widgetgroup](https://github.com/user-attachments/assets/2894fa41-0489-429d-87a3-85507fb6c875)

