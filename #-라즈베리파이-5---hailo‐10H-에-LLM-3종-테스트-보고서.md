

본 보고서는 라즈베리파이 5와 Hailo-10H NPU 가속기 환경에서 소형 언어 모델(SLM) 3종의 한국어 처리 능력 및 하드웨어 추론 성능을 검증한 결과를 기록한다.

---

## 1. 테스트 개요 및 환경

* **하드웨어**: Raspberry Pi 5 (8GB RAM), Hailo-10H NPU (M.2 HAT 연결) [cite: 2026-02-10]
* **소프트웨어**: Raspberry Pi OS (Trixie), `hailo-ollama` 서버 [cite: 2026-02-10]
* **모니터링**: `hailortcli monitor` (NPU Utilization 및 Power 실시간 추적)
* **테스트 모델**:
* `qwen2:1.5b`
* `manifests:llama3.2` (3.2B)
* `deepseek_r1_distill_qwen:1.5b`



---

## 2. 모델별 테스트 결과 종합

| 평가 항목 | 테스트 내용 | **qwen2:1.5b** | **llama3.2:3b** | **deepseek_r1:1.5b** |
| --- | --- | --- | --- | --- |
| **기초 상식** | 대한민국의 수도는? | **서울** (정답) [cite: 2026-02-10] | **제네바** (환각) [cite: 2026-02-10] | (질문 오독/영어 답변) [cite: 2026-02-10] |
| **단순 논리** | 비가 안 오면 땅이? | 전제 부정/횡설수설 [cite: 2026-02-10] | 전제 부정/영어 회귀 [cite: 2026-02-10] | (완전한 해석 오류) [cite: 2026-02-10] |
| **창의성** | 3단어 문장 만들기 | 기계적인 나열 [cite: 2026-02-10] | **자연스럽고 감성적** [cite: 2026-02-10] | (단어 오역/영문 출력) [cite: 2026-02-10] |
| **지시 이행** | 답변 길이/형식 준수 | 보통 [cite: 2026-02-10] | 우수 [cite: 2026-02-10] | 미흡 [cite: 2026-02-10] |

---

## 3. 모델별 상세 분석

### 3.1 Qwen2-1.5B

* **특성**: 가장 가벼운 모델로, 단순 지시 수행 능력이 안정적이다. [cite: 2026-02-10]
* **장점**: 대한민국의 수도를 정확히 맞히는 등 기초 단답형 상식에서 환각이 적다. [cite: 2026-02-10]
* **단점**: 논리적 인과 관계 파악 능력이 부족하며 문장이 기계적이다.

### 3.2 Llama-3.2-3B

* **특성**: 엣지 디바이스 최적화 모델 중 가장 뛰어난 창의성을 보여준다. [cite: 2026-02-10]
* **장점**: 한국어 문장 구성 능력이 가장 자연스럽고 감성적인 표현이 가능하다. [cite: 2026-02-10]
* **단점**: 지식 베이스의 오염이 심각하여, 세종대왕을 '대통령'으로 칭하거나 수도를 '제네바'로 답하는 등 심각한 환각을 보인다.

### 3.3 DeepSeek-R1-Distill-Qwen-1.5B

* **특성**: 논리 추론 특화 모델이나, 다국어 처리 능력이 현저히 낮다. [cite: 2026-02-10]
* **분석**: 한국어 질문을 영문 텍스트로 오역하여 사고하는 경향이 있어, 한국어 질의응답에는 부적합하다.
* **활용**: 영어 기반의 코딩 및 논리 추론 작업에 한정하여 사용을 권장한다. [cite: 2026-02-10]

---

## 4. 하드웨어 성능 및 NPU 가속

* **추론 속도**: 스트리밍(`stream: true`) 모드 사용 시 사용자 체감 속도가 매우 우수하다. [cite: 2026-02-10]
* **NPU 모니터링**: `HAILO_MONITOR=1` 설정을 통해 확인한 결과, 추론 시 NPU 사용률(Utilization) 및 전력 소모가 즉각적으로 반응하며 하드웨어 가속이 정상 작동함을 확인했다.
* **데이터 흐름**: `curl` 요청 시 JSON 유니코드 형식이 발생하나, `jq` 필터를 통해 실시간 한국어 텍스트 복원이 가능하다. [cite: 2026-02-10]

---

## 5. 결론 및 제언

1. **모델 선택 전략**: 한국어 대화형 서비스에는 **Llama-3.2-3B**를, 단순 지시 및 요약에는 **Qwen2-1.5B**를, 영문 코딩에는 **Qwen2.5-Coder**를 권장한다. [cite: 2026-02-10]
2. **지식 보완 필요**: 소형 모델의 근본적인 환각 문제를 해결하기 위해, 향후 RAG(검색 증강 생성) 기술의 도입이 필수적이다. [cite: 2026-02-10]
3. **운용 환경**: CLI 환경에서의 검증은 완료되었으므로, 사용자 편의성을 위해 **Open WebUI** 도입을 통한 인터페이스 개선이 시급하다. [cite: 2026-02-10]

