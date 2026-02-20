

가장 직관적인 방법으로, 라즈베리 파이의 데스크톱 화면 전체를 내 PC로 가져오는 방식이다.

VNC 서버 활성화: SSH에서 명령어를 입력해 설정 창을 연다.

Bash
sudo raspi-config

3 Interface Options -> I3 VNC -> Yes 선택.

VNC 뷰어 설치: 내 PC(Windows/Mac)에 RealVNC Viewer 등을 설치한다.

접속: 라즈베리 파이의 IP 주소로 접속하면 GUI 화면이 뜨고, 거기서 터미널을 열어 명령어를 입력하면 카메라 창이 뜬다.

rpicam-hello -t 0 --post-process-file "/usr/share/rpi-camera-assets/hailo_yolov8_inference.json"

<img width="1134" height="783" alt="image" src="https://github.com/user-attachments/assets/230072dc-54ff-4e59-b6c9-ab342ba484fc" />
