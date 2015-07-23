_Supported Browsers: Chrome, Firefox, Opera. Safari works, unless you're using a MediaElementSource._

Download [meyda.min.js](https://github.com/hughrawlinson/meyda/blob/master/meyda.min.js "meyda.min.js") and include it within the `<head>` tag your HTML.

```html
<script type="text/javascript" src="meyda.min.js"></script>
```

In your javascript, initialize Meyda with the desired buffer size as follows:
```js
// get context
window.AudioContext = window.AudioContext || window.webkitAudioContext;
var context = new AudioContext();

// create source node (this could be any kind of Web Audio Buffer source or a Media Element/Media Stream source)
// in Safari, use a buffer source instead
var tune = new Audio('audio/guitar.mp3');
window.source = context.createMediaElementSource(tune);

// instantiate new meyda with buffer size of 512 (default is 256)
var meyda = new Meyda(context,source,512);
```

Use the `get` function to extract a desired feature in real time
```js
var rootMeanSquare = meyda.get("rms");
```
You can also pass an array of strings to get multiple features at a time
```js
var myFeatures = meyda.get(["rms", "loudness", "spectralCentroid"]);
```

Alternatively, you can use synchronized buffer-by-buffer extraction by specifying a callback when constructing Meyda
```js
//instantiate new meyda
var meyda = new Meyda({
  "audioContext":context,
  "source":source,
  "bufferSize":512,
  "windowingFunction":"hamming"|"hanning" //optional
});

//commence extraction with specified features
meyda.start(["zcr", "spectralSlope"]);

//stop extraction whenever we want (e.g. after 3 seconds)
setTimeout(function() {
	meyda.stop();
}, 3000);

```

You can obtain information about the extractors' output by querying the `featureInfo` object
`meyda.featureInfo['zcr'].type;`
The return type of features can be either 'Number', 'Array', or 'multipleArrays', and the object definition can be found in `meyda.js`.

Furthermore, you can change the windowing function used internally by Meyda, e.g. `meyda.windowingFunction = "hanning";`. You can also access the windowing function and use it externally by calling e.g. `meyda.windowing(signalToBeWindowed, "hamming");`, where `signalToBeWindowed` is a Javascript array.

See the [Audio Features](audio-features) section for detailed information on currently supported features and windowing functions.