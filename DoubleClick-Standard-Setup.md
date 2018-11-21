Here is a sample setup of the index.html file when the unit is set to be uploaded into DoubleClick.

Within the `<head />` tag, note there is a repository of external JS files of "EbloadJS" and "EnablerJS".  The only that is needed is "EnablerJS" which controls connecting to, and using the Doubleclick Platform API.

```
$(document).dispatch({	
    //	Options are at the moment "DC" -> DoubleClick , "SK" -> Sizmek , "FT" -> FlashTalking , "" -> None		
    $platform:"DC",

    //	If Platform is Doubleclick, Options are at the moment true -> Unit IS Going through DC Studio, false -> Unit Not DC Studio Unit	
    $isDCS:false,

    //	Option to Load External Animation Library or Not (Greensock {0 - None, 1 - "Max", or 2 - "Lite"}).  If None Chosen, will default to not loading the Tweening Engine.
    //	The loaded URI is the CDN endpoint to the latest version of GS.
    $loadGS: 1,

    //	Select If the Unit is Dynamic or Static (Now ONLY Supports FlashTalking)
    $dataType: "Static",

    //	Select If the Unit Standard Display or Rich Media Unit ({ST - Standard, RM - Rich Media}) (Now ONLY Supports FlashTalking)
    $unitType: "ST",

    //	Size ([Width, Height]) of the collapsed state of the unit *If Not Rich, this is consists of the dimensions of the unit*
    $size: [640, 960],

    //	The border color of the unit (If None Given in Options, will Default to Black
    $borderColor: "#000",

    //	The font included within the Unit (Especially Needed if Dynamic(Instant) Unit
    $font: "'Arial', sans-serif",

    //	Does the Unit have "Replay" Functionality
    $replay: false
});
```
Within this setup, note that this is a static unit.  This is because at the moment, the only platforms that this plugin supports dynamic capability is FlashTalking.

**This and the DC Rich Media Setup require the use of the hard-coded "clicktag" tag already located in the head of the index file**