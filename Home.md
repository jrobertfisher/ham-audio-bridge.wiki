# HAM Audio Bridge wiki
 HAM Audio Bridge is a GUI application for handling multiple audio input and output devices to stream audio data between them using the PyAudio library. Users can select from available input and output sources, the application with up/down mix channels automatically. It has the ability to interface with HAM radio equipment, either directly using USB RTS PTT methods or through a Digirig, to transmit audio from a PC mic or other source.

Code: https://github.com/jrobertfisher/ham-audio-bridge

## Code Demo
[![YouTube Video Link](https://github.com/jrobertfisher/ham-audio-bridge/assets/21964794/10dc1503-f47b-4cbd-8441-64fcc07f14ef)](https://youtu.be/cThWsJ0Sin8)

## Setup

On initial launch, HAM Audio Bridge selects the default audio devices, indexes all audio devices on the system, and creates a dropdown for the user to select which audio devices to bridge.

If using to interface with a radio, select the Com Port used by a Digirig or USB RTS PTT compatible device.

![image](https://github.com/jrobertfisher/ham-audio-bridge/assets/21964794/26984aba-cfea-4a9a-a1ab-fa2604d1d241)

When selecting audio devices use this diagram to help map the correct devices:

![image](https://github.com/jrobertfisher/ham-audio-bridge/assets/21964794/27717c9d-c4e5-40b4-b8c0-8c4ebfec0d90)

## Operations
Click start on the Speaker and Mic Bridges to activate the audio bridges. This will enable the transmit button as well. It will be green when enabled and red when transmitting. To transmit, **HOLD the transmit button**.

![image](https://github.com/jrobertfisher/ham-audio-bridge/assets/21964794/1bdaa2a1-c71c-4765-ace0-67fdee18eb85)

