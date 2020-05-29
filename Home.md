# What is this?
@d0tslash on Twitter sent me some links to footage from news helicopters with a strange sound in the background.  He informed me that there might be a signal embedded, so I set to work creating this repo to decode the signal.
# Links
https://www.youtube.com/watch?v=2MprHxarmOI

https://www.facebook.com/watch/live/?v=592507485006454&ref=watch_permalink
# Demodulation Steps
## Recording the Audio
The first step is to record the audio from the video.  I chose to use `pacrec` to record the audio as unsigned 8 bit bytes at a rate of 44,100 Hz (samples per second).  What I didn't realize the first time through was that `parec` was recording in stereo.  This meant that when I went to process the data I treated the entire file as if it were one channel.  Amazingly it still worked, but my bitrate and bandwidth were half of what they should be.  Anyway, here's the command to use:

`parec -r --format u8 --channels 2 > /tmp/recording_44100Hz_Stereo.u8`

For those of you that have worked with SDRs you might think (as did I) that you could treat this as a single complex file.  Well, don't do that as it's stupid and won't work.  This is audio data, not complex IQ samples.  In this case only one channel of the audio contains the signal.  The other is just noise.  It's not clear if you will always encounter the signal in a specific channel (left vs right) or if it can change.  So I recorded both channels
## Initial Look in Baudline
For those of you that have never heard of baudline, go look it up.  It's amazing!  It can be a bit of a pain to setup in anything other than Ubuntu, but with a little Googling you can figure out how to get it working on your platform.


Anyway, loading the file into Baudline is pretty easy.  Turn off decompression, set the sample rate to 44100, channels to 2 (not quadrature or flip complex!) and decode format to 8 bit linear (unsigned).

After opening the file you should have two different color signals overlaid on top of one another.  This is the part where you figure out which channel to use.  One of the channels will have a signal that's about 1200 Hz wide.  In the image below, it's the blue channel.

![](https://i.imgur.com/WPqsEZk.jpg)
