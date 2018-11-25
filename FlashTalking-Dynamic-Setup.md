Here is a sample setup of the index.html file when a dynamic unit is set to be uploaded into FlashTalking.

Within the `<head />` tag, note there is a repository of external JS files of "EbloadJS" and "EnablerJS".  These are not needed, and if desired, can be deleted/commented out.

```
$(document).dispatch({	
	$platform:"FT", 
	$loadGS: 1,
	$dataType: "Dynamic",
	$dynElms: ["frame_1_bg", "frame_1_mask", "copy1_line1", "copy1_line2", "copy2_line1", "copy2_line2", "ctaCopy", "logo_img"],
	$dynVars: ["frame_1_bg", "frame_1_mask", "copy1_line1", "copy1_line2", "copy2_line1", "copy2_line2", "cta_copy", "logo_img"],
	$altTags: 0,
	$ctElms: [],
	$defClickTag: "",
	$size:	[300, 250],
	$borderColor: "#000",
	$font: "'Libre Baskerville', serif",
	$replay: true,
	$replayVars: ["#fff", 15, "topRight", true],
	$testing: false
});
```

The important options here are the "$dynElms" and the "$dynVars" areas.  These apply to the elements and names of the dynamic aspects of the unit, and are directly dependent on the options listed in the manifest.js file (**Which is imperative for the FT platform**

```
FT.manifest({
	"filename":"index.html",
	
	//  Unit Width
	"width":300,
	
	//  Unit Height
	"height":250,
	
	//	The clickTagCount includes the default clicktag unlike Platform.JS, which just needs any custom elements that have additional clickthrus
	"clickTagCount":1,
	
	//	ONLY needed if the unit is to be set up as a dynamic (Instant) Ad Unit
	"instantAds":[
		/* Each JSON entry must have the following format for each of the dynamic values
		{
			"name" : "frame_1_bg", 
			"type" : "image", 
			"default" : "images/frameOneBg.jpg"
		},
                {
			"name" : "copy1_line1", 
			"type" : "text", 
			"default" : "Default Copy 1 Line 1 Text"
		},*/
	]
});
```
With the platform.js tool, the developer builds the unit normally; Within the manifest.js file and plugin options, lists the dynamic elements, and the tool will prepare the unit for dynamic injection - no custom coding needed.

**NOTE Remember that if the unit has replay functionality, the methods mentioned on the scripts page of this WIKI, need to be included.**