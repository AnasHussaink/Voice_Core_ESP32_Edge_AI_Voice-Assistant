# VoiceCore | ESP32-S3 AI Voice Assistant

![VoiceCore voice assistant hardware and speech pipeline](docs/cover.jpg)

### Hardware demo · Play with sound

https://github.com/user-attachments/assets/364bebb8-b61b-480e-8faa-0899704a7880

The recording captures a spoken question and the start of the synthesized answer. The wait is shortened and the recording ends before the full answer.

How can a small microcontroller handle a spoken conversation? I built VoiceCore to capture speech, buffer a recording in PSRAM, send it over Wi-Fi and play the answer through a speaker. The ESP32-S3 handles audio and device control. Groq services handle speech recognition, language generation and text-to-speech. A network connection is required.

## From microphone to spoken reply

![VoiceCore block diagram showing device and cloud processing](docs/VoiceCore-flow.svg)

1. **Listen.** The INMP441 supplies 32-bit I2S input at 16 kHz. A peak above 5,000 triggers recording. This is a sound-level trigger, so other loud sounds can also start a request.
2. **Record.** The firmware keeps the trigger block and converts samples to 16-bit mono PCM. It stops after about 1.5 seconds below the silence threshold or at eight seconds. Eight seconds require 256,000 bytes for PCM alone.
3. **Transcribe.** The device builds a WAV file and submits a multipart HTTPS request to Whisper.
4. **Generate a reply.** The firmware sends the transcript to Llama and requests speech audio from Orpheus.
5. **Play.** The device parses the returned WAV chunks, plays the PCM through the MAX98357A and resumes listening.

![Request sequence between the microphone, ESP32-S3, remote services and speaker](docs/VoiceCore-sequence.svg)

## Hardware and wiring

I used an ESP32-S3, an INMP441 digital microphone and a MAX98357A I2S Class-D amplifier with a 4 Ω or 8 Ω speaker.

![Module wiring and GPIO assignments](docs/ESP32-wiring.svg)

| Module | Power and channel | Bit clock | Word select | Audio data |
|---|---|---|---|---|
| INMP441 | VDD to 3.3 V, L/R to GND | SCK → GPIO18 | WS → GPIO17 | SD → GPIO15 |
| MAX98357A | VIN to 5 V | BCLK → GPIO3 | LRC → GPIO8 | DIN → GPIO16 |

Connect the module grounds to ESP32 ground. Connect the speaker between OUT+ and OUT−. Keep OUT− isolated from ground. The drawing shows signal connections rather than physical header positions.

<img src="docs/bench.jpg" alt="Original bench photograph of the hardware" width="420">

## Build and run with PlatformIO

The [firmware](VoiceCore_ESP32.ino) contains the audio, networking and control logic. The [PlatformIO configuration](platformio.ini) targets the ESP32-S3 DevKitC-1 with OPI PSRAM, Arduino C++ and ArduinoJson 7.3.1.

1. Wire the modules with power disconnected. Use an ESP32-S3 board with compatible PSRAM.
2. In your local sketch, set `WIFI_SSID`, `WIFI_PASSWORD` and `GROQ_API_KEY`. Keep personal credentials out of commits. Triggered recordings are sent to the configured service.
3. From the repository root, build, upload and open the serial monitor.

```sh
pio run -e voicecore
pio run -e voicecore -t upload
pio device monitor -b 115200
```

4. Check PSRAM initialization and Wi-Fi, speak a short question, then pause. Follow the recording meter, transcript, generated text and playback in the serial log.

![VoiceCore runtime states](docs/VoiceCore-states.svg)

## Debugging the audio path

| Symptom | First check |
|---|---|
| Recording starts in a quiet room | Observe the peak meter and raise `WAKE_THRESHOLD` above the background level. |
| The recording ends early | Review `SILENCE_THRESHOLD` and `SILENCE_MS` against your microphone levels. |
| A transcript appears but no speech plays | Check the chat and TTS responses separately, then test the amplifier with the [I2S audio project](https://github.com/AnasHussaink/ESP32-S3-I2S-Audio-System-Microphone-Speaker-Loopback). |
| A service rejects the request | Check the key, account access and availability of the model IDs in the sketch. |

The demo is a functional example. It does not measure recognition accuracy or response latency.

[Architecture](ARCHITECTURE.md) · [Tuning](TUNING.md) · [Troubleshooting](TROUBLESHOOTING.md) · [Wiring notes](wiring_diagram.md) · [Development checks](CONTRIBUTING.md) · [MIT license](LICENSE)

Built by **Anas Hussain Khan**.

[![Repository quality](https://github.com/AnasHussaink/Voice_Core_ESP32_Edge_AI_Voice-Assistant/actions/workflows/quality.yml/badge.svg)](https://github.com/AnasHussaink/Voice_Core_ESP32_Edge_AI_Voice-Assistant/actions/workflows/quality.yml)
