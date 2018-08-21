## Importing Meyda

To import Meyda for node, you can:

`import Meyda from 'meyda';`  
or  
`var Meyda = require('meyda');`

To import Meyda in web, you can:

`<script src="meyda.min.js"></script>`

You can get meyda.min.js from [unpkg](https://unpkg.com/meyda/dist/web/meyda.min.js) the npm cdn. Meyda will then be accessible in your scope as an object called `Meyda`.

*Since v4.0.4, Meyda is packaged for web as a [UMD (Universal Module Definition)](https://github.com/umdjs/umd) package, supporting CommonJS, AMD, node environments and the global window scope.*

## Offline Feature Extraction

Meyda provides an interface for offline feature extraction, using the `extract` method.

`Meyda.extract(feature, signal);`

`feature` can be either the name of an audio feature extractor as a string, or a list of strings, all of which are names of audio feature extractors. `signal` is an `Array` or a `Float32Array` of length equal to the buffer size. The buffer size can be changed by setting `Meyda.bufferSize`.

`Meyda.extract` will return a list of audio features in the order in which you asked for them. A list of valid feature extractors can be found [on our wiki](https://github.com/hughrawlinson/meyda/wiki/Audio-Features).

### Using the Command-line Interface (CLI)

It is also possible to extract features offline using a CLI. In order to start using it, use npm to install Meyda globally:

`$ npm install -g meyda`

You can then extract features offline from an audio file with Meyda!

`$ meyda [INPUT_PATH] [FEATURES]`

Where `[INPUT_PATH]` is the full path to the input audio file, and `[FEATURES]` are the features you would like to extract (separated by space if there when there multiple of them).
By default, the CLI will print the results to the console. It is also possible to save the results directly to a text file using the `--o` flag, like so:

`$ meyda [INPUT_PATH] [FEATURES] --o=[OUTPUT_PATH]`

There are two options for the output format, either `CSV` (Default) or `JSON`, and this can be changed like so:

`$ meyda [INPUT_PATH] [FEATURES] --o=[OUTPUT_PATH] --format=[FORMAT]`

It is possible to change the buffer size using the `--bs` flag (512 samples is default) and the type of windowing function using the `--w` flag (Hanning is default). The CLI supports all the windows supported by Meyda.

If you prefer piping the output, you can use the -p flag, which disables some of the logging and leaves you with only the extracted data. For example:

`$ meyda [INPUT_PATH] [FEATURES] -p | pbcopy`

No need to memorise all this, `-h` displays the help menu.

*Please note, the CLI currently only supports mono `wav` files. If a multi-channel input is passed, it will only analyse the first channel and discard the rest.*

## Feature Extraction with the Web Audio API

Meyda provides an interface for extracting features from audio in an instance of the Web Audio Context. This works in most major browsers that have an up-to-date implementation of the web audio API. Your milage with the `node-web-audio-api` package, which implements the web audio API for a Node.js context, may vary.

First, you will have to create a `MeydaAnalyzer`.

`var meydaAnalyzer = Meyda.createMeydaAnalyzer(options);`

The options object contains some information that Meyda needs to properly extract audio features. It is of the following form:

```js
{
  "audioContext":context, // required
  "source":source, // required
  "bufferSize": 512, // required
  "hopSize": 256, // optional
  "windowingFunction": "hamming", // optional
  "featureExtractors": ["rms"], // optional - A string, or an array of strings containing the names of features you wish to extract.
  "callback": Function // optional callback in which to receive the features for each buffer
}
```

* `AudioContext` is a web audio API AudioContext, which you must create before instantiating a MeydaAnalyzer. You can do so as follows:
  * `var context = new AudioContext();`

* `source` is a web audio API node whose output you wish to analyze.
  * `var tune = new Audio('audio/guitar.mp3');`<br>
    `var source = context.createMediaElementSource(tune);`
* `bufferSize` is the size of each frame of audio on which to extract features in samples
  * Smaller buffers give higher time-resolution data, but in some cases lose out on accuracy, whereas larger buffers return data less often, but are more accurate
  * The bufferSize must be an integer that is a power of two.
* `hopSize` is the number of samples between the starts of consecutive frames. Setting it to less than `bufferSize` causes frames to overlap, meaning that the feature will change more smoothly over time. Defaults to the value of `bufferSize`.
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