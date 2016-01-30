## Importing Meyda

To import Meyda for node, you can:

`var Meyda = require('meyda');`

To import Meyda in web, you can:

`<script src="meyda.min.js"></script>`

Meyda will then be accessible in your scope as an object called `Meyda`;

## Offline Feature Extraction

Meyda provides an interface for offline feature extraction, using the `extract` method.

`Meyda.extract(feature, signal);`

`feature` can be either the name of an audio feature extractor as a string, or a list of strings, all of which are names of audio feature extractors. `Meyda.extract` will return a list of audio features in the order in which you asked for them. A list of valid feature extractors can be found [on our wiki](https://github.com/hughrawlinson/meyda/wiki/Audio-Features).

## Feature Extraction with the Web Audio API

Meyda provides an interface for extracting features from audio in an instance of the Web Audio Context. This works in most major browsers that have an up-to-date implementation of the web audio API. Your milage with the `node-web-audio-api` package, which implements the web audio API for a Node.js context, may vary.

First, you will have to create a `MeydaAnalyzer`.

`var meydaAnalyzer = Meyda.createMeydaAnalyzer(options);`

The options object contains some information that Meyda needs to properly extract audio features. It is of the following form:

```JSON
{
  "audioContext":context, // required
  "source":source, // required
  "bufferSize": 512, // required
  "windowingFunction": "hamming", // optional
  "featureExtractors": ["rms"] // optional - A string, or an array of strings containing the names of features you wish to extract.
  "callback": Function // optional callback in which to receive the features for each buffer
}
```

* `AudioContext` is a web audio API AudioContext, which you must create before instantiating a MeydaAnalyzer. You can do so as follows:
  * `var context = new AudioContext();`

* `source` is a web audio API node whose output you wish to analyze.
  * `var tune = new Audio('audio/guitar.mp3');`<br>
    `var source = context.createMediaElementSource(tune);`
* `bufferSize` is the size of each frame of audio on which to extract features
  * Smaller buffers give higher time-resolution data, but in some cases lose out on accuracy, whereas larger buffers return data less often, but are more accurate
  * The bufferSize must be an integer that is a power of two.
* `windowingFunction` is a name of a windowing function that will be applied to your signal before feature extraction. It can be one of:
  * `["blackman", "sine", "hanning", "hamming"]`
* `featureExtractors`
  * Either the name of one feature extractor in a string, or an array containing the names of multiple feature extractors as a string.
* `callback` is a function that gets called inside meyda, providing an interface for you to get the audio features from each successive frame of audio. It will pass back an object containing the features you ask for.

`MeydaAnalyzer` exposes a number of methods:

* `MeydaAnalyzer.start(features)` takes a bundle of features and starts extracting them.
* `MeydaAnalyzer.stop()` makes the `MeydaAnalyzer` stop extracting features on input audio.
* `MeydaAnalyzer.setSource(source)` takes a Web Audio API AudioNode, and sets that as the node to extract audio features from.
* `MeydaAnalyzer.get(features)` gets the features from the most recent frame of audio, regardless of whether or not extraction is running.
