# Requirements for the final product

- [ ] allow the user to specify a data file to be used for the application. As a minimum, the system
should support loading a zipped .OSM file.  

- [ ] allow the user to save and load the current model to and from a binary format which must be
documented in the report.
- [ ] allow the user to add something to the map, e.g., points of interest.
- [ ] include a default binary file embedded in the jar file, to be loaded if no other input file is given
at start-up.
- [x] draw all roads in the loaded map dataset, using different colors to indicate types of road.
- [ ] where appropriate, draw additional cartographic elements.
- [x] allow the user to focus on a specific area on the map, either by drawing a rectangle and
zooming to it, or by zooming in the map and pan the map afterwards.
- [ ] adjust the layout when the size of the window changes.
- [ ] unobtrusively show (either continuously or on hover) the name of the road closest to the mouse
pointer, e.g., in a status bar.
- [ ] allow the user to search for addresses typed as a single string, with the results being shown
on the map. Ambiguous user input must be handled appropriately, e.g., by displaying a list
of possible matches.
- [ ] be able to compute a shortest path on the map between two points somehow specified by the
user (e.g., by typing addresses or clicking on the map).
- [ ] allow the user to choose between routes for biking/walking and for cars. Car routes should
take into account speed limits/expected average speeds. A route for biking/walking should be
the shortest and cannot use highways.
- [ ] feature a coherent user interface for for your map and accompanying functionality. Specifically,
you must decide how the mouse and keyboard is used to interact in a user-friendly and
consistent manner with the user interface.
- [ ] output a textual description of the route found in Item 1 giving appropriate turn instructions.
E.g., “Follow Rued Langgaardsvej for 50m, then turn right onto Røde Mellemvej.”
- [ ] indicate the current zoom level, e.g., in the form of a graphical scalebar.
- [ ] allow the user to change the visual appearance of the map, e.g. , toggle color blind mode.
- [ ] be fast enough that it is convenient to use, even when working with a complete data set for
all of Denmark. The load time for .OSM can be hard to improve, but after the start-up the
user interface should respond reasonably quickly.
