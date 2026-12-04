<p align="center"><a href="../README.md">한국어</a> · <b>English</b> · <a href="README.ja.md">日本語</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/worldmap-dark.svg">
  <img src="../assets/worldmap-light.svg" width="100%" alt="Pixel-art world map: a traveler sets out from the physics lab, passes the robot workshop and the vision data factory; Claude joins at the sense lab, and Codex and Gemini at the AI team HQ; then the four head together towards a fog-covered game village.">
</picture>

<h3 align="center">Building multimodal AI models, game agent pipelines, and practical developer tools</h3>
<p align="center"><sub>From physics, robotics, and vision AI — now building a hierarchical multimodal model (H-nets), a game agent pipeline (leGamer), and AI analysis tools on a 6GB GPU.</sub></p>

<p align="center">
  <a href="https://hilarious-muscari-8df.notion.site/Seunghun-Song-Portfolio-408f183740be81629c70e01092be4962">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="../assets/button-portfolio-dark.svg">
      <img src="../assets/button-portfolio-light.svg" alt="Portfolio (Notion)">
    </picture>
  </a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/header-current-quest-dark.svg">
  <img src="../assets/header-current-quest-light.svg" alt="Current quest">
</picture>

- **[H-nets](https://github.com/Song-Seng-Hun/H-nets)** · A tokenizer-free 3-level (150M) hierarchical UTF-8 byte language model trained on a 6GB GPU, now extending into a shared-latent multimodal core uniting vision, text, and action.
- **[leGamer](https://github.com/Song-Seng-Hun/leGamer)** · A LeRobot-inspired PC & game agent pipeline covering recording, custom HiT vision, imitation/RL, joint action-dialogue training, and 5Hz/20Hz chunk execution (338 CPU tests passing; live-game & 6GB GPU benchmarks next).
- **[MuJoCo Puzzle Gym](https://github.com/Song-Seng-Hun/mujoco-puzzle-gym)** · An autonomous puzzle-room generation, verification, and robot RL diagnosis framework in MuJoCo (7 milestones released).
- **Multi-Agent Workflow** · Designing and operating a shared-memory development and verification workflow across Claude, Codex, and Gemini.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/header-quest-log-dark.svg">
  <img src="../assets/header-quest-log-light.svg" alt="Quest log">
</picture>

<details>
<summary><b>01 Physics Lab</b> · BSc in physics, left a master's program in quantum optics</summary>

In graduate school I studied temperature sensing with NV-center diamond through simulation.

</details>

<details>
<summary><b>02 Robot Workshop</b> · Robot integration and bring-up, under a year</summary>

- Sent movement commands from an external system to a ROS-based AMR over sockets
- Tested gRPC communication for robot-arm control and connected the robot arm's camera feed
- Before the hardware arrived, simulated FK/IK in Qt and tested PID drive on a Pico
- Chained voice commands through STT → LLM → ROS to move the robot
- [dobot](https://github.com/Song-Seng-Hun/dobot) · A robot-arm project that recognizes block colors and shapes with YOLO
- [my_custom_stt_train](https://github.com/Song-Seng-Hun/my_custom_stt_train) · A training setup for Korean speech recognition (KoSpeech)

</details>

<details>
<summary><b>03 Vision Data Factory</b> · Training and running image classification models, about 2 years</summary>

- Trained EfficientNet-based classifiers on customer data and analyzed misclassified samples
- Ran repeated rounds of data review and cleaning, and split the work among the reviewers
- A Streamlit review tool, and a Label Studio prototype for model-assisted labeling (Jetson inference server + FastAPI)
- A labeling pipeline that uses YOLO predictions as first-pass labels
- What I learned: in the data I worked with, checking the samples and the shooting conditions mattered as much as the model architecture.

</details>

<details>
<summary><b>04 Sense Lab</b> · Eyes and ears for AI</summary>

**[LLM Video Lens](https://github.com/Song-Seng-Hun/llm_video_lens)** · a CLI tool that lets AI read the motion in a video (public)

- For each shot it writes how the body, limbs and camera moved: direction, distance and ease. It also draws onion-skin pictures with the tracked trails.
- Anything uncertain is left as "unknown" rather than guessed, and every line points back to source frame numbers.
- It counts people first and tracks each person separately, guiding readers to inspect visual point placements before interpreting numbers.

**[LLM Music Lens](https://github.com/Song-Seng-Hun/llm_music_lens)** · an analysis tool that lets AI read music with evidence (public)

- Most AI agents can't hear, so when asked to "compose something that feels like this song" they guess from the title or genre. I built this to fill that gap.
- Give it a song and it writes a text score with times: BPM and beats, chords and key, sections, melody, bass and drum notes, and word-level lyric timing.
- You can verify results against the original using piano-roll visualizations and stereo split-channel audio (left: original, right: reconstructed).

</details>

<details>
<summary><b>05 AI Team HQ</b> · Multi-Agent Workflow & Multimodal Models</summary>

- **[H-nets](https://github.com/Song-Seng-Hun/H-nets)** · Tokenizer-free 3-level (150M) UTF-8 byte-level LM expanding into a shared-latent multimodal core
- **[leGamer](https://github.com/Song-Seng-Hun/leGamer)** · PC & game agent pipeline with tray capture, custom HiT vision, BC/RL/dialogue training, 5Hz/20Hz chunk execution, Lumine 2 import/distillation, and NAS staging
- **[MuJoCo Puzzle Gym](https://github.com/Song-Seng-Hun/mujoco-puzzle-gym)** · Autonomous MuJoCo puzzle-room generation, verification, and 4-robot RL diagnosis framework
- Shared-memory workflow coordinating Claude, Codex, and Gemini across design, implementation, and verification.

</details>

<details>
<summary><b>06 Game Village</b> · In progress</summary>

A small game being built with this multi-agent workflow. *To be continued.*

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/header-inventory-dark.svg">
  <img src="../assets/header-inventory-light.svg" alt="Inventory">
</picture>

| Area | Used |
|---|---|
| Vision and data | PyTorch · EfficientNet · YOLO · OpenCV · Streamlit · Label Studio · FastAPI |
| LLM & Multimodal | H-Net / GDN-2 (PyTorch) · LoRA(PEFT) · OpenAI API · LangChain |
| Robotics & Sim | ROS · ROS2 · MuJoCo · gRPC · Qt · Raspberry Pi Pico |
| Languages | Python · C++ · C |
| AI collaboration | Claude Code · Codex · Gemini |

I make drawings, motion and music myself, so I can judge and fix the assets AI makes.
<!-- creative GIF: add when the user picks one of their own animated illustrations -->

<sub>The map and the pixel titles were drawn by Claude ([tools/build_worldmap.py](../tools/build_worldmap.py)).</sub>
