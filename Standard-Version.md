In the main index file, there will be some variation of the following:     
```
<script>  
	$(document).dispatch({	
		$platform:"SK",
		$loadGS: 1, 
		$dataType: "Dynamic",
		$dynElms: ["elm_1", "elm_2", "elm_3"],
		$dynVars: ["var_1", "var_2", "var_3"],
		$altTags: 0,
		$ctElms: [],
                $defClickTag: "",
		$size:	[300, 250],
		$borderColor: "#000",
		$font: "'Arial', sans-serif",
                $replay: false,
		$replayVars: ["#000", "20px", "topRight"],
		$testing: true
	});
</script>  
```
These Explanations are also commented within the code as well:

- **$platform** : _String_ : _{ "DC" , "SK" , "FT" , "" }_  **>>**  Refers to the 3rd party ad server the units are being uploaded into. For now, these are coded to accept "DC" for DoubeClick, "SK" for Sizmek/MediaMind and "FT" for FlashTalking, or "" for no platform

- **$loadGS** : _Integer_ : _{ 0 }_  **>>**  Option to Load External Animation Library or Not (Greensock Tweening Engine {0 - None, 1 - "Lite", or 2 - "Max"}).  If None Chosen, will default to not loading the Tweening Engine.

- **$dataType** : _String_ : _{ "Static" , "Dynamic" }_  **>>**  Select "Dynamic" if the Unit Loads data (images/text), or Static if all assets are built within. (Dynamic ONLY Supported using FlashTalking)

- **$dynElms** : _Array_ : _{ ["elm1" , "elm2" , ...] }_  **>>**  If the Unit Will be Dynamic, This array will hold the elements to be Registered with the variables in the Manifest.js file (Flash Talking).  **NOTE** Elements are entered without hashes.

- **$dynVars** : _Array_ : _{ ["var1" , "var2" , ...] }_  **>>**  This Array holds the Variable(s) from which the elements in "$dynElms" will be populated with

- **$altTags** : _Integer_ : _{ 0 }_  **>>**  How Many Clicktags will be used within the Unit (Other than the Default Click Thru).  If None, are provided, will default to 0 (Flash Talking). 

- **$ctElms** : _Array_ : _{ [width , height] }_  **>>**  This Array holds Elements that will Possess a Click Tag.  Only Needed if the "$altTags" Option is Greater than 0 (Flash Talking).

- **$defClickTag** : _String_ : _{ url }_  **>>**  This is put in place in the event the developer wants to assign a dynamic clicktag. (Flash Talking).

- **$size** : _Array_ : _{ [width , height] }_  **>>**  Size of the Standard Unit

- **$borderColor** : _String_ : _{ "#000" }_  **>>**  The border color of the unit (If None Given in Options, will Default to Black

- **$font** : _String_ : _{ "'Arial', sans-serif" }_  **>>**  The font included within the Unit (Especially Needed if Dynamic(Instant) Unit - Will Default to Arial.

- **$replay** : _Boolean_ : _{ true , false }_  **>>**  Does the Unit have "Replay" Functionality

- **$replayVars** : _Array_ : _{ ["#000", "20px", "topRight"] }_  **>>**  If the Unit Has a replay Button, Vars for Button (Array of [{hexcolor}, {size}, {position: "topLeft", "topRight", "bottomLeft", or "bottomRight"}])

- **$testing** : _Boolean_ : _{ true , false }_  **>>**  Sets a Logger for When Testing Edits / Updates to Plugin And / Or Unit Code 


**NOTE** Within the HTML main file, the custom code blocks are nested within the "unit-container" tag.  This tag is only to be used if there is/are elements that take precedent over the clicktag (e.g. replay buttons, disclaimer overlays, etc.)