This document outlines the intended roadmap for the continued development of the Meyda project. Disclaimer: Nothing is set in stone. Features may be pulled forward or pushed back depending on user feedback, time spent fixing bugs, and many other factors.

Please add feature requests as issues before adding them to this document.

## Current and Previous Versions
### v1.0
Scheduled to coincide with the first Web Audio Conference.
This is the version to which the paper "Meyda: an audio feature extraction library for the Web Audio API, Rawlinson H., Segal N., & Fiala J." refers.

#### Feature List
* Audio features
* Synchronous and on-demand property access
* Using Nick Jones' JavaScript FFT implementation
* Benchmarked and tested!

## Future Versions
### v1.1
#### Feature List
* Automated build system
* Automated unit testing
* More audio features (potentially including but not limited to...)
  * ITU-R BS.1770-3 loudness
  * chroma
  * autocorrelation
  * octave-band analysis
  * constant-q
  * spectral flux
* More windowing functions
* Optimisation of the bark bands and mel scale

### v1.2
#### Feature List
* Higher level audio features, musical features
  * Pitch detection
  * Onset detection
  * Tempo detection
* Multichannel support

### v1.3
Pending AudioWorker implementation in major browsers...
ScriptProcessorNode support will be removed in some future version, but we may decide to keep it in this one to support outdated browsers.
#### Feature List
* Adding support for the Web Audio AudioWorker

