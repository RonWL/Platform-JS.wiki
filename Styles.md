The "styles.css" file consists of general classes that would be useful in the building of the units.

Some things to note:
The ".full-col" class is used to declare any elements that will be the full width & height of a standard or collapsed unit.  The ".full-exp" class is used to declare any elements that will be the full width & height of an expanded unit.

Since the values of these properties depend on the dimensions of the unit being created, they are blank, but are then defined within the platform.js initialization, so no need to define width or height within the styles.css file.

All properties listed below "/* Expanded Panel */" apply to rich media units.