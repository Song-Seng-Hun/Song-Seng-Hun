<p align="center"><b>한국어</b> · <a href="docs/README.en.md">English</a> · <a href="docs/README.ja.md">日本語</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/worldmap-dark.svg">
  <img src="assets/worldmap-light.svg" width="100%" alt="픽셀아트 월드맵. 여행자가 물리 연구소에서 출발해 로봇 공방과 비전 데이터 공장을 지나고, 감각 연구소에서 Claude가, AI 팀 본부에서 Codex와 Gemini가 합류해 넷이 함께 안개 낀 게임 마을로 향합니다.">
</picture>

<h3 align="center">물리학과 로봇·비전 실무를 바탕으로, 멀티모달 AI 모델과 개발 도구를 설계하고 만듭니다</h3>
<p align="center"><sub>From physics, robotics, and vision AI — now building a hierarchical multimodal model (H-nets), a game agent pipeline (leGamer), and AI analysis tools on a 6GB GPU.</sub></p>

<p align="center">
  <a href="https://hilarious-muscari-8df.notion.site/Seunghun-Song-Portfolio-408f183740be81629c70e01092be4962">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/button-portfolio-dark.svg">
      <img src="assets/button-portfolio-light.svg" alt="Portfolio (Notion)">
    </picture>
  </a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-current-quest-dark.svg">
  <img src="assets/header-current-quest-light.svg" alt="Current quest">
</picture>

