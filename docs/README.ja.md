<p align="center"><a href="../README.md">한국어</a> · <a href="README.en.md">English</a> · <b>日本語</b></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/worldmap-dark.svg">
  <img src="../assets/worldmap-light.svg" width="100%" alt="ピクセルアートの世界地図。旅人が物理研究所を出発し、ロボット工房とビジョンデータ工場を通り過ぎ、感覚研究所で Claude が、AI チーム本部で Codex と Gemini が仲間に加わって、4 人で霧に包まれたゲームの村へ向かいます。">
</picture>

<h3 align="center">物理学とロボット・ビジョン実務を土台に、マルチモーダル AI モデルと開発ツールを設計・実装しています</h3>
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

- **[H-nets](https://github.com/Song-Seng-Hun/H-nets)** · トークナイザなしで UTF-8 バイトを階層的にまとめる 3 段（150M）言語モデルを 6GB GPU で学習完了。現在は視覚・テキスト・行動を共通潜在空間で統合する中枢モデルへ拡張中です。
- **[leGamer](https://github.com/Song-Seng-Hun/leGamer)** · PC・ゲーム画面と入力・音声を録画し、独自 HiT ビジョン・模倣/強化学習・行動/対話同時学習・5Hz/20Hz チャンク実行までをつなぐパイプライン（CPU テスト 338 件通過・実ゲーム/6GB GPU 実測予定）。
- **[MuJoCo Puzzle Gym](https://github.com/Song-Seng-Hun/mujoco-puzzle-gym)** · AI エージェントが MuJoCo のパズル空間を生成し、ロボット方策の学習と診断を回す実験フレームワーク（マイルストーン 7 段階公開）。
- **マルチエージェント協業ワークフロー** · Claude・Codex・Gemini が記憶と役割を共有して開発・検証する環境を設計・運用しています。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/header-quest-log-dark.svg">
  <img src="../assets/header-quest-log-light.svg" alt="Quest log">
</picture>

<details>
<summary><b>01 物理研究所</b> · 物理学の学士、量子光学の修士課程を中退</summary>

大学院で、NV センター・ダイヤモンドを使った温度センシングをシミュレーションで研究しました。

</details>

<details>
<summary><b>02 ロボット工房</b> · ロボットの連携と初期立ち上げ、1 年未満</summary>

- ROS ベースの AMR に、外部システムからの移動命令をソケットで伝達
- ロボットアーム制御用の gRPC 通信を試験し、ロボットアームのカメラ映像を接続
- 機材が届く前に Qt で FK/IK をシミュレーションし、Pico で PID 駆動を試験
- 音声命令を STT → LLM → ROS とつないでロボットを動かす連携
- [dobot](https://github.com/Song-Seng-Hun/dobot) · YOLO でブロックの色と形を認識するロボットアームのプロジェクト
- [my_custom_stt_train](https://github.com/Song-Seng-Hun/my_custom_stt_train) · 韓国語音声認識（KoSpeech）の学習環境

</details>

<details>
<summary><b>03 ビジョンデータ工場</b> · 画像分類モデルの学習と運用、約 2 年</summary>

- EfficientNet ベースの分類モデルを顧客データに合わせて学習し、誤分類サンプルを分析
- データの検品と整理を繰り返し、検品スタッフに作業を分けて依頼
- Streamlit の検品ツール、Label Studio のモデル補助ラベリングのプロトタイプ（Jetson 推論サーバー + FastAPI）
- YOLO の予測を下書きラベルとして使うラベリング・パイプライン
- 学んだこと：私が扱ったデータでは、モデルの構造と同じくらい、サンプルの状態と撮影条件を確認することが大切でした。

</details>

<details>
<summary><b>04 感覚研究所</b> · AI の目と耳</summary>

**[LLM Video Lens](https://github.com/Song-Seng-Hun/llm_video_lens)** · AI が映像の動きを読めるようにする CLI ツール（公開）

- ショットごとに体・手足・カメラがどの方向へどれだけ、どんな緩急で動いたかを文章にし、軌跡を重ねたオニオンスキン画像も作ります。
- 確かでないところは推測で埋めず「不明」と残し、すべての記述を元動画のフレーム番号でたどれます。
- まず画面内の人数を把握して複数人を個別に追跡し、可視化画像で点の位置を確認してから数値を読み取る構成にしています。

**[LLM Music Lens](https://github.com/Song-Seng-Hun/llm_music_lens)** · AI が根拠を挙げて音楽を読めるようにする分析ツール（公開）

- AI エージェントの多くは音を聴けないため、「この曲の雰囲気で作曲して」と頼まれると曲名やジャンルから推測します。その空白を埋めるために作りました。
- 曲を入れると、BPM と拍、コードと調、セクション、メロディ・ベース・ドラムの音符、歌詞の単語タイミングを、時刻付きのテキスト譜にまとめます。
- 結果はピアノロール画像と左右チャンネル比較音声（左：原音／右：分析結果）で原音と直接照合できます。

</details>

<details>
<summary><b>05 AI チーム本部</b> · マルチエージェント協業環境 & マルチモーダルモデル</summary>

- **[H-nets](https://github.com/Song-Seng-Hun/H-nets)** · トークナイザなしの 3 段（150M）UTF-8 バイト階層言語モデルおよび共通潜在空間マルチモーダル中枢
- **[leGamer](https://github.com/Song-Seng-Hun/leGamer)** · PC・ゲーム録画、独自 HiT ビジョン、BC/RL/対話同時学習、5Hz/20Hz チャンク実行、Lumine 2 変換・蒸留、NAS ステージング
- **[MuJoCo Puzzle Gym](https://github.com/Song-Seng-Hun/mujoco-puzzle-gym)** · AI がパズル空間を生成し 4 種ロボットの方策を学習・診断するシミュレーション環境
- 共有記憶文書と作業日誌を使い、Claude・Codex・Gemini が設計・実装・検証を分担する開発ワークフローを運用しています。

</details>

<details>
<summary><b>06 ゲームの村</b> · 制作中</summary>

このマルチエージェント環境と一緒に作っている小さなゲームです。*To be continued.*

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/header-inventory-dark.svg">
  <img src="../assets/header-inventory-light.svg" alt="Inventory">
</picture>

| 分野 | 使ったもの |
|---|---|
| ビジョンとデータ | PyTorch · EfficientNet · YOLO · OpenCV · Streamlit · Label Studio · FastAPI |
| LLM・マルチモーダル | H-Net / GDN-2 (PyTorch) · LoRA(PEFT) · OpenAI API · LangChain |
| ロボット・物理演算 | ROS · ROS2 · MuJoCo · gRPC · Qt · Raspberry Pi Pico |
| 言語 | Python · C++ · C |
| AI との協業 | Claude Code · Codex · Gemini |

絵・モーション・音楽を自分で作っているので、AI が作ったアセットを判断して直せます。
<!-- creative GIF: add when the user picks one of their own animated illustrations -->

<sub>地図とピクセルのタイトルは Claude が描きました（[tools/build_worldmap.py](../tools/build_worldmap.py)）。</sub>
