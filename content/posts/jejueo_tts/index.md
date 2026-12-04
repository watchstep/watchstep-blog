---
title: "🐸 Text to Speech (TTS) for Jejueo"
description: "Glow-TTS와 HiFi-GAN을 사용한 제주어 음성합성 프로젝트"
date: 2022-12-21T00:00:00+09:00
draft: false
weight: 50
categories: ["Project"]
tags: ["TTS", "Jejueo", "Glow-TTS", "HiFi-GAN"]
---

**제주어 음성합성 - Glow-TTS & HiFi-GAN 기반**

[➡️ 프로젝트 코드 (GitHub)](https://github.com/watchstep/glow-tts-jejueo)

## 1. 프로젝트 개요

 본 프로젝트에서 **Glow-TTS**(Generative Flow for Text-to-Speech)와 **HIFI-GAN**(Generative Adversarial Networks for efficient and High Fidelity speech synthesis) 모델을 사용해 딥러닝 기반 제주어 음성합성 (Text to Speech) 기능을 구현하고자 했다. 제주어 (제주 방언; Jejueo)는 표준 한국어와 매우 다를 정도로, 고유 단어 및 문법 특징을 지니고 있다. 표준 한국어 TTS 서비스는 많이 구현되었지만, 방언 TTS 서비스 부족한 편이다. 그래서 방언 특징이 두드러진 제주어 TTS 기능을 구현하고자 했다. 

### 1-1. 프로젝트 의의

 표준어 사용이 중요하지만, 방언은 해당 지역의 문화 및 정서를 담고 있다. 또한, 방언이 우리나라 언어 문화를 더 가치있게 만든다. 이러한 방언이 사라지지 않도록 노력해야 하며, 해당 프로젝트가 에 기여할 것으로 기대한다. 방언 TSS를 통해 방언의 가치를 인식하길 바란다.

### 1-2. 프로젝트 요약

 TTS 기능을 구현하기 위해서는, 아래와 같은 두 과정을 거쳐야한다. 각 과정에서 Glow-TTS와 HiFi-GAN 모델를 이용했다. 카카오 브레인에서 제공한 [Jejueo Single Speaker Speech](https://www.kaggle.com/datasets/bryanpark/jejueo-single-speaker-speech-dataset) 데이터셋을 활용해 해당 모델들을 훈련했다.

1. Text2Mel (Text to MelSpectrogram) : Glow-TTS를 사용해 텍스트를 멜스펙토그램 (MelSpectrogram)으로 변환해준다. 멜스펙토그램은 음성 처리에 유용한 데이터 형식로, 음성 데이터의 주파수를 표현한다.
2. Mel2Speech (MelSpectrogram to Speech) : HIFI-GAN를 사용해 변환한 멜스펙토그램을 음성을 변환해준다.

## 2. 코드 설명

 본 프로젝트의 디렉토리 구조는 아래와 같다. 모든 코드는 Google Colab에서 실행되었다.

```text
glow-tts-dialect
├─ korean # for preprocessing jejueo
│  ├─ __init__.py
│  ├─ ko_dictionary.py
│  ├─ ko_normalize.py
│  ├─ ko_cleaner.py
├─ model # for saving model .pth file
│  ├─ glow-tts
│  └─ hifigan
├─ prepare-data.ipynb
├─ glow-tts.ipynb 
├─ inference.ipynb
└─ hifi-gan.ipynb
```

`korean` 폴더, `model` 폴더, `prepare-data.ipynb` , `glow-tts.ipynb` , `hifi-gan.ipynb` , `inference.ipynb` 로 이루어져있다.

### 2-1. 데이터 준비 (`prepare-data.ipynb` )

 음성 데이터셋을 모델 학습에 사용할 수 있도록 준비하는 단계이다. TTS 모델를 학습하기 위해서는 음성 파일 ( `.wav` )과 음성 발화와 음성 파일 경로를 포함한 transciption 파일 ( `.csv` `.tsv` `.txt` )이 필요하다.

1. 데이터셋 다운로드에 앞서, 프로젝트 작업 환경인 Colab에서 OneDrive를 사용할 수 있도록 마운트 (mount)해줬다. 데이터셋 용량이 큰 편이었으며, Google Drive 저장용량이 부족하여 OneDrive를 사용했다. 이때, OneDrive를 Colab에 마운트하기 위해 ‘RClone’를 설치해줬다.
2.  [Jejueo Single Speaker Speech](https://www.kaggle.com/datasets/bryanpark/jejueo-single-speaker-speech-dataset) 데이터셋을 다운로드한 후, OneDrive에 압축된 데이터셋 파일을 압축해제했다. 총 10,000개의 음성 파일과 10,000개의 음성 발화 스크립트가 잘 포함되어 있는지 확인했다.
3. 일반적으로 많이 사용되는 LJS-Dataset 포맷과 같게 만들어 모델 학습에 바로 사용할 수 있도록 재구성했다.
재구성한 데이터셋 포맷은 아래와 같다.
    
    ```text
    /jss-dataset
          |
          | -> metadata.tcv
          | -> metadata.txt
          | -> /wavs
                  | -> 0.wav
                  | -> 1.wav
                  | ...
    ```
    
    `metadata.txt` 은 아래와 같이 음성 파일 기본 경로 (wavs/0.wav)와 해당 음성 파일 발화를 포함하고 있다.
    
    <img width="500" height="auto" alt="" src="image_1.png" />
    
4. 음성 파일의 sampling rate와 duration을 확인하여 TTS 모델 학습에 좋은 데이터셋인지 파악했다. 모든 음성 파일의 sampling rate는 44100 hz로,  보편적인 sampling rate였다.  모델 학습 중에 22050 hz로 resampling해줬다. 
모든 음성 파일의 duration 분포를 plot한 결과, duration이 긴 편, 짧은 편이 골고루 분포되어 있어 좋은 데이터셋이라고 파악했다. 

<img width="450" height="auto" alt="" src="image_2.png" />

<img width="450" height="auto" alt="" src="image_3.png" />

### 2-2. Glow-TTS 모델 훈련 (`glow-tts.ipynb`)

<img width="250" height="auto" alt="" src="image_4.png" />

Coqui TTS에서 제공하는 TTS 모델을 사용했다. (`pip install TTS`)

1. **음성 발화 텍스트 데이터 전처리**
   한국어 음절을 초성, 중성, 종성으로 분리하는 tokenize 함수를 만들었다. 이때, 표준 한국어에는 안 쓰이는 아래아, 옛이응, 쌍아래아와 같은 옛한글이 제주어에 사용되고 있어 해당 자음, 모음을 추가해줬다.

   ```text
   ᄀᄁᄂᄃᄄᄅᄆᄇᄈᄉᄊᄋᄌᄍᄎᄏᄐᄑ하ᅢᅣᅤᅥᅦᅧᅨᅩᅪᅫᅬᅭᅮᅯᅰᅱᅲᅳᅴᅵᆞᆢᅌᆨᆩᆪᆫᆬᆭᆮᆯᆰᆱᆲᆳᆴᆵᆶᆷᆸᆹᆺᆻᆼᆽᆾᆿᇀᇁᇂ
   ```

   특수문자나 영어 등을 전처리하는 코드를 `korean` 폴더 하위 파일인 `ko_dictionary.py` 와 `ko_normalize.py` 에서 확인할 수 있다.

   `ko_cleaner.py` 는 전처리한 문자열을 모델 학습에 사용할 수 있도록 one-hot encoding해주는 파일로, `ko_normalize.py` 에 있는 전처리 코드를 활용한 최종 전처리 파일이다.

2. **모델 학습을 위한 데이터 formatter 생성**
   데이터셋을 모델 학습에 바로 사용할 수 있도록 format을 지정하는 formatter를 `jss_formatter` 라는 이름의 함수로 만들었다.
3. **모델 구성 (config)**
   JSS (제주어 단일 화자 음성) 데이터셋을 사용해 Glow-TTS 모델 훈련할 수 있도록 데이터셋과 오디오 파일, 텍스트 파일 configuration을 만들었다.

[glow-tts-jejueo/glow-tts.ipynb at main · watchstep/glow-tts-jejueo (github.com)](https://github.com/watchstep/glow-tts-jejueo/blob/main/glow-tts.ipynb)
영상을 통해 코드를 직접 보면서  설명했습니다.

### 2-3. HiFi-GAN 모델 훈련 (`hifi-gan.ipynb`)

[glow-tts-jejueo/hifi-gan.ipynb at main · watchstep/glow-tts-jejueo (github.com)](https://github.com/watchstep/glow-tts-jejueo/blob/main/hifi-gan.ipynb)

영상을 통해 코드를 직접 보면서  설명했습니다.

### 2-4. 추론 (`inference.ipynb`)

훈련한 모델을 학습하지 않은 문장으로 추론해보았다.

음성합성 결과는 아래 데모 웹페이지에서 확인할 수 있다. 

[➡️ 데모 웹페이지 링크](https://watchstep.github.io/glow-tts-jejueo-demo/)

[https://watchstep.me/glow-tts-jejueo-demo/](https://watchstep.me/glow-tts-jejueo-demo/)

## 3. 결과 및 한계

 데모 웹페이지를 통해서 알 수 있듯이, 결론적으로, 음성합성의 결과가 좋지 않았다. 

 첫 번째 이유로는, Computer Vision이나 자연어 처리 분야보다 TTS (Text to Speech) 딥러닝 분야가 생소했고, 훈련 과정이 Text를 스펙토그램으로 만들고, 스펙토그램을 다시 Speech로 만드는 2 Stage 훈련과정이라 쉽게 느껴지지는 않았다.

 또한, 음성 데이터셋이다보니 데이터셋가 큰 편이며, 음성 파일이 10,000개로 모델을 학습하는 데에 정말 정말 많은 시간이 걸렸다. 처음 생각은 총 1,000 step으로 충분히 모델을 훈련시키고자 했다. 
그러나 1 step를 학습하는 데에도 최소 2시간이며, 배치 사이즈를 많이 줄였음에도 불구하고, 메모리 부족 문제가 많이 발생하여 1 step 학습하는 것도 어려웠다. 

고성능 GPU가 없기 때문에, Google Colab Pro를 사용해 모델 학습했음에도 불구하고, 1 step을 학습하는 것도 정말 정말 힘들었다. 1,000 step은 학습해야 충분히 좋은 음성합성 결과를 보일텐데, 1 step밖에 학습시키지 못했다.

이에 관해서 보완을 어떻게 해야할지는 더 공부해야 할 것 같다.