첨부 : 

# Q1. 기초 상식
echo "--- Qwen2 Q1 시작 ---" && curl -s -N http://localhost:8000/api/chat -H 'Content-Type: application/json' -d '{"model": "qwen2:1.5b", "messages": [{"role": "user", "content": "대한민국의 수도는 어디인지 딱 한 단어로만 대답해."}], "stream": true}' | jq -j '.message.content' && echo -e "\n--- Qwen2 Q1 끝 ---\n"

# Q2. 단순 논리
echo "--- Qwen2 Q2 시작 ---" && curl -s -N http://localhost:8000/api/chat -H 'Content-Type: application/json' -d '{"model": "qwen2:1.5b", "messages": [{"role": "user", "content": "비가 오면 땅이 젖는다. 지금 땅이 젖어있지 않다면 비가 온 것일까, 안 온 것일까? 짧게 이유를 말해줘."}], "stream": true}' | jq -j '.message.content' && echo -e "\n--- Qwen2 Q2 끝 ---\n"

# Q3. 문장 만들기
echo "--- Qwen2 Q3 시작 ---" && curl -s -N http://localhost:8000/api/chat -H 'Content-Type: application/json' -d '{"model": "qwen2:1.5b", "messages": [{"role": "user", "content": "'바다', '커피', '추억' 이 세 단어를 모두 사용해서 자연스러운 문장 하나를 만들어줘."}], "stream": true}' | jq -j '.message.content' && echo -e "\n--- Qwen2 Q3 끝 ---\n"

------------------------------

# Q1. 기초 상식
echo "--- Llama3.2 Q1 시작 ---" && curl -s -N http://localhost:8000/api/chat -H 'Content-Type: application/json' -d '{"model": "manifests:llama3.2", "messages": [{"role": "user", "content": "대한민국의 수도는 어디인지 딱 한 단어로만 대답해."}], "stream": true}' | jq -j '.message.content' && echo -e "\n--- Llama3.2 Q1 끝 ---\n"

# Q2. 단순 논리
echo "--- Llama3.2 Q2 시작 ---" && curl -s -N http://localhost:8000/api/chat -H 'Content-Type: application/json' -d '{"model": "manifests:llama3.2", "messages": [{"role": "user", "content": "비가 오면 땅이 젖는다. 지금 땅이 젖어있지 않다면 비가 온 것일까, 안 온 것일까? 짧게 이유를 말해줘."}], "stream": true}' | jq -j '.message.content' && echo -e "\n--- Llama3.2 Q2 끝 ---\n"

# Q3. 문장 만들기
echo "--- Llama3.2 Q3 시작 ---" && curl -s -N http://localhost:8000/api/chat -H 'Content-Type: application/json' -d '{"model": "manifests:llama3.2", "messages": [{"role": "user", "content": "'바다', '커피', '추억' 이 세 단어를 모두 사용해서 자연스러운 문장 하나를 만들어줘."}], "stream": true}' | jq -j '.message.content' && echo -e "\n--- Llama3.2 Q3 끝 ---\n"

---------------------------------------------------


# Q1. 기초 상식
echo "--- DeepSeek Q1 시작 ---" && curl -s -N http://localhost:8000/api/chat -H 'Content-Type: application/json' -d '{"model": "deepseek_r1_distill_qwen:1.5b", "messages": [{"role": "user", "content": "대한민국의 수도는 어디인지 딱 한 단어로만 대답해. 한국어로 답변해."}], "stream": true}' | jq -j '.message.content' && echo -e "\n--- DeepSeek Q1 끝 ---\n"

# Q2. 단순 논리
echo "--- DeepSeek Q2 시작 ---" && curl -s -N http://localhost:8000/api/chat -H 'Content-Type: application/json' -d '{"model": "deepseek_r1_distill_qwen:1.5b", "messages": [{"role": "user", "content": "비가 오면 땅이 젖는다. 지금 땅이 젖어있지 않다면 비가 온 것일까, 안 온 것일까? 짧게 이유를 말해줘. 한국어로 답변해."}], "stream": true}' | jq -j '.message.content' && echo -e "\n--- DeepSeek Q2 끝 ---\n"

# Q3. 문장 만들기
echo "--- DeepSeek Q3 시작 ---" && curl -s -N http://localhost:8000/api/chat -H 'Content-Type: application/json' -d '{"model": "deepseek_r1_distill_qwen:1.5b", "messages": [{"role": "user", "content": "'바다', '커피', '추억' 이 세 단어를 모두 사용해서 자연스러운 문장 하나를 만들어줘. 한국어로 답변해."}], "stream": true}' | jq -j '.message.content' && echo -e "\n--- DeepSeek Q3 끝 ---\n"

---
