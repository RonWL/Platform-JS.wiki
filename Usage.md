In the main index file, there will be some variation of the following:     
```
<script>  
	$(document).dispatchPlatform({  
		$platform:"DC",  
		$isRich: true,  
		$loadPolitely: true,  
		$expandable: true,  
		$expandDirection: "down",  
		$collapsedSize: [300, 250],
		$collapsedAnimates: true,
		$expandedSize:	[550, 250],  
		$collapseImageOrText: "Collapse",  
		$expandImageOrText: "Expand",
		$collapseBtnSizePos: [0, 0, 0, 0],  
		$expandBtnSizePos: [0, 0, 0, 0]  
	});  
</script>  
```
These Explanations are also commented within the code as well:

- **$platform** : _String_ : _{"DC" , "SK"}_  **>>**  Refers to the 3rd party ad server the units are being uploaded into. For now, these are coded to accept "DC" for DoubeClick, and "SK" for Sizmek/MediaMind

- **$isRich** : _Boolean_ : _{true , false}_  **>>**  Determines whether or not the unit is that of Rich Media type.  If set to _false_, the plugin will bypass all steps necessary in setting up RM and assume standard unit type.

- **$loadPolitely** : _Boolean_ : _{true , false}_  **>>**  Will this unit be taking the extra step of using a polite loader, along with a visibility handler, (determines whether or not the ad is viewable).  As of now, this is a DC specific parameter. **\*_NA if not RM Unit_ - YT Mastheads do not require this, but are within the RM family***

- **$expandable** : _Boolean_ : _{true , false}_  **>>**  Does the unit expand - If set to _false_, the "**_$collapsedSize_**" parameter will determine the unit's dimensions

- **$expandDirection** : _String_ : _{"up" , "down" , "left" , "right"}_  **>>**  If the "**_$expandable_**" parameter is set to true, the direction in which the unit expands

- **$collapsedSize** : _Array_ : _{[width , height]}_  **>>**  Size of the collapsed state (and if not _Expandable_ Rich Media, unit itself)

- **$collapsedAnimates** : _Boolean_ : _{true , false}_  **>>**  Whether or not the Collapsed State of the Expandable Unit consists of Animation

- **$expandedSize** : _Array_ : _{[width , height]}_  **>>**  Size of the expanded state of the Rich Media Unit

- **$collapseImageOrText** : _String_ : _{"Collapse" , "https://cdn1.iconfinder.com/data/icons/basic-shaded-ui/256/down-128.png"}_  **>>**  Consists of _either_ URL of the image _OR_ text conatined within the collapse button.  If left blank, the plugin will create an invisible div with default of "Collapse", located based on the values provided in **_$collapseBtnSizePos_**

- **$expandImageOrText** : _String_ : _{"Expand" , "https://cdn1.iconfinder.com/data/icons/basic-shaded-ui/256/up-128.png"}_  **>>**  Consists of _either_ URL of the image _OR_ text conatined within the expand button.  If left blank, the plugin will create an invisible div with default of "Expand", located based on the values provided in **_$expandBtnSizePos_**

- **$collapseBtnSizePos** : _Array_ : _{[width , height , x , y]}_  **>>**  Dimensions and Position of the collapse button.  If any values set to zero, the plugin will default to one of the following:
  - _width: 200px_
  - _height: 30px_
  - _position: lower right corner of the expand panel_

- **$expandBtnSizePos** : _Array_ : _{[width , height , x , y]}_  **>>**  Dimensions and Position of the expand button.  If any values set to zero, the plugin will default to one of the following:
  - _width: 200px_
  - _height: 30px_
  - _position: lower right corner of the collapse panel_

Also note, that within the "scripts.js" file, the only function to begin any animation is that of the "init_animation", since it is called from within the "platform.js" file.

The "script.js" file's main purpose, is to handle animation, and/or any CUSTOM events,(e.g. rollovers, etc.), as the the click tags are handled within the "platform.js" file as well. 