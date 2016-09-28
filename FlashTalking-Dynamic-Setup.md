Here is a sample setup of the index.html file when a dynamic unit is set to be uploaded into FlashTalking.

Within the `<head />` tag, note there is a repository of external JS files of "EbloadJS" and "EnablerJS".  These are not needed, and if desired, can be deleted/commented out.

```
$(document).dispatch({	
	$platform:"FT", 
	$loadGS: 1,
	$dataType: "Dynamic",	
	//If the Unit Will be Dynamic, 
        This array will hold the elements to be Registered with the variables in the Manifest.js file (Flash Talking)
	$dynElms: ["frame_1_bg", "frame_1_mask", "copy1_line1", "copy1_line2", "copy2_line1", "copy2_line2", "ctaCopy", "logo_img"],
	//This Array holds the Variable(s) from which the elements in "$dynElms" will be populated with
	$dynVars: ["frame_1_bg", "frame_1_mask", "copy1_line1", "copy1_line2", "copy2_line1", "copy2_line2", "cta_copy", "logo_img"],
	$size:	[300, 250],
	$borderColor: "#000",
	$font: "'Libre Baskerville', serif",
	$replay: true,
	$replayVars: ["#fff", 15, "topRight", true],
	$testing: false
});
```
**NOTE Remember that if the unit has replay functionality, the methods mentioned on the scripts page of this WIKI, need to be included.**