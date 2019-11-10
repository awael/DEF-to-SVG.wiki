Welcome to the DEF-to-SVG wiki!
**Libraries used in this project are:**
* [trimcao's lef-parser](https://github.com/trimcao/lef-parser) to parse the input LEF and DEF files.
* [SVGWrite](https://pypi.org/project/svgwrite/) to draw the displayed SVG
* [PyQt5](https://pypi.org/project/PyQt5/) to create the pan and zoom gui

**Classes (all related to the pan and zoom gui):**
* `PhotoViewer()` **Attributes:**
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
defines the viewer and buttons. **Attributes:**
* `loadImage()`
loads svg into the window.
* `photoClicked()`
Checks for mouse click for panning. 

* Program takes def and lef file paths, parses and stores data.
* def file components, nets and pins are drawn in SVG format according to LEF file specifications.
* Saves SVG in program directory
* Using PyQt5, view window is created, loading the SVG into the viewer.
* User can view, pan and zoom.
* Optionally, user could highlight clock tree.



