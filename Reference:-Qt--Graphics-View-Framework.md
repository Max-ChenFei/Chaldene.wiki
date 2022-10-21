> https://doc.qt.io/qt-5/graphicsview.html  
> Graphics **View** provides a surface for managing and interacting with a large number of custom-made 2D graphical **items**, and a view widget for visualizing the items, with support for zooming and rotation.

> The framework includes an **event propagation architecture** that allows precise double-precision interaction capabilities for the items on the scene. Items can handle **key events, mouse press, move, release and double click events**, and they can also track mouse movement.

> Graphics View uses a **BSP (Binary Space Partitioning)** tree to provide very fast item discovery, and as a result of this, it can visualize large scenes in real-time, even with millions of items.


The Scene
[QGraphicsScene](https://doc.qt.io/qt-5/qgraphicsscene.html) provides the Graphics View scene. The scene has the following responsibilities:

* Providing a fast interface for managing a large number of items
* Propagating events to each item
* Managing item state, such as selection and focus handling
* Providing untransformed rendering functionality; mainly for printing

The scene serves as a container for [QGraphicsItem](https://doc.qt.io/qt-5/qgraphicsitem.html) objects. Items are added to the scene by calling [QGraphicsScene::addItem](https://doc.qt.io/qt-5/qgraphicsscene.html#addItem)(), and then retrieved by calling one of the many item discovery functions. [QGraphicsScene::items](https://doc.qt.io/qt-5/qgraphicsscene.html#items)() and its overloads return all items contained by or intersecting with a point, a rectangle, a polygon or a general vector path. [QGraphicsScene::itemAt](https://doc.qt.io/qt-5/qgraphicsscene.html#itemAt)() returns the topmost item at a particular point. All item discovery functions return the items in descending stacking order (i.e., the first returned item is topmost, and the last item is bottom-most).


[QGraphicsScene](https://doc.qt.io/qt-5/qgraphicsscene.html)'s event propagation architecture schedules scene events for delivery to items, and also manages propagation between items. If the scene receives a mouse press event at a certain position, the scene passes the event on to whichever item is at that position.

[QGraphicsScene](https://doc.qt.io/qt-5/qgraphicsscene.html) also manages certain item states, such as item selection and focus. You can select items on the scene by calling [QGraphicsScene::setSelectionArea](https://doc.qt.io/qt-5/qgraphicsscene.html#setSelectionArea)(), passing an arbitrary shape. This functionality is also used as a basis for rubberband selection in [QGraphicsView](https://doc.qt.io/qt-5/qgraphicsview.html). To get the list of all currently selected items, call [QGraphicsScene::selectedItems](https://doc.qt.io/qt-5/qgraphicsscene.html#selectedItems)(). Another state handled by [QGraphicsScene](https://doc.qt.io/qt-5/qgraphicsscene.html) is whether or not an item has keyboard input focus. You can set focus on an item by calling [QGraphicsScene::setFocusItem](https://doc.qt.io/qt-5/qgraphicsscene.html#setFocusItem)() or [QGraphicsItem::setFocus](https://doc.qt.io/qt-5/qgraphicsitem.html#setFocus)(), or get the current focus item by calling [QGraphicsScene::focusItem](https://doc.qt.io/qt-5/qgraphicsscene.html#focusItem)().

Finally, [QGraphicsScene](https://doc.qt.io/qt-5/qgraphicsscene.html) allows you to render parts of the scene into a paint device through the [QGraphicsScene::render](https://doc.qt.io/qt-5/qgraphicsscene.html#render)() function. You can read more about this in the Printing section later in this document.

The View
[QGraphicsView](https://doc.qt.io/qt-5/qgraphicsview.html) provides the view widget, which visualizes the contents of a scene. You can attach several views to the same scene, to provide several viewports into the same data set. The view widget is a scroll area, and provides scroll bars for navigating through large scenes. To enable OpenGL support, you can set a [QOpenGLWidget](https://doc.qt.io/qt-5/qopenglwidget.html) as the viewport by calling [QGraphicsView::setViewport](https://doc.qt.io/qt-5/qabstractscrollarea.html#setViewport)().
The view receives input events from the keyboard and mouse, and translates these to scene events (converting the coordinates used to scene coordinates where appropriate), before sending the events to the visualized scene.

Using its transformation matrix, [QGraphicsView::transform](https://doc.qt.io/qt-5/qgraphicsview.html#transform)(), the view can transform the scene's coordinate system. This allows advanced navigation features such as zooming and rotation. For convenience, [QGraphicsView](https://doc.qt.io/qt-5/qgraphicsview.html) also provides functions for translating between view and scene coordinates: [QGraphicsView::mapToScene](https://doc.qt.io/qt-5/qgraphicsview.html#mapToScene)() and [QGraphicsView::mapFromScene](https://doc.qt.io/qt-5/qgraphicsview.html#mapFromScene)().

The Item
[QGraphicsItem](https://doc.qt.io/qt-5/qgraphicsitem.html) is the base class for graphical items in a scene. Graphics View provides several standard items for typical shapes, such as rectangles ([QGraphicsRectItem](https://doc.qt.io/qt-5/qgraphicsrectitem.html)), ellipses ([QGraphicsEllipseItem](https://doc.qt.io/qt-5/qgraphicsellipseitem.html)) and text items ([QGraphicsTextItem](https://doc.qt.io/qt-5/qgraphicstextitem.html)), but the most powerful [QGraphicsItem](https://doc.qt.io/qt-5/qgraphicsitem.html) features are available when you write a custom item. Among other things, [QGraphicsItem](https://doc.qt.io/qt-5/qgraphicsitem.html) supports the following features:

Mouse press, move, release and double click events, as well as mouse hover events, wheel events, and context menu events.
Keyboard input focus, and key events
Drag and drop
Grouping, both through parent-child relationships, and with [QGraphicsItemGroup](https://doc.qt.io/qt-5/qgraphicsitemgroup.html)
Collision detection