- **[H-nets](https://github.com/Song-Seng-Hun/H-nets)** · 토크나이저 없이 UTF-8 바이트를 계층으로 묶어 읽는 3단(150M) 언어 모델을 6GB GPU에서 학습 완료했고, 화면·텍스트·행동을 공통 잠재 공간에서 통합 처리하는 중앙 뇌로 확장하고 있습니다.
- **[leGamer](https://github.com/Song-Seng-Hun/leGamer)** · PC·게임 화면과 키·마우스·음성을 녹화해 자체 HiT 비전, 모방/강화학습, 행동·대화 동시 학습, 5Hz/20Hz 청크 실행까지 잇는 게임 에이전트 파이프라인(CPU 338 테스트 통과 · 실게임/6GB GPU 실학습 검증 예정).
- **[MuJoCo Puzzle Gym](https://github.com/Song-Seng-Hun/mujoco-puzzle-gym)** · AI 에이전트가 MuJoCo 퍼즐 환경을 생성하고 로봇 정책을 학습·진단하는 실험장 (마일스톤 7단계 공개).
- **AI 협업 워크플로 운영** · Claude, Codex, Gemini가 역할과 메모리를 공유하며 개발·검증하는 멀티 에이전트 작업 환경을 설계하고 운영합니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-quest-log-dark.svg">
  <img src="assets/header-quest-log-light.svg" alt="Quest log">
</picture>

<details>
<summary><b>01 물리 연구소</b> · 물리학 학사, 양자광학 석사 과정 중단</summary>

대학원에서 NV센터 다이아몬드를 이용한 온도 센싱을 시뮬레이션으로 연구했습니다.

</details>

<details>
<summary><b>02 로봇 공방</b> · 로봇 연동과 초기 구동, 1년 미만</summary>

- ROS 기반 AMR에 외부 시스템의 이동 명령을 소켓으로 전달
- 로봇팔 제어용 gRPC 통신 시험, 로봇팔 카메라 영상 연결
- 장비가 오기 전 Qt로 FK/IK 시뮬레이션, Pico에서 PID 구동 시험
- 음성 명령을 STT → LLM → ROS로 이어 로봇을 움직이는 연동
- [dobot](https://github.com/Song-Seng-Hun/dobot) · YOLO로 블록의 색과 모양을 인식하는 로봇팔 프로젝트
- [my_custom_stt_train](https://github.com/Song-Seng-Hun/my_custom_stt_train) · 한국어 음성인식(KoSpeech) 학습 환경

</details>

<details>
<summary><b>03 비전 데이터 공장</b> · 이미지 분류 모델 학습과 운영, 약 2년</summary>

- EfficientNet 기반 분류 모델을 고객 데이터에 맞춰 학습하고 오분류 샘플 분석
- 데이터 검수와 정제를 반복 진행하고, 검수 인력에게 작업을 나눠 전달
- Streamlit 검수 도구, Label Studio 모델 보조 라벨링 프로토타입(Jetson 추론 서버 + FastAPI)
- YOLO 예측을 초벌 라벨로 쓰는 라벨링 파이프라인
- 배운 점: 제가 다룬 데이터에서는 모델 구조만큼 샘플 상태와 촬영 조건을 살피는 일이 중요했습니다.

</details>

<details>
<summary><b>04 감각 연구소</b> · AI의 눈과 귀</summary>

**[LLM Video Lens](https://github.com/Song-Seng-Hun/llm_video_lens)** · AI가 영상 속 움직임을 읽게 해 주는 CLI 도구 (공개)

- 샷마다 몸·팔다리·카메라가 어느 방향으로 얼마나, 어떤 완급으로 움직였는지 글로 적고, 궤적을 겹쳐 그린 어니언 그림을 함께 만듭니다.
- 확실하지 않은 곳은 지어내지 않고 "모름"으로 남기며, 모든 내용을 원본 프레임 번호로 되짚을 수 있습니다.
- 먼저 화면 내 인원수를 파악해 여러 명을 개별 추적하며, 추적 점 위치를 시각화 이미지로 먼저 확인한 뒤 수치를 해석하도록 구성했습니다.

**[LLM Music Lens](https://github.com/Song-Seng-Hun/llm_music_lens)** · AI가 근거를 들어 음악을 읽게 해 주는 분석 도구 (공개)

- AI 에이전트는 대부분 소리를 듣지 못해서, "이 곡 느낌으로 작곡해 줘" 같은 부탁을 받으면 제목이나 장르로 짐작합니다. 그 빈칸을 채우려고 만들었습니다.
- 곡을 넣으면 BPM과 박, 코드와 조성, 섹션, 멜로디·베이스·드럼 음표, 가사 단어의 타이밍을 시간과 함께 텍스트 악보로 정리합니다.
- 결과는 피아노 롤 시각화와 좌우 채널 비교 오디오(좌: 원음 / 우: 분석 결과)로 원음과 직접 대조할 수 있습니다.

</details>

<details>
<summary><b>05 AI 팀 본부</b> · 멀티 에이전트 협업 환경 & 멀티모달 모델</summary>

- **[H-nets](https://github.com/Song-Seng-Hun/H-nets)** · 토크나이저 없는 3단(150M) UTF-8 바이트 계층 언어 모델 및 공통 잠재 공간 멀티모달 중앙 뇌
- **[leGamer](https://github.com/Song-Seng-Hun/leGamer)** · PC·게임 녹화, 자체 HiT 비전, BC·RL·대화 동시 학습, 5Hz/20Hz 청크 실행, Lumine 2 변환·증류, NAS 스테이징 파이프라인
- **[MuJoCo Puzzle Gym](https://github.com/Song-Seng-Hun/mujoco-puzzle-gym)** · AI가 퍼즐 환경을 생성하고 4종 로봇 정책을 학습·진단하는 시뮬레이션 프레임워크
- 공유 기억 문서와 작업 일지를 두고 Claude, Codex, Gemini가 역할을 나눠 협업하는 개발 워크플로를 설계·운영합니다.

</details>

<details>
<summary><b>06 게임 마을</b> · 제작 중</summary>

AI 협업 워크플로로 함께 만드는 첫 게임입니다. *To be continued.*

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-inventory-dark.svg">
  <img src="assets/header-inventory-light.svg" alt="Inventory">
</picture>

| 분야 | 써 본 것 |
|---|---|
| 비전과 데이터 | PyTorch · EfficientNet · YOLO · OpenCV · Streamlit · Label Studio · FastAPI |
| LLM · 멀티모달 | H-Net / GDN-2 (PyTorch) · LoRA(PEFT) · OpenAI API · LangChain |
| 로봇 · 시뮬레이션 | ROS · ROS2 · MuJoCo · gRPC · Qt · Raspberry Pi Pico |
| 언어 | Python · C++ · C |
| AI 협업 | Claude Code · Codex · Gemini |

그림·모션·음악을 직접 만들어, AI가 만든 애셋을 판단하고 고칩니다.
<!-- creative GIF: add when the user picks one of their own animated illustrations -->

<sub>지도와 픽셀 제목은 Claude가 그렸습니다 ([tools/build_worldmap.py](tools/build_worldmap.py)).</sub>
