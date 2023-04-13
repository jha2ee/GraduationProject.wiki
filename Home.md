# Screen commentary program


***
## 1. Program objective
![objective](https://user-images.githubusercontent.com/50551231/206962605-d20ca02e-4c29-4730-ae2d-efde541ac0d1.png)



***
## 2. Development Description
### 1) GUI
![캡처](https://user-images.githubusercontent.com/81143217/230759912-80b8d8c2-88e3-48cf-9ad6-fd5bca69b7e1.PNG)

*Base Form

 used Pyqt5 and QT design. I made a video player frame with QVdieowidget and made a script list, TTS list, timeline, and TTS insertion frame with 
 Qtablewiget. The progress bar is used to display the production status. In addition, the speed of the TTS image can be input to the spinbox.

![캡처](https://user-images.githubusercontent.com/81143217/230759926-6e03726c-d5e5-4c57-b99b-a3eb76416f71.PNG)

*Video Player

 It was made using Qmediaplayer and Qmediaplaylist. The slider and setPosition allow you to adjust the video playback position. We also made it possible 
 to adjust the volume with the slider. The set position allows you to move forward and backward for 10 seconds, and also makes it possible to stop and 
 play.

### 2) Thread, File/Data transfer

![캡처](https://user-images.githubusercontent.com/81143217/230760026-49687bdf-f7e9-476c-a780-62e21257f889.PNG)


I wrote a thread using Qthread. File and data transfers were sent to pyqtSignal.


### 3) Vad algorithm
* Using webrtcVad, a VAD developed by Google, it distinguishes voice/non-voice sections.

1. Convert .mp4 file to .wav format
```python
        # files
        src = file[0]
        dst = "mp4towav.wav"

        # convert mp4 to wav
        sound = AudioSegment.from_file(src, format="mp4")
        sound.export(dst, format="wav")

        # load data
        file_path = "mp4towav.wav"
```

2. Set sample rate = 16000 for using in webrtcvad reading librosa library
```python
        # load wav file (librosa)
        y, sr = librosa.load(file_path, sr=16000)
        # convert the file to int if it is in float (Py-WebRTC requirement)
        if y.dtype.kind == 'f':
            # convert to int16
            y = np.array([int(s * 32768) for s in y])
            # bound
            y[y > 32767] = 32767
            y[y < -32768] = -32768
```
3. Set webrtcvad aggressive & Define frame class to save byte, timestamp, duration per frame
```python
        # define webrtcvad VAD
        vad = webrtcvad.Vad(3)  # set aggressiveness from 0 to 3

        class Frame(object):
            """Represents a "frame" of audio data."""

            def __init__(self, bytes, timestamp, duration):
                self.bytes = bytes
                self.timestamp = timestamp
                self.duration = duration

        def frame_generator(frame_duration_ms, audio, sample_rate):
            frames = []
            n = int(sample_rate * (frame_duration_ms / 1000.0) * 2)
            offset = 0
            timestamp = 0.0
            duration = (float(n) / sample_rate) / 2.0
            while offset + n < len(audio):
                frames.append(Frame(audio[offset:offset + n], timestamp, duration))
                timestamp += duration
                offset += n

            return frames
```
4. Determine voice/non-voice per frame
```python
        frame_duration_ms = 20  # ms
        frames = frame_generator(frame_duration_ms, y, sr)
        not_speech_index = []
        for i, frame in enumerate(frames):
            if not vad.is_speech(frame.bytes, sr):
                # non_speech라고 인식된 인덱스 출력 및 그 프레임의 timestamp 출력
                # print(i, end=' ')
                # print(round(frame.timestamp, 2) * 2)
                # 따로 not_speech_index에 저장해놓음
                not_speech_index.append(i)
```
5. Find continuous non-voice frames & save non_speech_timestamp_list
```python
        # queue 사용해서 연속된
        # non_speech_index에서 연속이 시작하는 인덱스를 저장함
        queue = not_speech_index
        packet = []
        tmp = []
        v = queue.pop(0)
        tmp.append(v)
        # print(v)

        while len(queue) > 0:
            vv = queue.pop(0)
            # print(vv)
            if v + 1 == vv:
                tmp.append(vv)
                v = vv
            else:
                packet.append(tmp)
                tmp = []
                tmp.append(vv)
                v = vv
        packet.append(tmp)

        # 10개이상 연속된 non_speech_index (0.1초)
        end = []
        for i, con in enumerate(packet):
            if len(packet[i]) > 9:
                end.append(packet[i])
        # for i, con in enumerate(end):
        #     print(con, len(con) * 0.02)
        start = []
        start_len = []
        for i in enumerate(end):
            start.append(i[1][0])
            start_len.append(len(i[1]))
        # print(start)
        non_speech_timestamp_list = []
        non_speech_length_list = []
        # # 연속된 인덱스의 timestamp를 가져옴
        for i, times in enumerate(start):
            if round(start_len[i] * 0.02, 10) > 0.01:
                non_speech_timestamp_list.append(round((frames[times].timestamp * 2), 3))
                non_speech_length_list.append(round(start_len[i] * 0.02, 25))
                # print("non_speech_section start timestamp:", round((frames[times].timestamp * 2), 3))
                # print("length:", round(start_len[i] * 0.02, 10))
        self.timestamp_list.emit(non_speech_timestamp_list)
        self.length_list.emit(non_speech_length_list)
        self.quit()
        self.wait(5000)
```



### 4) TTS setting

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

#### Import tts file and transfer to playlist


    def ToTTS(self, file):  # tts 변환 부분
        load_wb = load_workbook(file, data_only=True)
        # 시트 이름으로 불러오기
        load_ws = load_wb['Sheet1']
        maxrow = load_ws.max_row
        self.progressBar.setMaximum(maxrow - 1)
        self.thread.countChanged.connect(self.onCountChanged)
        self.thread.start()
        self.speed_sender.emit(self.speed_control.value())
        self.file_sender.emit(file)
        # TTS fileList
        path_dir = "../TTS/*"
        fList = glob.glob(path_dir)
        fList = [file for file in fList if file.endswith('.wav')]
        fList = natsort.natsorted(fList)
        row = len(fList)
        self.tts_list.setRowCount(row)
        self.tts_list.setColumnCount(1)
        for i in range(0, row):
            self.tts_list.setItem(i, 0, QTableWidgetItem(fList[i]))
        self.createPlaylist()


#### Allows you to specify the playback speed of the imported tts

    def ToTTS2(self, file):
        self._mutex.lock()
        count = 0
        self.countChanged.emit(count)
        if file is None:
            self.btn_script_add.setEnabled(False)
        else:
            load_wb = load_workbook(file, data_only=True)
            # 시트 이름으로 불러오기
            load_ws = load_wb['Sheet1']
            maxrow = load_ws.max_row

            # 셀 주소로 값 출력
            for i in range(2, maxrow + 1):
                count += 1
                a = load_ws['A' + str(i)].value
                eng_wav = gTTS(a, lang='ko')
                eng_wav.save('../TTS/kor' + str(i - 1) + '.wav')
                audio.a_speed('../TTS/kor' + str(i - 1) + '.wav', self.speedValue,
                              '../TTS/kor_FAST' + str(i - 1) + '.wav')
                if os.path.exists('../TTS/kor' + str(i - 1) + '.wav'):
                    os.remove('../TTS/kor' + str(i - 1) + '.wav')
                else:
                    print("파일 존재 안함")
                self.countChanged.emit(count)
        self._mutex.unlock()
        self.quit()
        self.wait(5000)


### 5) Edit audio
* Using Library - [MoviePy](https://zulko.github.io/moviepy/#)

It is Python module for video editing.
It provides several usable functions for cutting, concatenating, compositing audios and videos.

We use this library to **find TTS audio file as input, and insert to specified location in video file**.

* EditAudio.py Description

> 
    function name : getOriginalAudio
    do : get audio part from the input video
    param : VideoFileClip object


>
    function name : getTTS
    do : make a list to save TTS file names, list length is count of TTS files
    param :
        items - audio file name list

```python
   def getTTS(self, items):
        TTS_audio = []
        for item in items:
            # TTS_audio.append(AudioFileClip("../TTS/kor_FAST" + str(i+1) + ".wav"))
            TTS_audio.append(AudioFileClip(item))
        return TTS_audio`
```

Receive TTS files based on video and script excel files and save them to **one list** for audio editing.
>
    function name : getTimestamp
    do : return timestamp list to insert TTS file
    param : 
Save the location to insert TTS to insert TTS.

>
    function name : setAudio
    do : edit audio file with TTS list
    param :
        audio - original audio file
        tts - tts file list (getTTS())
        timestamp - time list to insert TTS (getTimestamp())
Audio synthesis

>
    function name : setVideo
    do : make final video with edited audio
    param :
        name - video name for making
        audio - edited audio file (setAudio())
        video - original video to composite

Synthesize new created audio files to existing video voice

**In main function, import this module as Audio**
```python
   from EditAudio import EditAudio as Audio
```
```python
   def makeMovie(self):
        QMessageBox.warning(self, '경고', '영상 제작을 시작합니다. \n응답없음이 떠도 종료하지 마세요.\n확인을 누르면 진행됩니다.')

        # make input parameter (tts time list)
        input_list = []
        tts_file_list = []  # file list

        for n, value in enumerate(self.timeline_list):  # loop over items in first column
            if self.insert_TTS.item(n, 0) is None:
                self.insert_TTS.setItem(n, 0, QTableWidgetItem(''))
            item = self.insert_TTS.item(n, 0).text()
            if item != '':
                input_list.append(value)
                tts_file_list.append(item)

        obj = Audio(self.file[0], input_list)
        obj.setVideo(obj.videoName,
                     obj.setAudio(obj.getOriginalAudio(obj.video),
                                  obj.getTTS(tts_file_list)),
                     obj.video)

        QMessageBox.information(self, '영상 제작 완료', '제작이 완료되었습니다.')
```
and In this part,
after passing values to the ```Audio``` object based on the information input by the user, the returned video is stored in directory.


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

