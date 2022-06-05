# 화면 해설 프로그램 
> Screen Commentary Program
## 1. Motivation Pre-investigation
* Barrier-free means a living environment without obstacles, and refers to a movement to break down physical and institutional barriers to create a society where the elderly and the disabled can live comfortably. The screen commentary service is also included in the barrier-free area, and our group thought about what makes it difficult for the visually impaired to interact with various media. Starting from this idea, can the visually impaired be able to enjoy all YouTube videos? As a question, I thought of a screen commentary service for YouTube.

* Currently, the screen commentary service provided to the visually impaired includes TV programs/movies/Netflix, etc. It's not a small amount, but people manually view the content and make a script, and the voice actors go through the process of recording according to the script. Due to this, there is a physical limit to providing screen commentary for all programs, and since it is organized at a time that does not overlap with the regular broadcast program time, if there is a program you want to see, it is inconvenient to watch it at dawn or early in the morning.
And lastly, videos made by other people on platforms such as YouTube, not TV programs, have a big inconvenience of relying solely on sound.
If you can provide a screen commentary service through the program, you can greatly reduce the manpower, time, and cost required to produce the video.

     ![image](https://user-images.githubusercontent.com/103511161/172038176-aa334a27-8821-4ff5-8b5d-75f2ea21de75.png)

## 2. Program Description
* **Example implementation**

  The format of the program we considered is a computer program, and if it is improved to a web version later, more users will be able to use it.
For the direction of the screen commentary service, we referred to the Screen Commentary 365 rule, focusing on selecting what content is needed for the visually impaired.

  ![image](https://user-images.githubusercontent.com/103511161/172038430-82357c66-25fc-4064-a6f4-2a9e865be963.png)


* **Program outline**

  Execution : Computer program or Web page -> Extends to mobile version later

  Input type : Enter the video address in the program -> Povide screen commentary after anlaysis

* **Program direction**

  ![image](https://user-images.githubusercontent.com/103511161/172038369-142fc2f3-a2f5-48ef-8060-69614e6a395a.png)

* **Expected development process**

  ![image](https://user-images.githubusercontent.com/103511161/172039034-c3b6239f-aaa7-4589-ba3a-55efd75a0326.png)

  
  The part we need to develop is divided into 4 steps, and first we analyze what information is in the video.
Next, the algorithm decides which information to deliver among the many analyzed information.
After figuring out where the information to be delivered will be delivered by voice, it is properly inserted between the videos to guide. In this case, the location where the voice will be guided should not appear before the screen in an empty space that does not overlap with the dialogue.

  
  ![image](https://user-images.githubusercontent.com/103511161/172039063-0d227788-d045-43c8-a749-f8550653351f.png)

## 3. Detailed Development Process

* **In data analysis course, we need to analyze subtitle data, voice data, image data and meta data.**

1) voice data and subtitle data

Find the empty space in the video and insert audio used in priority algorithm. Analyze the subtitles, and compare with audio data, it is used to understand the contents of the video.

<img width="592" alt="스크린샷 2022-06-05 오후 4 37 48" src="https://user-images.githubusercontent.com/97940568/172040556-04360de7-fffb-4fae-b411-8898bf3fd53d.png">

2) image data and meta data

 Image data is used in utilized for priority algorithm through screen analysis process. Meta data is video title, hashtag, post content, etc.(identify the context of the video and use it for the priority algorithm)




* **Priority Algorithm: determine which information to guide**

An algorithm for identifying important content by comparing and analyzing image and voice information on a screen.
The more you repeat, the higher the weight, the more important it is to overlap the voice data.


* **Example Implementation**


> **Sample video (1)**

Video source: https://www.pexels.com/ko-kr/video/7709470/

In this sample video there are no metadata, audio data, we can analyze only the images in the video. We don't have to determine the voice insertion section

 **Step 1**. capture images at regular time intervals.
 
 Using python image capture

 **Step 2**. Analysis of in information in the created image.

<img width="544" alt="step2" src="https://user-images.githubusercontent.com/97940568/172041252-65f2090a-b076-4f5b-82b8-8dbec70dd495.png">
 
Using Image analysis API(kakao) and  Priority algorithm

Analyzed information: people, books, flowerpots, accessories

->A person is looking at a book. There are flower-pots and accessories.

 **Step 3**. Decide which voice guidance will be inserted.

 **Step 4**. Check where voice can be inserted.

(For this video, there is no audio data, so audio is inserted at the location where the video was analyzed)

 **Step 5**. Play audio during video playback
 ex>

<img width="577" alt="step5" src="https://user-images.githubusercontent.com/97940568/172041749-325fb8cd-3f6f-4d96-b3ad-821ce8fc25b6.png">



> **Sample video (2)**

video source : https://www.pexels.com/ko-kr/video/7709470/

Also in this sample video there are no audio data, we can analyze only the images in the video and meta data. We don't have to determine the voice insertion section

 **Step 1**. capture images at regular time intervals.

 Using python image capture

 **Step 2**. Analysis of in information in the created image.

 Using Image analysis API(kakao) and  Priority algorithm

 ->This case, use Samsung Bixby AI image analysis

<img width="577" alt="step2_2" src="https://user-images.githubusercontent.com/97940568/172041961-93e73b42-4795-46c0-80e4-880407722234.png">

 **Step 3**. Decide which voice guidance will be inserted.

 If the same scene lasts for several screenshots, skip until the scene changes. ex> 한 무리의 사람들이 테이블에 앉아있다.

 **Step 4**. Check where voice can be inserted.

 **Step 5**. Play audio during video playback

<img width="595" alt="step5_2" src="https://user-images.githubusercontent.com/97940568/172042171-3f93256d-e6f5-4e1a-9ee8-ed7634cea00f.png">

## 4. Role & Schedule

* **Role**
<img width="1432" alt="role" src="https://user-images.githubusercontent.com/97940568/172042266-8e687efc-0ed7-4429-b762-b243cd064da1.png">


* **Schedule**
<img width="1394" alt="schedule" src="https://user-images.githubusercontent.com/97940568/172042293-838a3616-1411-4c4c-80cc-5cb07d56a9ed.png">


