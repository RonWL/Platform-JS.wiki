Within the "scripts.js" file, the only function to begin any animation is that of the "init_animation", since it is called from within the "platform.js" file.

The "script.js" file's main purpose, is to handle animation, and/or any CUSTOM events,(e.g. rollovers, etc.), as the the click tags are handled within the "platform.js" file as well.

Also note the following:
```
$(document).dispatch.show_replay();
function reset_unit() {
  ** Unit start states need to be specified here either through css or js methods **
}
```
These functions are only needed if the unit possesses replay functionality. 
 
The first method calls the "show_replay" method that is located within the platform.js file.

The second, is the method that is called when a click event occurs on the replay button, to reset all elements to their starting state.