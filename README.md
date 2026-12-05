# Sir-Quacks-A-Lot
I made Sir Quacks-A-Lot because I know that the method of rubber duck debugging is really helpful for me, and I wanted to take it to the next level. Sir Quacks-A-Lot is a device that listens to the user talking through their problem, and then replies to them in short and prompting sentences to help the user figure out their problem.

This device works in a few simple steps. First it has an mic that 1. detects if you are speaking using a VAD model, and 2. if you are, records what you until you stop talking. It stores your recording on a microSD card. The next step is to translate the recording to text. It does this using an API key to access whisper-large-v3-turbo. Then groq outputs the text and the device sends the text through an API key to anthropic/claude-haiku-5.5. This LLM then reads the text and replies in a short and prompting message. The final step is a text to speech program that turns the reply into audio. This audio is then played through the amp and speaker, so the user can hear it.

## Schematic
<img width="955" height="676" alt="Screenshot 2026-10-25 at 5 13 49 PM" src="https://github.com/user-attachments/assets/e44396e5-3024-4782-9cfd-b81c8cf67e5a" />

In the top left corner there is the footprint of the microcontroller. KiCad doesn't have the exact symbol I use, so I just used the footprint for the schematic. Next to the microcontroller is the mic. It connects to the microcontroller and feeds it all the audio that it receives. The box on the far right is the amplifier breakout module. It gets instructions from the microcontroller telling it what to tell the actually amplifier to output. Then it turns data into voltage, and sends it to the amplifier next to it, which outputs the sound the user hears. At the bottom of the schematic is a micro sd card holder, which contains the micro sd card that acts as the memory for this device. It stores the recording of the user speaking so the program can run using that recording.

## PCB
<img width="734" height="701" alt="Screenshot 2026-10-25 at 5 14 18 PM" src="https://github.com/user-attachments/assets/ed57453d-4464-4415-bad3-ba378495c524" />

I shaped this PCB like a duck, since it keeps with the theme of rubber duck debugging. You arrange the components to wire it however it's easiest for you, but there is one important thing you must do: the two rows of pins that are the footprint of the microcontroller must be 22.86 mm apart, measuring from each of their centers.

<img width="348" height="599" alt="Screenshot 2026-12-04 at 7 44 22 PM" src="https://github.com/user-attachments/assets/8b3fb703-b58e-4326-a85a-900c9e2b9c37" />

## Bill of Materials (BOM)

| Item | Qty | Supplier | Cost/item | Total Cost | Link |
|---|---:|---|---:|---:|---|
| ESP32-S3-DevKitC-1 (N8R8 version) | 1 | wottzentic | $18.99 | $18.99 | [Amazon](https://www.amazon.com/ESP32-S3-DevKitC-1-N8R8-Dual-Core-ESP32-S3-Arduino-ESP-IDF/dp/B0H6MHKJXN/) |
| MAX98357A I2S amplifier breakout module | 1 | GODIYMODULES | $6.88 | $6.88 | [Amazon](https://www.amazon.com/MAX98357-MAX98357A-Amplifier-Interface-Raspberry/dp/B0DPJRLMDJ/) |
| 4 Ohm 40mm Diameter 3W Full Range Audio Speaker | 1 | Gikfun | $8.99 | $8.99 | [Amazon](https://www.amazon.com/Gikfun-Speaker-Stereo-Loudspeaker-Arduino/dp/B01LN8ONG4/) |
| Micro SD Flash Memory Card 16GB | 1 | Patriot Memory | $9.99 | $9.99 | [Amazon](https://www.amazon.com/Patriot-Micro-Flash-Memory-Card/dp/B08KSTKGVX/) |
| Micro SD card reader module | 1 | WWZMDiB | $5.99 | $5.99 | [Amazon](https://www.amazon.com/WWZMDiB-Adater-Module-Support-Arduino/dp/B0B779R5TZ/) |
| INMP441 I2S microphone module | 1 | JESSINIE | $6.95 | $6.95 | [Amazon](https://www.amazon.com/JESSINIE-INMP441-Omnidirectional-Microphone-Module/dp/B0F9451N2L/) |
| Estimated total shipping | 1 | — | $0.00 | $0.00 | — |

### Total Cost

**$57.79** (excluding any additional taxes or fees)

## Firmware
The main firmware file is named Quacks_Code.ino, and it contains almost everything you need for the program to run. The certs.h file contains the certificates needed for the HTTP requests, so you will need to download that file as well.

I left out a file named secrets.h, which contains my wifi name and password, and the two API keys I used. You will need to make an identically named file that looks like this:
```
#pragma once
const char *WIFI_NAME = "wifi_name;
const char *WIFI_PASSWORD = "wifi_password";

const char *GROQ_API_KEY = "groq_api_key";
const char *HC_API_KEY = "hc_api_key";
```
You will need to fill this in with your own values. Use the same groq API key that I used and mentioned above, called whisper-large-v3-turbo. For the other API key, I used anthropic/claude-haiku-5.5, although this costs money, so if you don't want to spend anything, find another LLM that can 1. read messages 2. reply and 3. be configured to give a specific kind of reply. If you change this model, you will need to change the model name in the Quacks_Code.ino file. Command+F the current model to find what to change.

This program also uses two libaries which you will need to download. To do this, first download the groq_stt and ESP32-audioI2S-master zip files. Then, in ArduinoIDE, go to Sketch -> Include Library -> Add .ZIP Library -> select the zip files.

I hope you enjoy this project!
