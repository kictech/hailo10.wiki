https://github.com/hailo-ai/

Hailo AI의 GitHub Repository 
전체적인 구조는 하드웨어 가속기(Hailo-8, Hailo-10, Hailo-15)를 활용하기 위한 **런타임 프레임워크, 모델 최적화 도구, 그리고 활용 예제**로 구분된다.

### 1. 핵심 런타임 및 인프라 (Core Infrastructure)

* **`hailort`**: Hailo 장치용 오픈 소스 추론 프레임워크다. C++ 기반이며 Python API(`pyhailort`)와 GStreamer 플러그인(`hailonet`)을 포함한다. PCIe 드라이버와 펌웨어 관리 기능이 들어있는 가장 중요한 저장소다.
* **`hailo-apps`**: 최신 애플리케이션 통합 저장소다. 객체 탐지, 세그멘테이션, 포즈 추정 등 다양한 파이프라인 애플리케이션과 독립 실행형 앱들이 포함되어 있다.
* **`tappas`**: 고성능 비디오 처리 파이프라인을 구축하기 위한 템플릿과 API를 제공한다. 현재는 많은 예제가 `hailo-apps`로 이전되는 추세지만, 여전히 C++ 기반의 복잡한 파이프라인 설계에 핵심적인 역할을 한다.

### 2. 모델 최적화 및 배포 (Model & Intelligence)

* **`hailo_model_zoo`**: ONNX/TFLite 모델을 Hailo 전용 바이너리 포맷(HEF)으로 컴파일하고 성능을 측정하는 환경을 제공한다. 다양한 사전 훈련된 모델(YOLO 시리즈, ResNet 등)의 설정 파일과 가이드를 포함한다.
* **`hailo-CLIP`**: 실시간 제로샷(Zero-shot) 분류기 앱이다. 텍스트 입력을 통해 실시간으로 비디오 내 객체를 식별하는 최신 GenAI 활용 사례를 보여준다.

### 3. 하드웨어 플랫폼별 예제 (Platform Specific)

* **`hailo-rpi5-examples`**: 라즈베리 파이 5용으로 특화된 예제 모음이다. GStreamer 기반의 기본 파이프라인(Detection, Pose, Seg)과 Hailo-8L/Hailo-8 가속기 최적화 가이드를 제공한다.
* **`meta-hailo-soc`**: Hailo-15와 같은 Vision Processor Unit용 Linux 배포판(Yocto 프로젝트) 제작을 위한 레이어들이다.

### 4. 미디어 및 DSP 도구 (Media & Processing)

* **`hailo-media-library`**: Hailo-15의 비디오 캡처, 인코딩, 이미지 보정 등을 제어하기 위한 C++ API다.
* **`hailodsp`**: DSP를 이용해 이미지 처리를 가속화하는 런타임 라이브러리다.

### 요약 및 제언

분석 결과, 현재 Hailo의 소프트웨어 생태계는 **GStreamer 기반의 파이프라인**을 표준으로 채택하고 있다.

* 하일로 하드웨어를 처음 도입한다면 `hailort`와 `hailo_model_zoo`를 먼저 살펴봐야 한다.
* 라즈베리 파이 5를 사용 중이라면 `hailo-rpi5-examples`가 가장 직접적인 참조 모델이 될 것이다.
* 최근에는 GenAI 관련하여 `hailo-apps` 내의 `gen_ai_apps`를 통해 LLM, VLM과의 연동 예제도 확장하고 있다.