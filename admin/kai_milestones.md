# Kai Development Milestones

## To-Dos of 26/12/01

Philip:
- [ ] Audiostream to Malte UE Client
- [ ] Expose VLLM Params during Runtime for change
- [ ] Send Kimodo animation prompts with answer as well
- [ ] VAD
- [ ] KIMODO ZU DOCKER!!

Malte:
- [ ] How Audiostream in Audio2Face UE (over Websockets currently)
- [ ] GUI: Distortion Sliders
- [ ] Animation: "Loop" without hard cuts!
- [ ] Cloning Process!
- [ ] KIMODO ZU DOCKER!!

![Architecture as of 26/10/22](./261022_architecture.jpg)

## January Seminar and Event

### Features Needed For Seminar

- [ ] Orchestrator Program with GUI
  - [ ] Server-side implementation
  - [ ] Paramterize blend of individual limbs between tracking and mirroring
  - [ ] Animation Sequencer / Prompt Injection for procedural animations
- [ ] Cloning Process
  - [ ] Automate Visual Cloning (Best Case: Full MetaHuman - Worst Case: Just Facetexture)
  - [ ] Automate Voice Cloning
  - [ ] Build GUI with "setup story" which playfully extracts information needed from user
- [ ] Improve ASR module (Philip)
- [ ] Loop Kimodo animations seamlessly (Malte)
- [ ] Audio2Face in Unreal Engine (Malte)
- [ ] Overall Storyline for seminar
- [ ] Test Prompting capabilites of current LLM (Philip / Malte)

#### Open Questions

Some open questions are to be answered with the seminar people potentially.

- How many people can be cloned? How many machines are in use?
- How is the MetaHuman displayed? One vertical monitor?
- Where does the input signal come from? Camera, microphone needs to be specified
- How does the LLM decide what animation to prompt?
- Should the LLM autonomously decide the blending and future distortions?
- How can animations be stored in the future (sequencing)? As animation files or prompt lists with seeds?
- How should errors be handled? Limbs flying off etc


### Overall

* Shifting the architecture towards more flexibility by utilizing docker images hosting APIs orchestrated by a client application (Philip)


### 2026-10-01

LLM Backend API endpoint running (Philip)
- [x] vLLM hosting LLM backbone
- [x] custom optimized docker image for reproducibility (open source)

Mirrored and procedurally generated animations in Unreal Engine (Malte)
- [x] Drive Manny skeleton via LiveLink
- [x] Retarget Manny skeleton to MetaHuman
- [x] Construct rig from webcam subject via Google MediaPipe
- [x] additionally drive MediaPipe rig via NVIDIA Kimodo

### 2026-10-15

ASR (STT) + TSS endpoints running (Philip)
- [x] ASR architecture set (in-LLM vs separate module)
- [x] ASR endpoint running
- [x] TTS endpoint running

Unified GUI for sending and recieving data to external machine used to generate motion capture data via Kimodo (Malte)
- [x] Establish remote connection and stream data via tailscale
- [X] Send data to Unreal Engine simultanously, establish two LiveLink subjects

Simple distortion controller in UE (Malte)
- [x] Blend between mirrored and generated motion
- [ ] Distort rig via ControlRig, data distortion and / or vertex shader

Improve motion (Malte)
- [x] Mirroring: X Y Position translation, optionally locked in place
- [ ] Mirroring: Test infrared footage
- [ ] Kimodo: Loop generation, idle positions -> inifinite data stream / ALTERNATIVELY: check Ardy state for usability and potentially switch

### 2026-11-01

Client Application running (Philip)
- [ ] Endpoint Orchestration
- [ ] Demo Setup (speech to speech)

Cloning (Malte)
- [ ] Automate as much of MetaHuman creation process as possible
- [ ] Look into alternatives to MetaHumans: Generate 3D scan and rig via AI ?
- [ ] Utilize webcam to automate cloning process -> Idea: Take pictures as "masks" / facescan, use MediaPipe to get arm lengths etc
- [ ] Sketch setup process -> one wrapper programm that starts UE in background, fires up the motion GUI etc.

### 2026-11-15

Full pipeline tests (Philip)
- [ ] Realtime Goal Eval (compute resources sufficient?)

Marry both pipelines (Malte)
- [ ] Drive face from TTS
- [ ] Generate motion from LLM
- [ ] Orchestrate distortions from LLM / GUI -> "Temperature" slider to change AI involvement

### 2026-12-01

Finetuning (Malte)
- [ ] Improve mirroring
- [ ] Improve prompting for motion generation
- [ ] Improve distortion layer
- [ ] Test and iterate on the cloning process

Switch to real-world application (Malte)
- [ ] Plan actual setup in workshops
- [ ] Test connectivity and data transfer
- [ ] Plan data collection methods and legal stuff

### 2026-12-15

Bugfixing (Malte)
- [ ] Mirroring
- [ ] Motion Generation
- [ ] Unreal Engine
- [ ] GUIs

Build the actual setup (Malte)
- [ ] Monitor
- [ ] Camera
- [ ] HCI
- [ ] Data collection

### 2027-01-01

Test the workshop setup (Malte)
- [ ] Data transfer
- [ ] Data collection
- [ ] Hardware
- [ ] Acessibility