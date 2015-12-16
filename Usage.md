In the main index file, there are the following lines:     
`<script>`  
	`$(document).dispatchPlatform({  
		$platform:"DC",
		$isRich: true,							
		$loadPolitely: true,							
		$expandable: true,						
		$expandDirection: "down",				
		$collapsedSize:	[300, 250],				
		$expandedSize:	[550, 250],						
		$collapseImageOrText: "Collapse",		
		$expandImageOrText: "Expand",			
		$collapseBtnSizePos: [0, 0, 0, 0],		
		$expandBtnSizePos: [0, 0, 0, 0],		 
	});`  
`</script>`       
	
These Explanations are also commented within the code as well:

    - "$platform" - Refers to the 3rd party ad server the units are being uploaded into. For now, these are coded to accept "DC" for DoubeClick, and "SK" for Sizmek/MediaMind

    - and "$dimensions" - This is the array that holds the width and height of the unit (no "px" necessary, as this   parameter takes the numeric form - not string).  This will determine the border size as well as the click through dimensions.

Also note, that within the "scripts.js" file, the only function to begin any animation is that of the "init_animation", since it is called from within the "platform.js" file.

The "script.js" file's main purpose, is to handle animation, and/or any CUSTOM events,(e.g. rollovers, etc.), as the the click tags are handled within the "platform.js" file as well. 