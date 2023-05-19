# Setup and configure Audio Porting
By default, Python AMODEM work based on AUDIO. so, we need to build virtual audio to avoid feedback loop collision audio which results in damage to the package.

1. install dependencies pulse audio control and audioporting using: ```sudo apt-get install pavucontrol portaudio19-dev```
2. open file config pulse audio using: ```sudo nano /etc/pulse/default.pa```, at the bottom of file append this line: 
```
load-module module-null-sink sink_name=Bladerf_TX sink_properties=device.description=Bladerf_TX 
load-module module-null-sink sink_name=Bladerf_RXsink_properties=device.description=Bladerf_RX
```
3. restart the pulseaudio : ```pulseaudio -k && pulseaudio --start```
4. check the audio sink has been created : ```pactl list sinks```
5. if we got the output like bellow : 
```
Sink #2
        State: SUSPENDED
        Name: Bladerf_TX
        Description: Bladerf_TX
        Driver: module-null-sink.c
        Sample Specification: s16le 2ch 44100Hz
        Channel Map: front-left,front-right
        Owner Module: 25
        Mute: no
        Volume: front-left: 65536 / 100% / 0,00 dB,   front-right: 65536 / 100% / 0,00 dB
                balance 0,00
        Base Volume: 65536 / 100% / 0,00 dB
        Monitor Source: Bladerf_TX.monitor
        Latency: 0 usec, configured 0 usec
        Flags: DECIBEL_VOLUME LATENCY SET_FORMATS 
        Properties:
                device.description = "Bladerf_TX"
                device.class = "abstract"
                device.icon_name = "audio-card"
        Formats:
                pcm

Sink #3
        State: SUSPENDED
        Name: Bladerf_RX
        Description: Bladerf_RX
        Driver: module-null-sink.c
        Sample Specification: s16le 2ch 44100Hz
        Channel Map: front-left,front-right
        Owner Module: 26
        Mute: no
        Volume: front-left: 65536 / 100% / 0,00 dB,   front-right: 65536 / 100% / 0,00 dB
                balance 0,00
        Base Volume: 65536 / 100% / 0,00 dB
        Monitor Source: Bladerf_RX.monitor
        Latency: 0 usec, configured 0 usec
        Flags: DECIBEL_VOLUME LATENCY SET_FORMATS 
        Properties:
                device.description = "Bladerf_RX"
                device.class = "abstract"
                device.icon_name = "audio-card"
        Formats:
                pcm
```
if the output on process like this, it's mean you're on the track process