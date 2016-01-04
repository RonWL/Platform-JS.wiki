The "styles.css" file consists of general classes that would be useful in the building of the units.

Some things to note:
- The "**_col-full_**" & "**_exp-full_**" classes refer to elements that are the full width and height of either the collapsed and/or expanded panel(s).

- The z-indexes have been taken into consideration in regards to CTAs and background exits.  If these need to be edited, keep in mind of the ones that are included by default.

- The background exit is given the class of "**_exit_**".  The reason this is a class and not an id is in the event of a rich media expandable. 
  - Enough "room" has been given so that non-clickable elements can be placed beneath the exit(s), while still being able to be positioned layered relative to one another.
