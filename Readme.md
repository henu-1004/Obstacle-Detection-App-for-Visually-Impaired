# 🚶‍♂️ Blind Pedestrian Risk Detection System

> **YOLOv8 기반 시각장애인 보행자 위험 감지 시스템**  
> 객체 탐지, 객체 추적, 깊이 추정, 음성 안내를 결합하여 시각장애인 및 교통 약자의 보행 안전을 보조하는 캡스톤디자인 팀 프로젝트입니다.

![React Native](https://img.shields.io/badge/React%20Native-0.76-61DAFB?logo=react)
![Node.js](https://img.shields.io/badge/Node.js-20.11.1-339933?logo=node.js)
![Python](https://img.shields.io/badge/Python-3.12.7-3776AB?logo=python)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Object%20Detection-111111)
![Status](https://img.shields.io/badge/Status-Capstone%20Prototype-orange)

---

## 📌 Project Overview

**Blind Pedestrian Risk Detection System**은 시각장애인 및 교통 약자의 보행 안전을 지원하기 위한 실시간 위험 감지 시스템입니다.

최근 전동 킥보드, 전동 자전거 등 개인형 이동수단이 도심에서 빠르게 증가하면서 보행자의 안전 문제가 커지고 있습니다. 특히 시각장애인은 주변 위험 요소를 시각적으로 파악하기 어렵기 때문에, 갑작스럽게 접근하는 자전거, 오토바이, 킥보드와 같은 이동체에 더 취약할 수 있습니다.

본 프로젝트는 스마트폰 또는 개인 이동형 보조 장비에 부착 가능한 카메라를 활용해 주변 영상을 입력받고, 객체 탐지 모델과 위험도 계산 로직을 통해 위험 상황을 감지하는 것을 목표로 했습니다.

시스템은 YOLOv8을 활용해 자동차, 사람, 자전거, 오토바이, 킥보드 등 주요 객체를 탐지하고, Kalman Filter로 객체 움직임을 추적하며, MiDaS로 객체의 상대적 깊이를 추정합니다. 이후 객체가 사용자에게 가까워지는지를 판단하고, 위험 상황으로 판단될 경우 TTS(Text-to-Speech)를 통해 음성 안내를 제공합니다.

---

## 🖼️ Preview

<p align="center">
  <img src="./images/ex.png" width="450" alt="Object detection and risk visualization preview">
</p>

<p align="center">
  <em>Object detection and risk visualization preview</em>
</p>

---

## 👥 Team

| Name | Role |
|---|---|
| 박진성 | Team Member |
| 김성연 | Team Member |
| 김남규 | Team Member |
| 서현우 | Planning / Research / Documentation |
| 서재민 | Planning / Research / Documentation |

> 구현 코드의 주요 작성자는 원본 레포지토리 기여자를 따르며, 본인은 아이디어 구체화, 기술 조사, 비교 분석, 보고서 구성 측면에서 참여했습니다.

---

## 📅 Project Period

```text
2024.12.07 ~ 2024.12.20
```

---

## 🎯 Project Goal

본 프로젝트의 목표는 시각장애인 및 교통 약자를 위한 **실시간 보행 안전 보조 시스템**을 설계하는 것입니다.

주요 목표는 다음과 같습니다.

- 보행 중 접근하는 위험 객체 탐지
- 자전거, 오토바이, 킥보드 등 개인형 이동수단 인식
- 객체의 이동 방향과 거리 변화 분석
- 위험 상황 발생 시 음성 안내 제공
- 스마트폰 또는 개인 이동형 장비에 부착 가능한 보조 시스템 설계
- 기존 보행 보조 장치의 휴대성 및 접근성 한계 보완

---

## 🛠️ Tech Stack

| Category | Stack |
|---|---|
| Computer Vision | YOLOv8 |
| Object Tracking | Kalman Filter |
| Depth Estimation | MiDaS |
| Language | Python, JavaScript / TypeScript |
| AI Framework | PyTorch |
| Image Processing | OpenCV |
| Mobile App | React Native |
| Backend | Node.js, Express |
| Communication | HTTP API, Socket Programming |
| Alert | TTS(Text-to-Speech) |
| Dataset | AI-Hub ADAS Dataset |

---

## 🏗️ Repository Structure

```text
.
├── App.tsx                         # React Native camera capture and TTS client
├── Server/
│   ├── app.py                      # YOLOv8 + MiDaS risk detection script
│   ├── best.pt                     # Trained YOLOv8 model weight
│   ├── package.json                # Node.js server dependencies
│   ├── server.js                   # Express upload and TTS relay server
│   ├── templates/index.html
│   └── uploads/1.jpg               # Uploaded frame sample / runtime input
├── docs/                           # Final report and exhibition panel documents
├── images/ex.png                   # README preview image
└── Readme.md
```

---

## 🔁 System Flow

```text
Camera Input
    ↓
React Native App captures frames
    ↓
Node.js Server receives uploaded image
    ↓
YOLOv8 Object Detection
    ↓
Object Tracking with Kalman Filter
    ↓
Depth Estimation with MiDaS
    ↓
Risk Score Calculation
    ↓
TTS Voice Alert
```

시스템은 실시간 카메라 영상을 입력받아 객체를 탐지하고, 객체의 움직임과 깊이 변화를 종합하여 위험도를 계산합니다. 위험 객체로 판단되면 사용자에게 음성으로 경고를 전달합니다.

---

## 🧩 Core Features

### 1. YOLOv8 Object Detection

YOLOv8 모델을 활용하여 보행자 주변의 객체를 탐지합니다.

탐지 대상 클래스는 다음과 같습니다.

- Car
- Human
- Bicycle
- Motorcycle
- Kickboard

기존 YOLOv8 모델에는 전동 킥보드 클래스가 별도로 존재하지 않았기 때문에, 프로젝트 목적에 맞게 클래스를 추가하여 학습했습니다.

학습 데이터는 YOLOv8 형식에 맞게 전처리했습니다.

```text
class_id center_x center_y width height
```

객체 탐지 정확도를 높이기 위해 confidence가 일정 기준 이상인 객체만 위험도 계산 대상으로 사용했습니다.

### 2. Kalman Filter Object Tracking

동영상은 연속된 프레임으로 구성되기 때문에, 프레임마다 탐지된 객체 위치에는 오차가 발생할 수 있습니다.

이를 보완하기 위해 Kalman Filter를 활용하여 객체의 위치와 움직임을 추적했습니다. Kalman Filter는 이전 프레임의 상태를 바탕으로 다음 프레임에서의 객체 위치를 예측하고, 실제 탐지 결과와 비교해 오차를 보정합니다.

이를 통해 객체가 사용자의 방향으로 접근하는지, 멀어지는지 판단하는 데 활용했습니다.

### 3. MiDaS Depth Estimation

2D 영상만으로는 객체가 실제로 가까이 있는지 멀리 있는지 판단하기 어렵습니다.

이를 보완하기 위해 MiDaS 모델을 활용하여 입력 이미지의 depth map을 생성했습니다. MiDaS는 이미지 내 각 위치의 상대적인 깊이를 추정하며, 가까운 객체는 밝게, 먼 객체는 어둡게 표현되는 depth map을 생성합니다.

탐지된 객체의 bounding box 영역에서 깊이 값을 추출하여, 객체가 사용자에게 가까워지고 있는지 판단하는 요소로 사용했습니다.

### 4. Bounding Box Change Rate

보행자의 시점에서 객체가 가까워질수록, 영상 속 객체의 bounding box 크기는 점점 커집니다.

본 프로젝트에서는 이 특징을 활용하여 bounding box 크기 변화율을 계산했습니다. 매 프레임마다 변화율을 계산하면 작은 탐지 오차에도 민감하게 반응할 수 있기 때문에, 일정 프레임 간격을 두고 변화율을 계산하도록 설계했습니다.

보고서에서는 시각장애인의 평균 보행속도를 기준으로 보행자의 평균 bounding box 변화율을 분석하고, 위험 판단을 위한 임계값을 설정하는 방식으로 위험도 계산 기준을 구성했습니다.

### 5. Risk Score Calculation

위험 상황은 단순히 객체가 탐지되었는지만으로 판단하지 않았습니다.

다음 요소들을 종합하여 위험도를 계산했습니다.

- 객체 탐지 confidence
- Bounding box 크기 변화율
- Kalman Filter 기반 객체 이동 추적
- MiDaS 기반 깊이 변화율
- 객체가 사용자에게 가까워지는 방향성

위험도가 설정된 기준을 넘을 경우, 해당 객체를 위험 객체로 판단하고 사용자에게 음성 안내를 제공합니다.

### 6. TTS Voice Alert

위험 상황으로 판단된 경우, 사용자가 즉시 인지할 수 있도록 TTS(Text-to-Speech)를 활용한 음성 안내를 제공합니다.

시각장애인을 대상으로 하는 시스템 특성상, 시각적 표시보다 음성 안내가 핵심적인 사용자 인터페이스로 설계되었습니다.

### 7. Mobile Application & Server

React Native와 Node.js를 활용하여 애플리케이션과 서버 구조를 구성했습니다.

사용자는 애플리케이션에서 카메라 입력을 시작하고, 서버는 입력된 이미지를 모델에 전달하여 위험도를 계산합니다. 이후 위험 상황에 대한 결과를 사용자에게 전달하는 방식으로 동작합니다.

---

## 📊 Dataset

본 프로젝트는 AI-Hub의 ADAS AI 인지모델 학습용 데이터를 활용했습니다.

보고서 기준으로 전체 데이터 중 개인형 이동장치가 포함된 이미지를 추출하고, 그중 bounding box가 큰 이미지를 선별하여 학습에 사용했습니다.

| Item | Description |
|---|---|
| Source | AI-Hub ADAS AI Dataset |
| Extracted Images | 6,000 |
| Training Images | 3,176 |
| Image Resize | 1920x1080 → 640x640 |
| Classes | Car, Human, Bicycle, Motorcycle, Kickboard |

---

## 📈 Results

YOLOv8 모델 학습 결과는 다음과 같습니다.

| Metric | Value |
|---|---:|
| Precision | 0.81188 |
| Recall | 0.6784 |
| mAP50 | 0.774 |

Class-wise mAP50 결과는 다음과 같습니다.

| Class | mAP50 |
|---|---:|
| Car | 0.903 |
| Human | 0.800 |
| Bicycle | 0.609 |
| Kickboard | 0.717 |
| Motorcycle | 0.842 |

객체 탐지 결과를 바탕으로 bounding box 변화율, depth 변화율, 이동 방향성을 종합하여 위험 객체를 판단하고, 위험 객체는 시각적으로 강조하여 표시했습니다.

---

## 🚀 How to Run

> [!IMPORTANT]
> 현재 레포지토리는 캡스톤 프로토타입 결과물을 정리한 형태입니다. React Native 전체 프로젝트 설정 파일과 Python 의존성 파일은 포함되어 있지 않으므로, 실행 전 아래의 확인 사항을 먼저 점검해야 합니다.

### Prerequisites

- Node.js 20.x
- Python 3.12.x
- Android Studio 또는 React Native 실행 환경
- Python packages: `opencv-python`, `numpy`, `torch`, `ultralytics`, `requests`
- React Native packages: `react-native-vision-camera`, `axios`, `react-native-tts`

### 1. Install Node.js Server Dependencies

```bash
cd Server
npm install
```

### 2. Configure Server Address

현재 클라이언트와 서버 코드에는 개발 당시 사용한 IP 주소가 직접 입력되어 있습니다.

- `App.tsx`: `http://59.19.113.82:3003`
- `Server/server.js`: `hostname = "59.19.113.82"`
- `Server/app.py`: `url = "http://59.19.113.82:3003/tts"`

로컬에서 실행하려면 위 주소를 실행 환경에 맞게 `localhost`, PC의 LAN IP, 또는 배포 서버 주소로 변경해야 합니다.

### 3. Configure Model and Image Paths

`Server/app.py`에는 Windows 로컬 절대 경로가 포함되어 있습니다.

```python
model = YOLO(r"C:\Users\1503\Desktop\University\Flask_Server\best.pt")
image = cv2.imread(r"C:\Users\1503\Desktop\University\Flask_Server\uploads\1.jpg")
file_path = r"C:\Users\1503\Desktop\University\Flask_Server\uploads\1.jpg"
```

레포지토리 기준으로 실행하려면 `Server/best.pt`, `Server/uploads/1.jpg`처럼 상대 경로로 변경하는 것을 권장합니다.

### 4. Run Node.js Upload/TTS Server

```bash
cd Server
node server.js
```

### 5. Run Python Detection Script

```bash
cd Server
python app.py
```

### 6. Run React Native App

현재 레포지토리에는 `App.tsx`만 포함되어 있으므로, 별도의 React Native 프로젝트에 `App.tsx`와 필요한 패키지를 추가한 뒤 실행해야 합니다.

```bash
npm install
npx react-native run-android
```

애플리케이션에서 `Start Capture` 버튼을 누르면 카메라 프레임을 서버로 전송하고, 위험 상황 감지 결과에 따라 TTS 안내를 재생합니다.

---

## ⚠️ Current Limitations

- React Native 전체 프로젝트 파일(`package.json`, Android/iOS 설정 등)이 루트에 포함되어 있지 않아 `App.tsx` 단독으로는 바로 실행할 수 없습니다.
- Python 의존성 목록(`requirements.txt`)이 없어 실행 환경 재현이 어렵습니다.
- 서버 주소와 Python 파일 경로가 하드코딩되어 있어 다른 환경에서 실행하려면 수동 수정이 필요합니다.
- `Server/app.py`는 현재 단일 업로드 이미지(`uploads/1.jpg`)를 반복 처리하는 구조에 가깝기 때문에, 실시간 스트리밍 구조로 확장할 여지가 있습니다.
- `Server/node_modules`는 일반적으로 Git에 포함하지 않는 것이 권장됩니다. 대신 `package.json`과 `package-lock.json`으로 의존성을 관리하는 편이 좋습니다.
- 모델 파일(`best.pt`)은 크기가 커질 수 있으므로 Git LFS 또는 별도 다운로드 링크를 고려할 수 있습니다.

---

## 💡 Suggested Improvements

README 검토 기준으로 다음 개선을 우선 적용하면 레포지토리 완성도가 더 높아질 수 있습니다.

1. **실행 재현성 강화**
   - `requirements.txt` 추가
   - 루트 React Native `package.json` 또는 앱 생성 방법 추가
   - `.env.example`로 서버 주소, 모델 경로, 업로드 경로 관리

2. **코드 구조 개선**
   - 하드코딩된 IP와 Windows 절대 경로 제거
   - Python detection logic을 함수 또는 API 서버 형태로 분리
   - Node.js 서버와 Python 추론 프로세스 간 책임 분리 명확화

3. **문서 신뢰도 강화**
   - 학습 조건(epoch, batch size, image size, train/validation split) 추가
   - 평가 데이터 기준과 confusion matrix 또는 예측 예시 추가
   - AI-Hub 데이터 사용 범위와 라이선스/출처 표기 보강

4. **사용자 안전 관점 보강**
   - 음성 안내 빈도 제한, 중복 안내 방지, 긴급도별 안내 문구 정의
   - 오탐/미탐 상황에서의 안전 주의사항 명시
   - 실제 보행 보조 도구가 아닌 프로토타입임을 명확히 표시

5. **GitHub 관리 개선**
   - `node_modules` 제거 및 `.gitignore` 추가
   - 모델 파일 관리 정책 정리
   - 프로젝트 데모 영상 또는 GIF 추가
   - 원본 레포지토리/기여자 링크가 있다면 명시

---

## 📌 Version

| Tool | Version |
|---|---|
| React Native | 0.76 |
| Metro | 0.81.0 |
| Android Gradle Plugin | 8.6.0 |
| Gradle | 8.10.2 |
| Python | 3.12.7 |
| Node.js | 20.11.1 |

---

## 👤 My Contribution

본 프로젝트에서 저는 코드 구현보다는 **아이디어 구체화, 기술 조사, 논문 및 관련 기술 비교, 보고서 구성**을 중심으로 참여했습니다.

프로젝트 초기 단계에서 시각장애인과 교통 약자의 보행 안전 문제를 중심으로 문제 상황을 정리하고, 개인형 이동수단 증가로 인해 발생할 수 있는 위험을 실시간으로 감지하는 시스템 아이디어를 구체화하는 데 참여했습니다.

또한 YOLOv8, MiDaS, Kalman Filter와 같은 주요 기술이 프로젝트 목표에 어떻게 활용될 수 있는지 조사하고, 객체 탐지, 객체 추적, 깊이 추정을 결합하는 방식이 기존 보행 보조 기술과 어떤 차별점을 가질 수 있는지 비교했습니다.

주요 기여 내용은 다음과 같습니다.

- 시각장애인 및 교통 약자를 위한 보행 안전 보조 시스템 아이디어 구체화
- 개인형 이동장치 증가와 보행자 안전 문제 관련 배경 조사
- YOLOv8, MiDaS, Kalman Filter 등 관련 기술 조사 및 비교
- 기존 보행 보조 장치와 스마트폰 기반 객체 탐지 방식의 차이 분석
- 위험도 계산 요소 논의 참여
  - Bounding Box 변화율
  - MiDaS 기반 깊이 변화율
  - 객체 이동 방향 기반 접근 위험 판단
- 캡스톤 최종보고서 및 전시 패널 내용 구성 참여
- 프로젝트의 사회적 필요성, 기대효과, 활용 가능성 정리

본 레포지토리는 팀 프로젝트 결과물을 포트폴리오용으로 정리한 fork 레포지토리이며, 구현 코드의 주요 작성자는 원본 레포지토리 기여자를 따릅니다.

---

## 🧠 What I Learned

이 프로젝트를 통해 AI 기반 기술이 사회적 약자의 안전 문제 해결에 어떻게 활용될 수 있는지 고민할 수 있었습니다.

특히 객체 탐지 모델 하나만으로는 실제 위험 상황을 판단하기 어렵고, 객체의 이동 방향, 크기 변화, 깊이 정보, 사용자와의 상대적 거리 변화까지 함께 고려해야 한다는 점을 이해했습니다.

또한 시각장애인을 위한 보조 시스템에서는 단순한 탐지 정확도뿐 아니라, 실시간성, 음성 안내 방식, 휴대성, 사용자의 실제 보행 환경이 함께 고려되어야 한다는 점을 배웠습니다.

기술 조사와 논문 비교 과정에서는 YOLOv8, MiDaS, Kalman Filter가 각각 독립적으로 사용되는 기술이 아니라, 위험도 계산이라는 하나의 목적을 위해 결합될 수 있다는 점을 확인했습니다.

---

## 📚 Keywords

- YOLOv8
- MiDaS
- Kalman Filter
- Computer Vision
- Object Detection
- Object Tracking
- Depth Estimation
- Risk Detection
- React Native
- Node.js
- Python
- OpenCV
- PyTorch
- TTS
- Assistive Technology
- Blind Pedestrian Safety
- Capstone Design
