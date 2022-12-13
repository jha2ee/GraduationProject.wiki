# Screen commentary program


***
## 1. Program objective
![objective](https://user-images.githubusercontent.com/50551231/206962605-d20ca02e-4c29-4730-ae2d-efde541ac0d1.png)



***
## 2. Development Description
### 1) GUI



### 2) Thread



### 3) File/Data transfer



### 4) Vad algorithm
* Using webrtcVad, a VAD developed by Google, it distinguishes voice/non-voice sections.

1. Convert .mp4 file to .wav format
2. Set sample rate = 16000 for using in webrtcvad reading librosa library
3. Define frame class to save byte, timestamp, duration per frame
4. Determine voice/non-voice per frame
5. Find continuous non-voice frames
6. Return intervals of more than 0.5



### 5) TTS setting

 TTS is literally a technology that turns text into speech.

 Text-to-Speech (TTS) in Python is provided in various ways.

 Google TTS service was used to provide natural synthetic voice while the Internet was connected.

  1. Receive the script as an Excel file.
  2. Separate Excel files by line.
  3. Create a TTS file per line.

 TTS speed setting: 

  Set the TTS voice to speed at user convenience.

  Install the ffmpeg module to set the TTS speed.

  ffmpeg is a codec used to play video and is a media format conversion tool.








### 6) Edit audio



***
## 3. Prototype
### 1) Current program UI
<img width="800" alt="image" src="https://user-images.githubusercontent.com/50551231/206964740-123b8956-ddc4-495e-bc08-b83c070a763e.png">


### 2) Sample result video


***
## 4. Future plan
### 1) Object detection in frame

### 2) Exception handling in various actions

### 3) Provide easier video input

