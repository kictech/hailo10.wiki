라즈베리 파이 5와 **AI HAT+ 2(Hailo-10H)** 조합에서 겪을 수 있는 모든 시행착오를 정리했다. 이 가이드는 특히 **Debian 13(Trixie)** 환경에서 패키지 스크립트 오류를 뚫고 드라이버를 수동으로 잡아내는 핵심 과정을 담고 있다.

---

## 1. 운영체제 확인: "ID=debian"이라고 뜨는 이유

라즈베리 파이 이미저에서 공식 OS(Trixie)를 설치해도 `cat /etc/os-release`에서 `ID=debian`으로 표시되는 경우가 있다. 이는 Trixie가 아직 개발 단계(Testing)라 상위 배포판인 데비안의 식별자를 그대로 갖고 있기 때문이다.

* **진짜 확인법**: `/etc/apt/sources.list.d/raspi.sources` 파일이 존재한다면 라즈베리 파이 전용 저장소를 사용하는 공식 OS가 맞다.
* **주의**: 순수 데비안이라면 이 파일이 없으며, 이 경우 하일로 전용 패키지를 찾을 수 없다.

---

## 2. 필수 빌드 환경 준비

드라이버를 컴파일하려면 현재 실행 중인 커널 버전에 딱 맞는 헤더 파일이 필요하다.

```bash
sudo apt update
sudo apt install dkms build-essential linux-headers-$(uname -r) -y

```

---

## 3. 하일로 드라이버 설치 및 스크립트 오류 대처

가장 많이 발생하는 에러는 `h10-hailort-pcie-driver` 설치 중 발생하는 **"Failed at 31"** 혹은 **"pushd: No such file"**이다. 이는 패키지 내부 스크립트가 경로를 제대로 찾지 못해서 발생한다.

### ① 패키지 강제 설치

```bash
sudo apt install hailo-h10-all -y

```

* 설치 중 에러가 나도 무시해라. `dpkg` 데이터베이스에 소스 경로를 등록하는 것이 목적이다.

### ② 수동 컴파일 (핵심 단계)

자동 설치 스크립트가 실패한 지점을 우리가 직접 명령어로 해결해야 한다.

```bash
# 소스 디렉토리로 이동 (패키지가 파일을 풀어놓은 진짜 장소)
cd /usr/src/hailort-pcie-driver/linux/pcie/

# 현재 커널에 맞춰 수동 빌드
sudo make all

# 빌드된 드라이버를 시스템 경로에 설치
sudo make install

```

---

## 4. 드라이버 충돌 해결 (가장 빈번한 실수)

Hailo-10H는 **v5.x 버전의 `hailo1x_pci**` 드라이버를 사용한다. 하지만 시스템에 구형 드라이버(`hailo_pci`)가 함께 로드되어 있으면 장치 이름 중복 에러(`-EEXIST`)가 발생하며 `/dev/hailo0`이 생기지 않는다.

### 충돌 제거 및 최신 드라이버 로드

```bash
# 1. 로드된 모든 하일로 모듈 제거
sudo modprobe -r hailo1x_pci
sudo modprobe -r hailo_pci

# 2. 최신 드라이버(hailo1x)만 강제 삽입
cd /usr/src/hailort-pcie-driver/linux/pcie/
sudo insmod hailo1x_pci.ko

# 3. 영구 적용을 위해 모듈 갱신
sudo depmod -a

```

---

## 5. 하드웨어 인식 확인

모든 과정이 정상이라면 아래 명령어로 하드웨어를 완벽히 인식해야 한다.

| 확인 명령어 | 기대 결과 | 의미 |
| --- | --- | --- |
| `lsmod | grep hailo` | `hailo1x_pci` 로드됨 | 드라이버 소프트웨어 작동 중 |
| **`ls -l /dev/hailo0`** | **파일이 존재함** | **하드웨어-소프트웨어 연결 성공** |
| `hailortcli fw-control identify` | `Device Architecture: HAILO10H` | NPU 내부 통신 및 펌웨어 정상 |

---

## 6. 마지막 팁: PCIe Gen 3 강제 활성화

만약 드라이버는 잡혔는데 성능이 안 나오거나 불안정하다면 `/boot/firmware/config.txt` 맨 아래에 다음 설정을 넣고 재부팅해라.

```text
dtparam=pciex1
dtparam=pciex1_gen=3

```

<img width="475" height="171" alt="image" src="https://github.com/user-attachments/assets/906e5af2-831c-4c69-98a2-57db7b6ea15f" />
