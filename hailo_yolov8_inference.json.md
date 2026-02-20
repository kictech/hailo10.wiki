사용자가 제공한 JSON 코드는 **라즈베리 파이 카메라 앱(`rpicam-apps`)이 Hailo NPU를 어떤 방식으로 사용할지 정의한 설계도**이다. 이 파일의 각 항목이 의미하는 바를 분석하여 설명한다.

---

<img width="979" height="666" alt="image" src="https://github.com/user-attachments/assets/e393d1de-a760-4621-8e7c-57b06aee34d1" />

{
    "rpicam-apps":
    {
        "lores":
        {
            "width": 640,
            "height": 640,
            "format": "rgb"
        }
    },

    "hailo_yolo_inference":
    {
        "hef_file_10": "/usr/share/hailo-models/yolov8m_h10.hef",
        "hef_file_8L": "/usr/share/hailo-models/yolov8s_h8l.hef",
        "hef_file_8": "/usr/share/hailo-models/yolov8s_h8.hef",
        "max_detections": 20,
        "threshold": 0.4,

        "temporal_filter":
        {
            "tolerance": 0.1,
            "factor": 0.75,
            "visible_frames": 6,
            "hidden_frames": 3
        }
    },

    "object_detect_draw_cv":
    {
        "line_thickness" : 2
    }
}
### 1. `rpicam-apps`: 입력 영상 설정

카메라에서 찍은 원본 영상을 AI 모델이 읽을 수 있는 크기로 변환하는 설정이다.

* **`lores` (Low Resolution)**: AI 모델(YOLO)은 고해상도 전체 영상을 처리하기에 너무 무겁기 때문에, 분석용으로 줄인 저해상도 영상을 따로 만든다.
* **`width/height`: 640**: 입력 영상의 크기를 640x640 픽셀로 맞춘다.
* **`format`: "rgb"**: 색상 형식을 RGB로 지정한다.

### 2. `hailo_yolo_inference`: AI 모델 및 감지 설정

가장 핵심적인 부분으로, 하드웨어 종류에 따라 어떤 `.hef` 파일을 쓸지 결정하고 감지 민감도를 조절한다.

* **모델 파일 지정**: 시스템이 감지된 NPU 종류에 따라 자동으로 파일을 선택한다.
* **`hef_file_10`**: Hailo-10H용 모델인 `yolov8m_h10.hef`를 사용한다.
* **`hef_file_8L/8`**: 구형 모델인 Hailo-8이나 8L용 모델을 지정한다.


* **`max_detections`: 20**: 화면에서 한 번에 찾을 사물의 최대 개수를 20개로 제한한다.
* **`threshold`: 0.4**: 사물을 확신하는 정도(임계값)이다. 40% 이상의 확신이 들 때만 화면에 박스를 그린다.

### 3. `temporal_filter`: 깜빡임 방지 (필터)

영상 속 사물이 잠깐 가려지거나 흔들릴 때 감지 박스가 사라졌다가 나타나는 '깜빡임' 현상을 막아주는 장치다.

* **`visible_frames`: 6**: 최소 6프레임 동안 연속으로 나타나야 사물로 인정한다.
* **`hidden_frames`: 3**: 사물이 화면에서 사라져도 3프레임 동안은 박스를 유지하며 기다려준다.

### 4. `object_detect_draw_cv`: 화면 표시 설정

분석 결과를 화면에 그릴 때의 시각적 옵션이다.

* **`line_thickness`: 2**: 사물 주위에 그려지는 사각형 박스의 선 두께를 2픽셀로 지정한다.

---

### 🔍 활용 팁

이 JSON 파일에서 **`threshold`** 값을 낮추면(예: 0.2) 더 많은 물체를 찾지만 오인식 확률이 높아지고, 높이면(예: 0.7) 확실한 물체만 찾는다. 현재 `yolov8m` 모델을 사용 중이므로 `yolov8s`보다 정확도가 높지만 연산량은 조금 더 많다.

