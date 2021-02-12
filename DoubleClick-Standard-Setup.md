Here is a sample setup of the index.html file when the unit is set to be uploaded into DoubleClick.

Within the `<head />` tag, note there is a repository of external JS files of "EbloadJS" and "EnablerJS".

**NOTE: Per recent updates from DoubleClick, the Enabler.js will automatically let the platform know that this is in fact a Rich Media unit, and is no longer needed for those which are standard.**

```
$(document).dispatch({	
    $platform:"DC",
    $isDCS:false,
    $loadGS: 1,
    $dataType: "Static",
    $unitType: "ST",
    $size: [640, 960],
    $borderColor: "#000",
    $font: "'Arial', sans-serif",
    $replay: false
});
```
Within this setup, note that this is a static unit.  This is because at the moment, the only platforms that this plugin supports dynamic capability is FlashTalking.

**This and the DC Rich Media Setup require the use of the hard-coded "clicktag" tag already located in the head of the index file**