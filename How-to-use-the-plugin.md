The idea behind the plugin is to analyze the audio data in real time as the sound wave plays. It works very closely with the Runtime Audio Importer plugin and is designed to be developer-friendly specifically for it.


The plugin is supposed to be used like this:
**Import sound wave -> Play sound wave -> Analyze audio data as the sound wave plays**.


***

First, you need to import a sound wave. This process is described [here](https://github.com/gtreshchev/RuntimeAudioImporter/wiki/Example-for-importing-audio-data).

***

Then you need to create an Audio Analysis Tools object.

<p align="center">
<img src="https://github.com/gtreshchev/AudioAnalysisTools/raw/main/Resources/Documentation/createaudioanalysistools.jpg" alt="Create Audio Analysis Tools node">
</p>

***

You need to bind to the **On Generate PCM Data** delegate to get the audio data as the sound wave plays.

<p align="center">
<img src="https://github.com/gtreshchev/AudioAnalysisTools/raw/main/Resources/Documentation/bindeventtoongeneratepcmdata.jpg" alt="An example of binding to the OnGeneratePCMData delegate">
</p>

***

Next, you need to play the sound wave as you want (after playing, you will be able to get the audio data via the On Generate PCM Data delegate). How exactly to play a sound wave as well as about the features is described in [here](https://github.com/gtreshchev/RuntimeAudioImporter/wiki/Example-for-playing-sound-waves).

***

After playing, you need to call **ProcessAudioFrames** where to put the **PCM Data** returned from the **On Generate PCM Data** delegate. At this point, the FFT data will be calculated.

<p align="center">
<img src="https://github.com/gtreshchev/AudioAnalysisTools/raw/main/Resources/Documentation/processaudioframesexample.jpg" alt="An example of processing audio frames">
</p>

***

Finally, you can analyze the audio data however you want. For example you can call the **GetComplexSpectralDifference** or **IsBeat** functions:

<p align="center">
<img src="https://github.com/gtreshchev/AudioAnalysisTools/raw/main/Resources/Documentation/getcomplexspectraldifference.jpg" alt="Get Complex Spectral Difference node example">
<img src="https://github.com/gtreshchev/AudioAnalysisTools/raw/main/Resources/Documentation/isbeat.jpg" alt="Is Beat node example">
</p>