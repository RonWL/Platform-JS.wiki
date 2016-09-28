Here is a sample setup of the index.html file when the unit is set to be uploaded into DoubleClick.
```
$(document).dispatch({	
			//	Options are at the moment "DC" -> DoubleClick , "SK" -> Sizmek , "FT" -> FlashTalking , "" -> None		
			$platform:"DC", 
			
			//	Option to Load External Animation Library or Not (Greensock {1 - "Max", 2 - "Lite"}).  If None Chosen, will default to not loading the Tweening Engine.
			//	The loaded URI is the CDN endpoint to the latest version of GS.
			$loadGS: 1,
			
			//	Select If the Unit is Dynamic or Static (Now ONLY Supports FlashTalking)
			$dataType: "Static",
			
			//	Size ([Width, Height]) of the unit
			$size:	[300, 250],
			
			//	The border color of the unit (If None Given in Options, will Default to Black)
			$borderColor: "#000",
			
			//	The font included within the Unit (Especially Needed if Dynamic / Instant Unit)
			$font: "'Arial', sans-serif",
			
			//	Does the Unit have "Replay" Functionality
			$replay: false,
			
			//	Sets a Logger for When Testing Edits / Updates to Plugin And / Or Unit Code	
			$testing: true
		});
```