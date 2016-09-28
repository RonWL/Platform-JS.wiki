Here is a sample setup of the index.html file when the unit is set to be uploaded into DoubleClick.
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