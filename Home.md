**Turn your Android phone into real VHF/UHF Walkie-Talkie (requires additional digital radio modem).**

![alt text](https://raw.githubusercontent.com/sh123/codec2_talkie/master/images/diagram.png)

![alt text](https://raw.githubusercontent.com/sh123/codec2_talkie/5580111bce4b4eda082cee3de5da9788809ed854/images/screenshot.png)
![alt text](https://raw.githubusercontent.com/sh123/codec2_talkie/5580111bce4b4eda082cee3de5da9788809ed854/images/screenshot_settings.png)

This minimalistic Android application is an Amateur Radio Walkie-Talkie style digital voice frontend for your radio modem, which uses open source [Codec2](https://github.com/drowe67/codec2) for speech audio frame encoding/decoding. 

It is mainly intended for Amateur Radio DV experimentation with ultra low cost 3-8$ radio modems, such as LoRa and 15-25$ esp32 board flavours with built-in LoRa module: T-Beam,
LoPy, TTGO, Heltec and others, but could also be used with custom hardware of software (Direwolf) modems + external transceivers or as a test harness for Codec2 frames generation and their playback.

![alt text](https://raw.githubusercontent.com/sh123/codec2_talkie/5580111bce4b4eda082cee3de5da9788809ed854/images/tracker.jpg)

Application connects to your radio KISS Bluetooth/BLE/USB/TCPIP modem, records speech from the phone microphone on transmit, encodes audio into Codec2 format, encapsulates into KISS frames and sends to your modem. 
On receive, modem sends KISS packets to the phone with Codec2 speech, application decodes Codec2 frames and plays them through phone speaker.

It does not deal with radio management, modulation, etc, it is up to your modem and radio, it could be just AFSK1200, GMSK 9600, LoRa, FSK, FreeDV or any other modulation scheme. Radio just needs to expose KISS Bluetooth/BLE/USB/TCPIP interface for speech frames and optional radio control.