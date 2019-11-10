Welcome to the DEF-to-SVG wiki!
**Libraries used in this project are:**
* [trimcao's lef-parser](https://github.com/trimcao/lef-parser) to parse the input LEF and DEF files.
* [SVGWrite](https://pypi.org/project/svgwrite/) to draw the displayed SVG
* [PyQt5](https://pypi.org/project/PyQt5/) to create the pan and zoom gui

**Classes (all related to the pan and zoom gui):**
* `PhotoViewer()`'\n'
**Attributes:**
* `hasPhoto()`
checks for photo
* `fitInView()`
fits image in window and sets scaling.
* `setPhoto()`
sets photo in photo viewer.
* `wheelEvent()`
handles mouse wheel event for zooming.
* `toggleDragMode()`
toggles drag mode, called at mouse click.
* `mousePressEvent()`
checks for mousel click.

* `Window()`
defines the viewer and buttons.
**Attributes:**
* `loadImage()`
loads svg into the window.
* `photoClicked()`
Checks for mouse click for panning. 






