For our prototype, we used Respeaker Mic Array v2.0. Please refer to this [this](http://wiki.seeedstudio.com/ReSpeaker_Mic_Array_v2.0/) for more details on it.


Respeaker provides hardware level noise suppression and acoustic echo cancellation. These features play a crucial role since our voice recognition software needs to have clear and loud human voice input in order to recognize commands with good accuracy. Most of the noise that we need to be concerned about comes from the robot itself. Since our robot is mobile, we need to take care of noise from motors and vibration. Since it's very hard to eliminate all noise for every kind of surface, try adjusting values in Respeaker to find the best setting for your environment. 

### Hardware vs Software noise control

From our experience, RPI wasn't too powerful enough to filter varieties of different noise in real time without any lag and having a hardware dedicated for this worked out a lot better. This was main reason why we switched from using Respeaker's 4 mic hat to Mic array v2.0.

### Note

Be aware that RPI already has default audio input / output settings. This means that whenever you're making modifications in Alsa or Pulseaudio configuration, you always need to make sure to backup and keep in mind that RPI always has sound related hardware. In addition to this, there are many documentations in Google about Alsa, PyAudio, and Pulseaudio, try to prioritize latest information before diving into more older stuff. Many old posts related to them are obsolete and can be misguiding.

Also, if you're using 4 mic hat as your microphone, keep in mind that you need to install drivers yourself and may need to make modifications on their drivers to utilize it with voice recognition software like CMUSphinx. For this, please take a lot at [this folder.](https://github.com/Rezar/ODBot/tree/master/voice-engine-patch)


If you're using Mic Array v2.0, keep in mind that you need to run the python script as admin because of its access to usb. 