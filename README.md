# 논문 보관함

나중에 제목이 기억나지 않아도 내용과 키워드로 다시 찾기 위한 개인 논문 목록입니다.

[웹 보관함 열기](https://sanghyeop-paper-archive.sanghyeopkim.chatgpt.site)

현재 28편, 미독 28편. 최근 수정일 2026-12-02.

논문 링크만 보내면 기본으로 미독 등록, 대략 분류, 짧은 요약과 검색 키워드 작성을 거쳐 이 공개 GitHub 보관함에 추가합니다. 이미 보관한 논문은 기존 읽기 상태와 메모를 유지합니다.

## 전체 목록

| 상태 | 논문 | 유형 | 주분류 | 기억할 단서 |
| --- | --- | --- | --- | --- |
| 미독 | [Reading, Writing, Sharing, and Interacting with the World through Video](papers/2610.31668.md) | 서베이 | 비디오 월드 모델 | 비디오 이해·생성·월드모델 전반을 네 축으로 정리한 서베이 |
| 미독 | [Self-Improving Video-to-Action Models (Mirror)](papers/2610.24177.md) | 방법론 | 행동 학습과 에이전트 | 영상 계획을 따라 직접 시행착오하며 행동 모델을 개선하는 Minecraft Mirror 논문 |
| 미독 | [Multiplayer Interactive World Models with Representation Autoencoders (MIRA)](papers/2607.05352.md) | 방법론 | 비디오 월드 모델 | Rocket League 네 플레이어의 영상·action을 함께 넣고 RAE latent의 diffusion forcing으로 장기 생성하는 MIRA 논문 |
| 미독 | [ProWorld: Multi-View World Model with Proprioceptive Feedback for Closed-Loop Policy Evaluation (ProWorld)](papers/2610.15294.md) | 방법론 | 위치·상태 전이 (pos transition) | pos transition 참고 — ProWorld의 영상·로봇 상태 공동 예측 |
| 미독 | [WorldCast: Distributed Multiplayer World Models (WorldCast)](papers/2610.12412.md) | 방법론 | 위치·상태 전이 (pos transition) | pos transition 참고 — WorldCast의 플레이어 위치 추정·상태 공유 |
| 미독 | [MultiGen: Level-Design for Editable Multiplayer Worlds in Diffusion Game Engines (MultiGen)](papers/2603.06679.md) | 방법론 | 위치·상태 전이 (pos transition) | pos transition 참고 — MultiGen의 Dynamics 모듈과 pose 갱신 |
| 미독 | [Training Diffusion Models with Reinforcement Learning (DDPO)](papers/2305.13301.md) | 방법론 | RL + Diffusion | RL + Diffusion 참고 — denoising을 정책으로 최적화하는 DDPO |
| 미독 | [Flow-GRPO: Training Flow Matching Models via Online RL (Flow-GRPO)](papers/2505.05470.md) | 방법론 | RL + Diffusion | RL + Diffusion 참고 — flow matching에 online RL을 적용하는 Flow-GRPO |
| 미독 | [Latent Temporal Discrepancy as Motion Prior: A Loss-Weighting Strategy for Dynamic Fidelity in T2V (LTD)](papers/2601.20504.md) | 방법론 | 비디오 생성 | latent 프레임 차이로 움직임이 큰 영역의 loss 가중치를 높이는 LTD 논문 |
| 미독 | [Reward Forcing: Efficient Streaming Video Generation with Rewarded Distribution Matching Distillation (Reward Forcing)](papers/2512.04678.md) | 방법론 | RL + Diffusion | TODO: RL + diffusion 활용 후보 — 모션 보상으로 DMD를 가중하는 Reward Forcing |
| 미독 | [DiffusionNFT: Online Diffusion Reinforcement with Forward Process (DiffusionNFT)](papers/2509.16117.md) | 방법론 | RL + Diffusion | RL + Diffusion 참고 — forward process에서 긍정·부정 샘플로 학습하는 DiffusionNFT |
| 미독 | [One-step Diffusion with Distribution Matching Distillation (DMD)](papers/2311.18828.md) | 방법론 | Diffusion 증류 | DMD 원 논문 — 분포 매칭으로 diffusion을 one-step 이미지 생성기로 증류 |
| 미독 | [Self Forcing: Bridging the Train-Test Gap in Autoregressive Video Diffusion (Self Forcing)](papers/2506.08009.md) | 방법론 | 비디오 생성 | 자기 생성 프레임으로 rollout하며 학습·추론 차이를 줄이는 Self Forcing |
| 미독 | [The Platonic Representation Hypothesis](papers/2405.07987.md) | 포지션 페이퍼 | 표현 학습 | TODO (아예 안 읽음) — 서로 다른 모델·모달리티의 표현이 수렴한다는 플라톤적 표현 가설 |
| 미독 | [Code World Model: Coding Agent as World Brain](papers/2608.25927.md) | 방법론 | Code World Model | Code World Model 읽기 01 — Code World Model |
| 미독 | [Programmable World Model](papers/2609.10540.md) | 방법론 | Code World Model | Code World Model 읽기 02 — Programmable World Model |
| 미독 | [WorldCoder-Bench: Benchmarking Physically Grounded 3D World Synthesis](papers/2606.01869.md) | 벤치마크 | Code World Model | Code World Model 읽기 03 — WorldCoder-Bench |
| 미독 | [World Editing: Intervening on Executable Worlds at Increasing Depth](papers/2610.02331.md) | 벤치마크 | Code World Model | Code World Model 읽기 04 — World Editing |
| 미독 | [PROWBench: Do Video Models Render What the Program Specifies?](papers/2610.02205.md) | 벤치마크 | Code World Model | Code World Model 읽기 05 — PROWBench |
| 미독 | [WorldDraft: If Code Builds the World, Can Video Models Just Render It? (WorldDraft)](papers/2611.16217.md) | 벤치마크 | Code World Model | Code World Model 읽기 06 — WorldDraft |
| 미독 | [Code World Model 2.0: Towards Infinite Controllable Video Generation (Invoker-Render)](papers/2611.22925.md) | 방법론 | Code World Model | Code World Model 읽기 07 — Code World Model 2.0 |
| 미독 | [WorldRuler: Interactive World Modeling under Configurable Rules (WorldRuler)](papers/2611.24869.md) | 방법론 | Code World Model | Code World Model 읽기 08 — WorldRuler |
| 미독 | [ContextRenderer: Dynamic-Context Video Generation for Interactive Game Worlds (ContextRenderer)](papers/2611.25838.md) | 방법론 | Code World Model | Code World Model 읽기 09 — ContextRenderer |
| 미독 | [Zing-1.0: A Playable World System Built on Controllable Rendering (Zing-1.0)](papers/2611.27336.md) | 기술 보고서 | Code World Model | Code World Model 읽기 10 — Zing-1.0 |
| 미독 | [OverSeer: Multi-Agent World Models Beyond What Agents See (OverSeer)](papers/2610.28554.md) | 방법론 | 비디오 월드 모델 | 고정 보조 카메라(CCTV 같은 시점)로 멀티 에이전트 월드 모델 일관성을 높인 논문 — MAC benchmark (overseers) |
| 미독 | [MultiWorldBench: Do Independently Controlled Views Describe One Shared World?](papers/2610.11723.md) | 벤치마크 | 비디오 월드 모델 | Minecraft에서 한 플레이어가 부순 블록이 다른 플레이어가 돌아왔을 때도 사라져 있는지 확인하는 멀티플레이어 벤치마크 |
| 미독 | [A Mesh to Remember: Persistent Appearance for Interactive Video Worlds (M2R)](papers/2611.32445.md) | 방법론 | Code World Model | 추가 읽기 — 메시 표면에 생성 특징을 저장해 재방문·이동·다중 시점의 외형을 기억하는 M2R |
| 미독 | [Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond (GenRender)](papers/2612.02428.md) | 서베이 | Code World Model | 추가 읽기 — 비디오 모델을 외부 명세에 따르는 생성 렌더러로 정리한 GenRender 서베이 |

초록과 공식 프로젝트 페이지를 바탕으로 초벌 분류했습니다. 읽기 상태는 사용자의 상태입니다.

## 주제별 보기

한 논문이 여러 주제에 속할 수 있습니다. 서베이와 방법론은 유형으로, 미독과 완독은 읽기 상태로 따로 관리합니다.

- [비디오 월드 모델](topics/video-world-models.md): 19편. 영상으로 세계 상태와 시간에 따른 변화를 모델링하는 연구.
- [비디오 이해](topics/video-understanding.md): 1편. 영상의 의미, 공간, 시간, 물리 및 인과 관계를 이해하는 연구.
- [비디오 생성](topics/video-generation.md): 12편. 영상을 생성하거나 편집하고 미래 장면을 예측하는 연구.
- [행동 학습과 에이전트](topics/embodied-agents.md): 5편. 관측과 영상 계획을 실제 행동, 제어, 환경 상호작용으로 연결하는 연구.
- [위치·상태 전이 (pos transition)](topics/pos-transition.md): 3편. 위치·상태 전이 모델링을 위해 참고한 논문.
- [RL + Diffusion](topics/rl-diffusion.md): 4편. 강화학습으로 diffusion·flow matching 생성 모델을 최적화하는 연구.
- [Diffusion 증류](topics/diffusion-distillation.md): 2편. Diffusion 생성 모델을 한 번 또는 소수의 생성 단계로 가속하는 증류·분포 매칭 연구.
- [표현 학습](topics/representation-learning.md): 1편. 모델이 학습한 표현의 구조와 정렬·수렴을 다루는 연구.
- [Code World Model](topics/code-world-model.md): 12편. 코드로 실행되는 세계·규칙과 생성 렌더러를 다루는 논문 읽기 목록.

## 내용으로 다시 찾기

이 프로젝트의 채팅에서는 ‘보관한 논문 중 마인크래프트에서 영상으로 행동을 배우는 거 찾아줘’처럼 말하면 됩니다. 다른 채팅에서는 이 공개 저장소 링크를 함께 주고 검색을 요청하세요. 내용을 읽을 수 있는 웹 도구, GitHub 연결 또는 로컬 파일 접근이 필요합니다.

로컬에서 키워드로 찾으려면:

```bash
python3 scripts/archive.py search "마인크래프트 행동"
python3 scripts/archive.py search "월드모델 서베이"
```

## 기록과 수정

`catalog.json`에 제목, 저자, 원문 링크, 한글 요약, 분류, 검색 키워드, 읽기 상태, 사용자 메모를 저장합니다. 새 논문을 등록할 때 arXiv ID가 같은 항목은 중복 생성하지 않고 갱신합니다. 원문은 arXiv 및 PDF 링크로 보관합니다.

분류표와 논문별 메모는 아래 명령으로 갱신합니다:

```bash
python3 scripts/archive.py build
python3 scripts/archive.py check
```

[엑셀 내려받기](paper_archive.xlsx)는 2026-10-24에 만든 초기 스냅샷입니다. 최신 목록은 이 페이지와 `catalog.json`에서 확인합니다.
