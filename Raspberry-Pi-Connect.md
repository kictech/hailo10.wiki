

`signin` 명령어를 올바르게 입력하면 터미널에 **인증용 URL**이 출력되며, 이를 통해 브라우저에서 장치를 등록할 수 있다.

## Raspberry Pi Connect 연결 단계

### 1. 서비스 활성화

먼저 서비스를 켜야 한다. 터미널에서 다음 명령어를 입력해라.

```bash
rpi-connect on

```

### 2. 장치 등록 및 로그인

서비스를 켠 후, 아래 명령어를 입력해라.

```bash
rpi-connect signin

```

* 명령어를 입력하면 `Complete sign in by visiting https://connect.raspberrypi.com/verify/XXXX-XXXX`와 같은 메시지가 출력된다.
* 이 URL을 PC 브라우저에서 열고 **Raspberry Pi ID**로 로그인해라 (계정이 없다면 [[여기서](https://id.raspberrypi.com/sign-up)](https://id.raspberrypi.com/sign-up) 생성 가능).
* 브라우저에서 장치 이름을 설정하고 **'Create device and sign in'**을 누르면 등록이 완료된다.

### 3. 원격 접속 테스트

등록이 완료되면 어디서든 브라우저를 통해 접속할 수 있다.

1. PC 브라우저에서 [[connect.raspberrypi.com](https://connect.raspberrypi.com/)](https://connect.raspberrypi.com)에 접속해라.
2. 로그인하면 등록된 장치(예: `hailo`)가 나타난다.
3. **'Connect via'**를 누르고 **'Screen sharing'** (GUI 환경) 또는 **'Remote shell'** (터미널 환경)을 선택해라.

---

## 팁: 부팅 시 자동 실행 설정

데스크탑 환경이 아닌 SSH(Headless) 환경에서 계속 사용하려면 아래 명령어를 입력해 시스템이 부팅될 때 사용자 서비스가 항상 유지되도록 해라.

```bash
loginctl enable-linger hailo

```

이제 뷰어(RealVNC) 없이도 웹 브라우저에서 라즈베리파이의 화면을 직접 제어할 수 있다. 등록이 완료되면, 다시 돌아가서 **Hailo-10H를 활용한 VLM 예제** 구동을 시작해 보겠는가?

[[Raspberry Pi Connect 설정 및 원격 제어 가이드](https://www.youtube.com/watch?v=wMBwXKYEDVE)](https://www.youtube.com/watch?v=wMBwXKYEDVE)
이 영상은 라즈베리파이 5에서 `rpi-connect`를 설치하고 명령어를 통해 웹 대시보드와 연결하여 원격 데스크탑을 실행하는 전체 과정을 보여준다.