Welcome to the ThaiSyllableCutterByMaxEnt wiki!
* We use maxent to model the thai syllable cutter problem.<br>
* The software is here http://www.logos.ic.i.u-tokyo.ac.jp/~tsuruoka/maxent/ <br>
* first we reuse the postage example's feature w-2 w-1 w0 w1 w2, w-10, w01, w-11, the sentence accuracy is  86.41%<br>
* if we drop w-11, the accuracy is 86.60%, still lower than crf counterpart<br>
* we put grammar symbols information, the accuracy is 98.88%