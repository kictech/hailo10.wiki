라즈베리파이 5는 기본 디스플레이 서버로 **Wayland**를 사용하는데, 기존의 RealVNC Server(X11 기반)는 이를 직접적으로 지원하지 않아 설정에 주의가 필요하다. 라즈베리파이 커넥트(`connect.raspberrypi.com`) 대신 RealVNC를 사용하려면 다음 두 가지 방법 중 하나를 선택해야 한다.

---

### 방법 1: 디스플레이 서버를 X11로 전환 (가장 간단한 방법)

기존에 사용하던 RealVNC Viewer를 그대로 사용하고 싶다면, 최신 Wayland 방식을 포기하고 전통적인 X11 방식으로 되돌려야 한다.

1. **터미널 접속** 후 설정 도구 실행:
```bash
sudo raspi-config

```


2. **6 Advanced Options** 선택
3. **A6 Wayland** 선택
4. **W1 X11**을 선택하여 Wayland를 비활성화하고 X11을 사용하도록 설정
5. **재부팅** (`sudo reboot`)
6. 재부팅 후 다시 `raspi-config`에 접속하여 **3 Interfacing Options** -> **I3 VNC**를 **Yes**로 변경하여 활성화한다.

---

### 방법 2: Wayland 환경에서 RealVNC Connect 사용 (권장)

최근 RealVNC는 라즈베리파이 5의 Wayland 환경을 지원하는 새로운 버전의 **RealVNC Connect**를 출시했다. 이를 설치하면 X11로 전환하지 않고도 최신 환경을 유지하며 접속할 수 있다.

1. **기존 VNC 서버 제거**:
```bash
sudo apt purge realvnc-vnc-server

```


2. **새 버전 설치**:
라즈베리파이 공식 레포지토리에서 최신 패키지를 가져온다.
```bash
sudo apt update
sudo apt install realvnc-vnc-server

```


3. **서비스 활성화**:
```bash
sudo systemctl enable vncserver-x11-serviced.service
sudo systemctl start vncserver-x11-serviced.service

```


4. **주의사항**: 이 방식은 클라이언트(PC) 측에서도 최신 버전의 **RealVNC Viewer**를 사용해야 접속이 원활하다.

---

### 방법 3: 기본 WayVNC 사용 (RealVNC Viewer와 호환)

라즈베리파이 OS(Bookworm/Trixie)에는 Wayland용 VNC 서버인 `wayvnc`가 기본 내장되어 있다.

1. `raspi-config` -> **Interfacing Options** -> **VNC**를 활성화하면 자동으로 `wayvnc`가 작동한다.
2. **RealVNC Viewer** 설정:
* 접속 주소 입력 시 라즈베리파이의 IP 주소를 입력한다.
* 설정에서 **Encryption**을 **Prefer On** 또는 **Let Server Choose**로 변경해야 할 수 있다.



---

### ⚠️ 보안 및 암호 설정 관련 팁

X11 방식(방법 1)을 선택했을 때 접속이 안 된다면 다음 설정을 확인해라.

* **VNC 암호 설정**: `sudo vncpasswd -service` 명령어로 접속 암호를 별도로 설정해야 할 수 있다.
* **인증 방식 변경**: RealVNC 옵션에서 `Authentication`을 `VNC Password`로 변경하면 호환성이 높아진다.

교수님, 현재 사용 중인 **라즈베리파이 5의 디스플레이 서버 환경(Wayland 여부)**에 따라 적절한 방법을 선택하시면 됩니다. 어떤 방식을 선호하십니까? 원하신다면 **Wayland 환경에서 암호 인증을 강제하는 세부 설정 코드**를 작성해 드릴 수 있습니다.