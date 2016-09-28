Here is a sample setup of the index.html file when the unit is set to be uploaded into DoubleClick.

Within the `<head />` tag, note there is a repository of external JS files of "EbloadJS" and "EnablerJS".  The only that is needed is "EnablerJS" which controls connecting to, and using the Doubleclick Platform API.

```
$(document).dispatch({		
    $platform:"DC", 
    $loadGS: 1,
    $dataType: "Static",
    $size:	[300, 250],
    $borderColor: "#000",
    $font: "'Arial', sans-serif",
    $replay: false,
    $testing: true
});
```
Within this setup, note that this is a static unit.  This is because at the moment, the only platforms that this plugin supports dynamic capability is FlashTalking.