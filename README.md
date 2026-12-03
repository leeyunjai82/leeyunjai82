<h2 align="center">이윤재 · Yunjai Lee</h2>

<p align="center">
  <b>Embedded · On-device AI · Robotics</b><br>
  <a href="https://pibo.circul.us">Circulus</a>에서 교육용 AI 로봇 <b>piBo · piBrain</b>과 교육 브랜드 <b>THE MAKER</b>의 하드웨어·소프트웨어를 만듭니다.
</p>

<p align="center">
  <a href="https://github.com/themakerrobot"><img src="https://img.shields.io/badge/THE_MAKER-themakerrobot-222?logo=github" alt="themakerrobot"></a>
  <a href="https://github.com/yjworks"><img src="https://img.shields.io/badge/Personal-yjworks-222?logo=github" alt="yjworks"></a>
  <a href="https://huggingface.co/leeyunjai"><img src="https://img.shields.io/badge/Hugging_Face-leeyunjai-FFD21E?logo=huggingface&logoColor=000" alt="Hugging Face"></a>
  <a href="https://pypi.org/project/easydetect/"><img src="https://img.shields.io/pypi/v/easydetect?label=easydetect&color=2b7489" alt="easydetect"></a>
</p>

---

클라우드 없이 **기기 안에서 끝나는 AI**를 만듭니다.
카메라와 로봇이 있는 현장 — 교실, 공장, 휴머노이드 — 에서 인터넷이 끊겨도 돌아가는 것이 기준입니다.

```text
Inference  OpenVINO (Intel CPU · GPU · NPU) · ONNX Runtime · PyTorch · MediaPipe · TF.js
Vision     RealSense D405/D435i · anomalib(PatchCore) · OpenCV · dlib
Robotics   Unitree H2 · URDF · IK · ACT 정책 학습/추론 · piBo · Raspberry Pi
App        Python · FastAPI · Three.js · Blockly · Pyodide · Node.js
```

## 로봇 · 산업 시연

| 프로젝트 | 내용 |
|---|---|
| [**h2-motion-control**](https://github.com/leeyunjai82/h2-motion-control) | Unitree H2 휴머노이드 박스 잡기·건네기 시연. RealSense D435i 박스 인식(OpenVINO GPU), 머리 카메라 얼굴·행동 인식(NPU), 팔 IK, 3D URDF 대시보드, 에피소드 수집 → ACT 학습 → OpenVINO 추론까지 기능별 HTTP 서버로 분리 |
| [**factory-anomaly-demo**](https://github.com/leeyunjai82/factory-anomaly-demo) | RealSense D405 + anomalib PatchCore 비지도 부품 이상탐지. 정상품만 학습, 조명·반사에 강한 depth 모드, FastAPI 웹 HMI에서 수집·학습·판정, OpenVINO 엣지 추론 |
| [**urdf-sim**](https://github.com/leeyunjai82/urdf-sim) | 설치 없는 브라우저 URDF 시뮬레이터. 관절 슬라이더, 포즈 저장, 타임라인 모션 편집. [데모](https://leeyunjai82.github.io/urdf-sim/) |

## THE MAKER — 교실용 AI 교육 도구

서큘러스의 교육 브랜드. 전부 **인터넷 없이, 데이터가 기기 밖으로 나가지 않게** 만듭니다. → [themakerrobot](https://github.com/themakerrobot)

| 프로젝트 | 내용 |
|---|---|
| [**easydetect**](https://github.com/themakerrobot/easydetect) | 세 줄로 검출·학습·내보내기 하는 실시간 객체 검출 패키지. Apache-2.0 코드·COCO 가중치, NMS 없음, Intel CPU/NPU·Raspberry Pi에서 실행. 공개 데이터셋 200여 종 모델은 [easydetect hub](https://huggingface.co/leeyunjai/easydetect-hub) |
| [**easydetect lab**](https://github.com/themakerrobot/easydetect-lab) | 내 사진으로 사물 인식 AI 만들기. 데이터 추가 → 라벨링 → 학습 → 테스트 → 내보내기(ONNX · OpenVINO), 교실 노트북 CPU에서 오프라인 학습 |
| [**Edge Lab**](https://github.com/themakerrobot/edge-lab) | 압축 풀고 실행하면 끝나는 오프라인 AI 실습. AI 16종 체험, 블록·파이썬 코딩, 직접 가르치기. Intel AI PC CPU·GPU·NPU 분산 실행 |
| [**AI Lab**](https://themakerrobot.github.io/ai-lab/) | 설치 없는 브라우저 AI 학습지. 체험 → 가르치기 → 강화학습 → 순서도·블록·파이썬 작품 만들기 |
| [**pibo-connect**](https://github.com/themakerrobot/pibo-connect) | 교실의 파이보·파이브레인을 브라우저 한 장에서 찾고, 점호하고, 같은 코드를 한 번에 실행 |
| [**Pibo Lab**](https://pibo-lab.themaker.workers.dev/) | 화면 속 파이보로 하는 수업 준비 |
| [**openpibo guide**](https://themakerrobot.github.io/openpibo-guide/) | piBo · piBrain OS 버전별 문서와 파이썬·블록 예제 ([예제 리포](https://github.com/themakerrobot/openpibo-examples)) |

## 개인 작업 — [yjworks](https://github.com/yjworks)

- [**AI Shot**](https://dibrain.dev/ai-shot/) — 동작을 하면 저절로 찍히는 카메라. 나만의 동작을 1초 만에 가르쳐 셔터로 사용. 영상·소리·사진 모두 브라우저 밖으로 나가지 않음
- [**딴짓**](https://dibrain.dev/games/) — 천하삼분·꿈마을·오목·장기·테트리스 등 14종 게임 모음. 서버·계정 없는 오프라인 PWA
- [**googletrans-python**](https://github.com/yjworks/googletrans-python) — API 키·의존성 없는 한 줄 Google 번역 (PyPI)
- [**oled-disp**](https://github.com/yjworks/oled-disp) · [**ssd1306-oled**](https://github.com/yjworks/ssd1306-oled) — Raspberry Pi SSD1306 OLED 드라이버 (Node.js · Python, 한글 폰트)
- [**wpi-node**](https://github.com/yjworks/wpi-node) — wiringPi Node.js 바인딩 (GPIO · PWM)
- [**simple-face-recognition**](https://github.com/yjworks/simple-face-recognition) · [**aruco-marker**](https://github.com/yjworks/aruco-marker) — Raspberry Pi 얼굴 인식·ArUco 마커 예제

---

<p align="center">
  <a href="https://yjworks.github.io/">DigitalBrain 블로그</a> ·
  <a href="https://blog.naver.com/leeyunjai">Naver Blog</a> ·
  <a href="https://pibo.circul.us">pibo.circul.us</a> ·
  교육·도입 문의 <a href="mailto:info@circul.us">info@circul.us</a>
</p>
