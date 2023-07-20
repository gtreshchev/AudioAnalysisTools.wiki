The beat detector employs FFT sub-bands and energy history to perform its analysis. FFT sub-bands are frequency components obtained by breaking down an audio signal into smaller segments using the FFT algorithm.

The default size for FFT sub-bands is 32, and the default energy history size is 41. You can customize these sizes to suit your needs by using the appropriate functions.

![](https://github.com/gtreshchev/AudioAnalysisTools/raw/main/Resources/Documentation/updatesubbandandenergyhistory.jpg)

## Is Beat
![](https://github.com/gtreshchev/AudioAnalysisTools/raw/main/Resources/Documentation/isbeat.jpg)

Calculate if there was beat in the processed magnitude spectrum.



## Is Kick
![](https://github.com/gtreshchev/AudioAnalysisTools/raw/main/Resources/Documentation/iskick.jpg)

Calculate if there was a kick beat in the processed magnitude spectrum.



## Is Snare
![](https://github.com/gtreshchev/AudioAnalysisTools/raw/main/Resources/Documentation/issnare.jpg)

Calculate if there was a snare drum beat in the processed magnitude spectrum.



## Is Hi Hat
![](https://github.com/gtreshchev/AudioAnalysisTools/raw/main/Resources/Documentation/ishihat.jpg)

Calculate if there was a hi-hat beat in the processed magnitude spectrum.



## Is Beat Range
![](https://github.com/gtreshchev/AudioAnalysisTools/raw/main/Resources/Documentation/isbeatrange.jpg)

Calculate if there is a beat within the given sub-bands span. If the FFT sub-band size is 32 (which is the default value), the range is 0-31.



## Get Band
![](https://github.com/gtreshchev/AudioAnalysisTools/raw/main/Resources/Documentation/getband.jpg)

Get the value of the specified sub-band.