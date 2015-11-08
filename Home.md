Welcome to the sdr-j-sw wiki!

The sdr-j-sw is smallband sdr receiving software. It supports some soundcard based input devices (the classic "Elektor" card and the PMSDR) and the SDRplay and DABSticks.
The Windows version (for precompiled windows versions see the website) there is support for
soundcard based "extIO-XXX.dll"'s.


Input handling and decoder handling is through using "plugins", the sources for the plugins
are included in the sources. Note that the required plugins have to be compiled separately.
For each plugin a "...pro" file exists.
Decoders exist for analog, rtty, psk, cw, and some others. An experimental DRM decoder is included (although the number of drm transmissions seems to be decreasing and is pretty small).


Also included are the sources for a small - and simple - "server" for handling SDRplay as a remote device. In my situation, the SDRplay is connected to an RPI2 that is on a different floor,  the decimated samplestream (rate selectable from the sw receiver) is made available through a TCP connection (the same setting is used to listen to DAB, but there the RPI does all the processing and sends the audio over TCP).






