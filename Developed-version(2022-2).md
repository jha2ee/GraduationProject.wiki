# GUI
It was made using Pyqt5 and QT designer. I made a video player frame with QVdieowidget, and I made a script list, a TTS list, a timeline, and a TTS insert frame with Qtablewiget. The progress bar has been used to display the production status. In addition, we made it possible to input the TTS image speed with spinbox.
# Video Player Production
It was made using QmediaPlayer and QmediaPlaylist. I made it possible to adjust the position of the video playback with the slider and setPosition. We also made it possible to adjust the volume with the slider. Set position allows you to move forward and backward for 10 seconds, and stop and play is also possible.
# Thread
The thread was created using Qthread. File and data transfers were sent to pyqtSignal.
# TTS list and voice playback
The generated TTS files were read, displayed in Tablewiget, and double-clicked to play TTS when double-clicked. TTS playback was made using QmediaPlayer and QmediaPlaylist.
# Vad algorithm
### Using webrtcVad, a VAD developed by Google, it distinguishes voice/non-voice sections.
1. Convert .mp4 file to .wav format
2. Set sample rate = 16000 for using in webrtcvad reading librosa library
3. Define frame class to save byte, timestamp, duration per frame
4. Determine voice/non-voice per frame
5. Find continuous non-voice frames
6.Return intervals of more than 0.5