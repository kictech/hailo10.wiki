---
참고 : https://www.raspberrypi.com/documentation/computers/ai.html

## 1. 개요

본 보고서는 라즈베리파이 5와 Hailo-10H NPU 가속기를 결합하여 엣지 환경에서 구동 가능한 AI 시스템을 구축하고, 소형 언어 모델(SLM) 3종의 성능을 비교 검증한 과정을 기록한다. 하드웨어 안정성부터 소프트웨어 스택 구축, 그리고 실제 추론 성능 분석까지의 전 과정을 상세히 다룬다.

---

## 2. 라즈베리파이 OS 설치 및 초기 환경 설정

### 2.1 OS 설치 및 시스템 업데이트

최신 커널 지원과 하드웨어 호환성을 위해 **64-bit Raspberry Pi OS (Trixie)**를 선택하여 설치했다.

```bash
# 시스템 패키지 최신화
sudo apt update && sudo apt full-upgrade -y

# 필수 빌드 도구 및 커널 헤더 설치
sudo apt install build-essential cmake git raspberrypi-kernel-headers -y

```

### 2.2 하드웨어 최적화 (PCIe Gen 3 활성화)

Hailo-10H의 데이터 대역폭을 확보하기 위해 PCIe 슬롯을 Gen 3 모드로 강제 설정해야 한다.

```bash
# 설정 파일 수정
sudo nano /boot/firmware/config.txt

# 파일 하단에 아래 내용 추가
dtparam=pciex1_gen=3

# 시스템 재부팅
sudo reboot

```

---

## 3. Hailo-10H 하드웨어 테스트 및 드라이버 설치

### 3.1 드라이버 및 HailoRT 설치

NPU 제어를 위한 런타임 라이브러리와 드라이버를 설치하고 인식을 확인한다.

```bash
# 하드웨어 스캔 (인식 확인)
hailortcli scan

# NPU 상태 모니터링 활성화 확인
hailortcli monitor

```

### 3.2 펌웨어 업데이트 및 하드웨어 안정성 검증

NPU의 안정적인 구동을 위해 최신 펌웨어를 적용하고 전력 상태를 점검한다.

```bash
# NPU 펌웨어 업데이트
hailortcli fw-control --update

# 전압 강하 및 스로틀링 이력 확인
vcgencmd get_throttled

```

> **진단 결과**: `throttled=0x0` 확인. 부팅 이후 전압 강하나 과열로 인한 성능 제한이 전혀 없었음을 증명함.

---

## 4. AI SW 스택 및 LLM 서버 구축

### 4.1 Vision AI 프레임워크 구축

GStreamer 기반의 TAPPAS를 설치하여 NPU의 기본적인 가속 기능을 검증한다. 라이브러리 경로 오류 방지를 위해 환경 변수를 설정한다.

```bash
# 라이브러리 경로 등록
echo 'export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib' >> ~/.bashrc
source ~/.bashrc
sudo ldconfig

```

### 4.2 hailo-ollama 엔진 빌드 및 실행

NPU 최적화 모델 추론을 위해 `hailo-ollama` 서버를 구축한다.

```bash
# 서버 실행 (NPU 모니터링 활성화 옵션 포함)
HAILO_MONITOR=1 ./hailo-ollama serve

```

---

## 5. 소형 언어 모델(SLM) 배치 및 관리

LLM 모델은 메타데이터(`manifests`)와 가중치 데이터(`blobs`)로 관리된다. API 호출 시 헤더 누락으로 인한 500 에러를 방지해야 한다.

```bash
# 모델 다운로드(Pull) 예시 (JSON 헤더 명시 필수)
curl http://localhost:8000/api/pull \
     -H "Content-Type: application/json" \
     -d '{"model": "manifests:llama3.2"}'

```
<img width="832" height="439" alt="image" src="https://github.com/user-attachments/assets/e4ed5e4f-fff4-4710-9caa-812edebb0cf8" />

---

## 6. CLI 기반 성능 벤치마킹 및 결과 분석

동일한 질문 세트를 통해 `qwen2:1.5b`, `llama3.2:3b`, `deepseek_r1:1.5b` 모델을 비교 테스트했다. [cite: 2026-02-10]

### 6.1 테스트 시나리오 및 실행 커맨드

#### **A. 기초 상식 테스트 (수도 질문)**

```bash
curl -s -N http://localhost:8000/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "model": "모델명",
       "messages": [{"role": "user", "content": "대한민국의 수도는 어디인지 딱 한 단어로만 대답해."}],
       "stream": true
     }' | jq -j '.message.content'

```

#### **B. 논리 및 산수 테스트**

```bash
curl -s -N http://localhost:8000/api/chat \
     -H 'Content-Type: application/json' \
     -d '{
       "model": "모델명",
       "messages": [{"role": "user", "content": "비가 오면 땅이 젖는다. 지금 땅이 젖어있지 않다면 비가 온 것일까, 안 온 것일까? 짧게 이유를 말해줘."}],
       "stream": true
     }' | jq -j '.message.content'

```

### 6.2 결과 분석표

| 평가 영역 | qwen2:1.5b | llama3.2:3b | deepseek_r1:1.5b |
| --- | --- | --- | --- |
| **기초 상식** | **서울** (정답) | **제네바** (환각) | 해석 오류/영문 출력 |
| **산수/논리** | 전제 부정/횡설수설 | **3개** (산수 성공) | 한국어 오독/대참사 |
| **문장 창작** | 기계적 나열 | **매우 자연스럽고 감성적** | 한국어 대응 불가 |

---

## 7. 트러블슈팅 및 종합 결론

### 7.1 주요 이슈 대응 이력

* **Connection Reset 에러**: 고부하 추론 시 네트워크 타임아웃 발생. `dmesg` 상의 OOM 로그가 없음을 확인하여 전력/메모리 문제가 아닌 세션 유지 문제로 판명함.
* **해결**: `ssh -o ServerAliveInterval=15` 옵션 적용 및 `tmux`를 통한 백그라운드 운용 권장.

### 7.2 결론

1. **하드웨어 가용성**: Hailo-10H NPU는 라즈베리파이 5 환경에서 SLM을 실시간으로 구동하기 위한 최적의 안정성과 속도를 제공한다.
2. **모델 활용 전략**: 한국어 대화 및 감성적 문장 생성에는 **Llama 3.2 3B**가 우수하며, 단순 단답형 상식은 **Qwen2 1.5B**가 유리하다. **DeepSeek R1 Distill**은 한국어 질문 이해도가 낮아 사용에 부적합하다. 
3. **향후 발전 방향**: 소형 모델의 근본적 한계인 환각을 제어하기 위해 **Open WebUI를 활용한 RAG(검색 증강 생성)** 시스템 도입이 필수적이다. 