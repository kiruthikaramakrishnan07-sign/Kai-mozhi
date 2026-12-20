# Kai Mozhi: ISL to English and Tamil, offline

An offline, calibratable smart glove concept that converts Indian Sign Language (ISL) into complete sentences in English and Tamil.

## What is in this project

- **Camera demo (`kaimozhi.py`)**: a webcam and MediaPipe Hands read the finger positions, recognize a sign, and build sentences shown in English and Tamil. It runs offline.
- **Glove simulation (Wokwi)**: an ESP32 reads 5 finger sensors (simulated with potentiometers), calibrates them, matches the nearest pattern, and prints English and Tamil sentences. The glove is validated in simulation only.

The camera demo and the glove simulation use the same recognition idea. They are separate demos and are not connected to each other.

## Signs

Palm faces the camera. Only the four fingers count, and the thumb is ignored.

| Word | Hand shape | English | Tamil |
|---|---|---|---|
| hello | Open hand, all four fingers up | Hello | வணக்கம் |
| yes | Fist | Yes | ஆம் |
| no | Peace sign (index + middle up) | No | இல்லை |
| water | Index, middle, ring up; pinky folded | I need water | எனக்கு தண்ணீர் வேண்டும் |
| food | Index folded; middle, ring, pinky up | I want food | எனக்கு உணவு வேண்டும் |
| help | Only the pinky up | I need help | எனக்கு உதவி வேண்டும் |
| thanks | Only the index up | Thank you | நன்றி |
| please | Index and pinky up | Please | தயவுசெய்து |

Note: these are demonstration gestures, not official ISLRTC signs.

## Making a sentence

1. Hold a sign steady for about half a second, until it appears after `Words:`.
2. Change to the next sign and hold it.
3. Lower your hand out of view for about a second to see the sentence.
4. Press `C` to clear and `Esc` to quit.

Example: hello, then please, then help gives "Hello, please help me".

## How to run

Needs Windows (the Tamil font is `C:/Windows/Fonts/Nirmala.ttf`), Python 3.11 and a webcam.

```
py -3.11 -m pip install -r requirements.txt
py -3.11 kaimozhi.py
```

## Note on Tamil text

The Tamil sentences should be checked by a native Tamil speaker for natural grammar before public use.
