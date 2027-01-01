# Awesome System One Models [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A list of System One models, a class of AI models built to make fast, structured decisions (also called decision models). Jev from TypeSafe was the first. This list covers it, the open and hosted alternatives, and the agents, tools, SDKs and benchmarks built around them.

A System One model doesn't write text. You hand it some state and a few typed questions, and it answers with a choice, a score, or a yes/no probability. There's nothing to parse, and it's fast and cheap enough to sit in front of routing, classification, verification and agent supervision. Extraction models, a sibling class, answer with typed values instead of choices. The name comes from Kahneman's System 1, and the wider System 1 / System 2 research is under Reading.

[system-one-models.com](https://system-one-models.com) has a searchable, sortable version with stars and growth for each entry.

## Contents

- [Models](#models)
- [Serving & runtimes](#serving--runtimes)
- [Applications](#applications)
- [SDKs & Adapters](#sdks--adapters)
- [Baselines](#baselines)
- [Evaluation](#evaluation)
- [Reading](#reading)

## Models

Trained decision models, hosted or open weights: state in, typed answers out.

### Open weights

- [agent-jev](https://github.com/malevrigns/agent-jev) - 0.6B decision model that reads diffs, traces and logs and returns calibrated distributions in one forward pass.
- [Ainvest-Decision-27b](https://huggingface.co/Ainvest-World/Ainvest-Decision-27b-v1.0) - Text-only Qwen3.8-27B model that scores options through a custom 255-way readout. Refuses over-long prompts instead of truncating them.
- [aiXdecision](https://github.com/aixcoder-plugin/aiXdecision-4b) - aiXcoder's 4B decision model for software-engineering evidence (code, tests, tool output), released with SWE-DecisionBench.
- [Arcbright Elf 1](https://huggingface.co/arcbright/elf-1-12b) - Indie Gemma-4 fine-tune family (12B and 31B) with a published reproduction dataset and serving code. Refuses over-long inputs instead of truncating them.
- [basal-omni-1.0-ultra](https://huggingface.co/Remek/basal-omni-1.0-ultra) - Polish–English Gemma 4 decision family on its own [basal engine](https://github.com/rkinas/basal), with up to 255 options, tool picking and certified confidence thresholds.
- [bekko-system-one](https://github.com/hotchpotch/bekko-system-one) - Tiny experimental choice/noul/score and reranking models (17M–400M) with a training toolkit, a public dataset and ONNX inference in Node and the browser.
- [Beveridge](https://huggingface.co/sathiskumarjothi0/Beveridge-Large-C) - 398.2M English decision model (ModernBERT-large plus a small decision network) that runs on a laptop CPU, with a `bev-decisions` PyPI package.
- [Bielik One](https://huggingface.co/speakleash/Bielik-One-11B-v3.1-r1) - SpeakLeash's Polish-first decision models (4B–11B) covering EU languages, served on stock vLLM or as a 1 GB adapter.
- [Bobcat Flash 1.2](https://huggingface.co/sanghwa-na/bobcat-flash-1.2) - From foxl.ai, an English/Korean Gemma-4-26B-A4B build for long decision contexts, with published long-context degradation and wrong-answer-injection results.
- [Bonsai-JEV](https://www.modelscope.cn/models/dakepeng/Bonsai-JEV) - The JEV recipe on Prism ML's ternary Bonsai 2 27B: a vision-capable 27B decision model that runs in ~7 GB.
- [cerno](https://huggingface.co/apertixai/cerno-27b-v1.1) - Apertix AI's 27B/9B/4B Qwen3.8 family that reads the input twice with a fitted temperature, with inference code and full Decision Index runs published.
- [chinese-decision-unified](https://www.modelscope.cn/models/quincyqiang/chinese-decision-unified-4b) - Chinese-native models (0.8B–4B, Qwen3.5) that return letter-logit decisions and typed span extraction from the same forward pass. [Paper](https://arxiv.org/abs/2609.36965)
- [CHOICE](https://huggingface.co/collections/davoodwadi/choice-decision-models) - Kev fine-tunes trained on 170K human survey choices to simulate respondents, cutting treatment-effect error by 22–89% on held-out studies. [Paper](https://arxiv.org/abs/2611.31613)
- [Chon-1.0-12B](https://huggingface.co/ninhnv/chon-1.0-12b) - Vietnamese–English LoRA on Gemma-4-12B-it for choice, yes/no and score, served by the [chon](https://github.com/xoai/chon) package. Some decisions take a slow extra pass.
- [Clef](https://huggingface.co/Cloudflare/clef-2) - Cloudflare's open decision models on Qwen backbones; the second-generation Clef 2 puts a joint schema head on a Qwen4 MoE over text, JSON and up to 32 images, and Clef-omni covers audio and video. Also hosted on Workers AI.
- [CLM](https://github.com/Contrastive-LM/CLM) - Contrastive model whose dual state/action encoders let candidates embed once and cache. Claims Jev parity on computer-use, gaming and tool-calling.
- [Copernicus](https://huggingface.co/Poindexter-Labs/Copernicus-31B) - Poindexter Labs' merges: a 31B weight merge of KnowLine-31B-Gen1 and Sieve-31B-v3, and a 57B Gemma+Qwen ensemble.
- [Cua-S1](https://github.com/trycua/cua/tree/main/libs/cua-s1) - Research stack for small specialist computer-use models, from a sub-1M-param option scorer to Qwen3.5-4B LoRAs trained with RL in live GUIs.
- [d1](https://www.liquid.ai/blog/d1-open) - Liquid AI's open decision models (3B, 2B, and omni builds with audio) with GGUF and native vLLM support, under the LFM Open License (commercial limits above $10M revenue). Hosted d1.3-ultra tops Artificial Analysis's Decision Index.
- [d3](https://huggingface.co/vllm-sr/d3-ultra) - vLLM-SR's decision models (27B to 0.6B) over text, JSON, images and video, adding `box` grounding and `track` outputs, with a free hosted API.
- [Decibel](https://huggingface.co/decagon-ai/Decibel-30B-A3B-v0) - Decagon's audio-and-text decision model on Qwen3-Omni that takes policy context, up to 128 options and a "something else" choice, released with AudioDecisionBench.
- [decider](https://github.com/Mapika/decider) - Qwen3.5 and Gemma-4 fine-tunes plus training-free readouts of larger chat models, served on TypeSafe `/v1/systemone`.
- [Decisio](https://opendecisio.com) - Open Gemma 4 decision family whose [tuned-commit variants](https://huggingface.co/tachara-ai/Decisio-12b-tuned-commit-think) reason briefly only on low-confidence items.
- [deepopen](https://github.com/deepopen-com/deepopen) - Multilingual System 1 SDK on upstream Laya checkpoints, with a router, choice/score/noul presets and calibration reporting, as a library or CLI.
- [dgem](https://github.com/GoogleCloudPlatform/dgem) - Google Cloud's zero-shot decision model on DiffusionGemma that answers policy templates in one diffusion pass, with a hesitation score for abstention.
- [Dialog-DCN-1](https://github.com/PolyAI-LDN/dialog-dcn-1) - PolyAI's open audio decision models (E4B, 7B, 30B-A3B) that answer multiple-choice questions about recorded or live calls.
- [dohnuts](https://github.com/PsiACE/dohnuts) - PsiACE's small multimodal models that choose, judge or score over a message, document or image, with several questions sharing one input.
- [dopest-1.0-31b](https://huggingface.co/dopest-studio/dopest-1.0-31b) - English/Polish Gemma-4-31B LoRA with an optional `--reason` pass where the base writes a short rationale under time and cost budgets.
- [Drex](https://github.com/nace-ai/drex-decision-models) - Nace.AI's decision models and API, with a foundation-model paper. Weights are Open RAIL-M (DLM is CC BY-NC), not Apache; the newer multimodal [Drex Max](https://console.nace.ai/docs/drex/guides/drex-max) is hosted only.
- [DuplexJev](https://github.com/adventists-ai/duplexjev) - Speech decision models (32B and 4B) for full-duplex voice agents that judge turn-taking and dialogue state in one pass on vLLM.
- [FlexDM-LoRA 2.1](https://huggingface.co/1000luca/FlexDM-LoRA-v2.1) - 4 GB LoRA on an unchanged Gemma-4-31B-it, served unmerged in vLLM with no custom runtime. CC BY-SA 4.0.
- [FRIDA](https://github.com/ai-forever/FRIDA) - SberAI's Russian/English decision models: a text encoder for choice, score, noul and ranking, plus multimodal V2 models (1.8B and a 28B-A2.5B MoE).
- [GEV-26B-Decide](https://huggingface.co/autotrust/GEV-26B-Decide) - AutoTrust's Gemma 4 model that answers in one pass and lets the base think below 0.8 confidence. The org also ships the dual-head [Decider-Pro family](https://huggingface.co/autotrust/AutoTrust-Decider-Pro-Vision-27B).
- [GLiNER2.5-Decide](https://huggingface.co/fastino/GLiNER2.5-Decide) - Small encoder from the GLiNER team that takes any label set at call time; scores near chance on JevBench's multi-step items.
- [GS1](https://github.com/bigai-nlco/GS1) - BIGAI's open decision models (0.8B–9B) with a cross-attention head over each candidate, trained with RL on a Brier reward.
- [GUI-Decisions](https://github.com/infinitylogesh/GUI-Decisions) - GUI grounding read from next-token distributions over a fixed action template, with coordinates as 256-bin labels instead of JSON digits.
- [H2O-Lightning-4B](https://huggingface.co/h2oai/h2o-lightning-4b) - H2O.ai's multimodal decision family: an Apache 2.0 Qwen3.5 4B, plus larger builds up to 120B that are gated under a non-commercial license.
- [hs-decide-1-flash](https://huggingface.co/hindsight-ai/hs-decide-1-flash) - Hindsight AI's first decision model, a flash-sized release.
- [imajev](https://huggingface.co/mohit67890/imajev-4b) - Qwen3.5 vision-LoRA family (2B/4B/9B plus GGUF) that ImageJevBench credits with leading open weights.
- [inkling-2-mini-decision](https://huggingface.co/eltokh7/inkling-2-mini-decision) - "System 1.5" on Inkling-2-Mini: looped-transformer adaptive depth with conformal risk control and a calibrated System-2 escalation head.
- [Intern-Decision](https://huggingface.co/collections/internlm/intern-decision) - Shanghai AI Lab's multimodal family (0.8B/2B/4B on Qwen3.5) returning an answer distribution per question in one pass over text and images; its Apache successor [Sage-Decision-1.5](https://huggingface.co/internlm/Sage-Decision-1.5-27B) spans 0.8B–27B.
- [iota-decide-4b](https://huggingface.co/macrocosm-os/iota-decide-4b-v0.4) - Macrocosmos AI's Qwen3.5-4B decision model, trained with streaming DiLoCo across 16 consumer RTX A4000s over the open internet.
- [Jebadiah v2.1](https://huggingface.co/frontier-infra/jebadiah-27b-v2-1) - Frontier Infra's LoRA pair (27B and 9B) that assigns a probability directly to each option, with GGUF and MLX builds.
- [Jeeves](https://github.com/PostHog/jeeves) - PostHog's open 9B that answers directly at ≥0.9 confidence and otherwise reasons first. Arize found it fragile to rewording.
- [Jeff-1.1](https://huggingface.co/jgeuter/Jeff-1.1-Qwen-4B) - The Inner Jev paper authors' model family (4B/12B/31B) applying its recipe. CC BY-NC 4.0 weights. Not the `jeff` runtime or Jeffan.
- [Jeffan-31b-1710](https://huggingface.co/tattrongvu/Jeffan-31b-1710) - Full Gemma-4-31B fine-tune in a family that runs from 4B to 31B across Qwen3.5, Qwen3.8, Gemma 4 and Inkling-2-Mini bases.
- [Jeva](https://github.com/LiQiiiii/Jeva) - NUS model that encodes each candidate independently for permutation-stable decisions over up to 2,048 options, with an explicit "none applies" probability.
- [JevAlt](https://github.com/mertkayacs/jevalt) - Open 4B decision models for English, Turkish and German behind a `/v1/systemone` server; the quantized builds run on a CPU in about 3 GB of RAM.
- [JevEmbed](https://github.com/HITsz-TMG/JevEmbed) - HIT-TMG's recipe for turning an embedding model into a decision model with `choice` / `score` / `noul` heads.
- [Jeveration](https://github.com/Carol-lyh/Jeveration) - Decision paradigm applied to image generation: a frozen VLM returns a whole 512×512 image as one joint decision in a single forward pass, and the same checkpoint does image-to-image and dense prediction.
- [JevK5](https://github.com/allebee/jevk5) - Open-weight Jev alternative (4B and 9B) serving `/v1/systemone`, trained by two-teacher distillation.
- [jevlike](https://github.com/vinnylarouge/jevlike) - Trains a small one-pass scorer that returns one probability per option over a changing list of text options.
- [Jev-Omni](https://huggingface.co/akhilaaa3/Jev-Omni) - Gemma 4 12B classifier that takes text, image, audio or video and returns a probability per option. One question per call, best under ~20 options.
- [jevos](https://github.com/feder-cr/jev) - MiniCPM5-1B cut to 17 layers, shipped as one CPU binary that answers yes/no, choice and (early) score questions in Jev's wire format.
- [jina-decision-v1](https://huggingface.co/jinaai/jina-decision-v1) - Jina AI's Gemma 4 26B-A4B decision model with 256K context and a security question library mapped to MITRE ATLAS and OWASP. CC BY-NC. [Paper](https://arxiv.org/abs/2612.23866)
- [jiwo](https://github.com/jiwidi/jiwo) - Small decision models on Qwen3.5 (0.8B and 4B) serving `/v1/systemone`.
- [julia-1](https://huggingface.co/SupersonicLabs/Julia-1) - Supersonic Labs' 144M multilingual decision model on mmBERT-small, giving choice/score/noul probabilities on CPU.
- [Kanana-2-v-decide-3b-2611](https://huggingface.co/kakaocorp/kanana-2-v-decide-3b-2611) - Kakao's 3.67B Korean/English text-image model that embeds each candidate separately and scores by cosine similarity. Custom Kanana Open License.
- [Karpo Decision](https://huggingface.co/MachinePulseAI/karpo-decision-31B) - MachinePulseAI's multimodal family (0.8B to 31B) with a serving implementation and full results published.
- [kev](https://github.com/jaredpalmer/kev) - LoRA plus pointer readout in four sizes (0.8B to 27B), a calibrated drop-in for TypeSafe `/v1/systemone`, with Kev-4B also on OpenRouter.
- [Kev-Bio](https://github.com/moeinheidari7829/Kev-Bio) - Medical ultrasound biometry as System One decisions, built on Kev-0.8B and scoring each caliper endpoint over a per-pixel probability map.
- [KnowLine](https://huggingface.co/PelaAI/KnowLine-31B-Gen2) - PelaAI's Gemma-4-31B-it fine-tunes trained in a self-evolving, agent-driven loop, in a family from 0.8B to 35B-A3B.
- [Laya](https://github.com/NandhaKishorM/laya) - Multilingual non-autoregressive engine for typed choice/score/noul over 100+ languages in one pass. Its typed-decisions checkpoint is the base for community fine-tunes.
- [LemonDecider](https://huggingface.co/inclusionAI/LemonDecider) - Ant Group inclusionAI's 4B multimodal decision model on Qwen3.5, with its 1.2M-row training mix and per-row license evidence published.
- [Lev-3B](https://huggingface.co/cisco-ai/lev-3b) - Cisco's decision model for logs, covering anomaly detection and ATT&CK technique classification. [Paper](https://arxiv.org/abs/2610.38915)
- [LightDecision-1](https://github.com/LightDecision/lightdecision-1) - CUHK's 4B and 27B multimodal decision models that score free-text options in parallel branches with a permutation-equivariant head, so option order can't shift the result.
- [liquamen](https://huggingface.co/plantwaterer/liquamen) - Anonymous solo line (plantwaterer) on Gemma-4-31B-it whose kudhab member is distilled from karpo's output probabilities, with per-source license tables and recipes.
- [Logits Sigma-1 Duo](https://huggingface.co/logitshq/Logits-Sigma-1-Duo) - Single-GPU ensemble averaging KnowLine-31B-Gen1 and d3-ultra, with full license disclosure and an admission the public index was partly used for selection.
- [Lumma-Fev-27B](https://huggingface.co/FrontiersMind/Lumma-fev-27B) - FrontiersMind's Qwen3.8-27B fine-tune for English, Hindi, Tamil and Kannada with an option-scoring head. `score` questions are untested.
- [mammoth-1 / elephant-1](https://labs.baseten.co/articles/mammoth-1-and-elephant-1-frontier-decision-models) - Base Labs (Baseten) fine-tunes of Qwen3.5-27B and -9B with block-bidirectional attention so each question sees its options, now joined by joey-1 (2B), groundhog-1 and the Gemma-based bison-1 (31B).
- [Mammoth 1 (hosted)](https://www.baseten.co/library/mammoth-1/) - Base Labs' mammoth-1 hosted on Baseten Model APIs at $0.10/M input with free output and zero data retention by default.
- [MANTA](https://huggingface.co/gevaertlab/MANTA-27B) - Stanford Gevaert Lab's 4B and 27B medical decision models over clinical text and images, with a held-out MANTA-Bench. [Paper](https://arxiv.org/abs/2612.23439)
- [Marimba](https://github.com/Charcot-AI/marimba-api) - Charcot-AI's speech decision model on frozen Qwen3-ASR 0.6B for typed decisions over live speech, including turn-end and speaker-change detection.
- [MedJev](https://arxiv.org/abs/2611.20992) - Medical-image decision model that swaps Qwen3.5-4B's generative pathway for a decision head, reporting +7.93% accuracy and 6.04× speedup over the base VLM. [Code](https://github.com/zfkarl/MedJev).
- [MetaDecision-31B-Rain](https://huggingface.co/MeTask-Rain/MetaDecision-31B-Rain) - QAT W4A16 Gemma-4-31B-it base plus an unmerged per-request LoRA, both SHA-256 pinned. Scores high on JevBench capability but its cost and latency rank it low officially.
- [Mica](https://github.com/akivet/Mica) - Solo-built 4B for English, Korean and Chinese that ships its own INT8 CUDA runtime, a llama.cpp-based server and a state cache.
- [MiniCPM-OCR-Jev](https://huggingface.co/openbmb/MiniCPM-OCR-Jev) - OpenBMB's 2B on Qwen3.5 that scores whether a candidate OCR result for a text, formula or table region is correct.
- [Mizan-27B](https://huggingface.co/AlicanKiraz0/Mizan-27B-Turkish-Legal-Decision-Model) - Turkish legal-domain 27B decision model on Qwen3.6-27B with a demo Space. CC BY-NC.
- [MJev-Spatial](https://huggingface.co/mindlab-research/MJev-Spatial-4B) - 4B spatial decision model that answers distances and image points as coarse-to-fine candidate choices, read through the backbone's own attention.
- [MOBIUS-1](https://huggingface.co/vllm-sr/mobius-1) - vLLM-SR's decision models over text, images, video and PDFs, with add-on extensions for extraction, source checking, relations, boxes and tracking.
- [NanoJev](https://github.com/TianyuCodings/NanoJev) - 0.6B Jev replica on Qwen3-0.6B with decision heads, shipping the weights, dataset and end-to-end training pipeline.
- [Nemotron 3.5 Decision](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16) - NVIDIA's open 8B bidirectional decision model: up to 256 options and 512 questions per request over 128K-token inputs, in BF16 and NVFP4.
- [NeoHorse-Jev-4B](https://huggingface.co/TokenRhythm/NeoHorse-Jev-4B) - Prefill-only multimodal decision model on TokenRhythm's NeoHorse-1-4B backbone (itself from Qwen3.5-4B), with a paper.
- [NeuDecide](https://huggingface.co/spaces/neuphonic/neudecide) - Neuphonic's ~40 MB voice-action model that turns speech into an action decision in the browser via WebAssembly. The model repo is gated.
- [Nimble](https://github.com/bespokelabsai/nimble) - Bespoke Labs' contrastively trained decision models (9B and a CC BY-NC 27B on Qwen), not distilled from Jev, also served as an API.
- [OneJev](https://github.com/OmniJev/OneJev) - Multimodal family from the PlayJev authors (0.8B–27B) giving calibrated probabilities over screenshots, photos, video and text in one pass.
- [openjev](https://huggingface.co/openjev/openjev) - Qwen3.5 text+screenshot+DOM decision model for browser and desktop agents. CC BY-NC, and unrelated to the other similarly named Open Jev projects.
- [Open Jev](https://github.com/intikhab49/open-jev-typed-decision-engine) - 150M ModernBERT encoder answering `noul` / `choice` / `score` questions in one pass, trainable on a Colab T4 in ~30 minutes. Not SemIf, once also called OpenJev.
- [Open-Jev](https://huggingface.co/collections/ZefanCai/open-jev) - ZefanCai's open Jev-style post-training (27B and 9B) with a CC0 dataset. Unrelated to the ModernBERT `Open Jev`.
- [openJev-verdict-2.0](https://github.com/Heman10x-NGU/openJev-verdict-2.0) - 151M non-autoregressive ModernBERT decision engine with published calibration numbers. Claims the top spot over Jev and Laya on the LocalLLaMA typed-decisions benchmark.
- [OpenThai-SystemOne](https://huggingface.co/iapp/OpenThai-SystemOne) - 0.8B Thai-language decision model from the OpenThaiGPT org (iapp), with GGUF, an Ollama build and a demo Space.
- [OTel-2.0-Decision](https://huggingface.co/farbodtavakkoli/OTel-2.0-Decision-26B-A4B-4bit) - Telecom decision model on 4-bit Gemma-4-26B-A4B from the Open Telco AI family, with a paper and AMD and H100 serving recipes.
- [Phocinae](https://github.com/Phocinae/Phocinae-Largha-150M-v1) - Largha-150M, a 144M English-first bilingual decision model on mmBERT-small with calibrated answers robust to option reordering.
- [Piccolo1.5](https://huggingface.co/agentscope-ai/Piccolo1.5-27B) - AgentScope's (Alibaba) vision-language decision models for agents, choosing tools, selecting context and checking screens, with an optional second pass through shared layers.
- [PlayJev](https://github.com/OmniJev/PlayJev) - 0.8B multimodal Jev-like model that plays GUI games directly from raw pixels.
- [Quyet](https://huggingface.co/chinhnc/Quyet-1.2-Large) - Gemma 4 decision family (Tiny to 31B) with a separate option head, served via the `quyet` Python package.
- [Qwen-Audio-3.1-Jev](https://huggingface.co/FunAudioLLM/Qwen-Audio-3.1-Jev) - Audio decision model on a Qwen3.5-35B-A3B backbone with choice, noul and score heads, plus a streaming Tiny build. CC BY-NC-SA.
- [REAX](https://huggingface.co/decisionmodels/REAX-1.5) - Bittensor subnet-92 ensemble of competition-winning fine-tunes with karpo-decision-31B and d3-ultra on one GPU, with a hosted EU API.
- [ReJev](https://github.com/Joe-rq/ReJev) - Independent LoRA reproduction of Jev-style post-training on MiniCPM5-2B with a sealed holdout and significance tests. Covers single-letter `choice` only.
- [RSI-Jev](https://github.com/Shanghua-Gao/RSI-Jev) - Self-improving research loop where AI agents pre-register predictions, train decision models and retire their own champions, publishing failures too.
- [Sarvam Prism](https://huggingface.co/sarvamai/prism) - Sarvam AI's 105B MoE (10B active) for typed decisions in English and Indic languages. Needs a custom FP8 runtime and ~120 GB of GPU memory.
- [SenseNova-Decision-4B](https://huggingface.co/sensenova/SenseNova-Decision-4B) - SenseTime's multimodal decision model over text, images and video that also returns bounding boxes and event start/end times.
- [Shield-Jev](https://github.com/ant-intl/Shield-Jev-1.0) - Ant International's 9B and 27B risk and compliance models that score whole checklists in one pass and abstain when no option applies. [Paper](https://arxiv.org/abs/2612.21442)
- [Sieve](https://huggingface.co/sthanika-ai/Sieve-31B-v4) - Decision family from sthanika-ai (0.8B–31B) whose 31B is a full fine-tune reading option letters with bidirectional global attention.
- [Smaug-Decisions](https://huggingface.co/abacusai/Smaug-Decisions) - Abacus.AI's 4B Gemma-4-E4B decision model over audio, images and text, with a 0.7B audio-only fast tier.
- [Standard One](https://huggingface.co/StandardThinking/StandardOne-8B-SH) - StandardThinking's 3B–35B family with a joint schema head that scores every question's options in one pass, plus its own SGLang engine.
- [Starlord-27B](https://huggingface.co/xsdfasfgsa/Starlord-27B-v2.2-preview) - One forward pass over state and all questions, reading candidate logits from the raw vocabulary, in 0.8B–27B previews. CC BY-NC-ND.
- [StartLux-Decision](https://github.com/StartLuxLabs/StartLux-Decision) - 0.8B–27B family emitting a calibrated probability per option and thinking briefly only when unsure. Weights are CC BY-NC.
- [Strands Decider](https://github.com/strands-labs/strands-decider) - Strands Agents' Gemma 4 family (E2B to 31B) with a reliability score per answer. Amazon reports replacing Sonnet 4.6 ticket labeling with it at equal quality and 98% lower cost.
- [Surogate Rune](https://huggingface.co/surogate/rune-26b-a4b-GGUF) - Full fine-tune of Gemma 4 26B-A4B for typed decisions over text and images, powering Surogate's hosted s1-pro. Weights are gated behind HF's terms.
- [system-one-open](https://github.com/mithalouni/system-one-open) - Jev-style replica on Gemma 4 E2B / Gemma 3 270M, trained and served on Modal, with live demos for support, Doom, browser-use and smart home.
- [Tacit / Tacitus](https://huggingface.co/collections/morriszjm/tacit) - Nokia's trained siblings to AnyJev: Tacit (1.7B–9B, Qwen) self-distills with no human labels, and Tacitus-31B fine-tunes Gemma-4-31B-it.
- [T-Decision-1](https://huggingface.co/t-tech/T-Decision-1-27B) - T-Tech's Russian and English decision family in five sizes (0.8B–27B), with its own T Decision Index.
- [Tev1](https://github.com/togethercomputer/tev1) - Together AI's Qwen3.5 fine-tunes that return one option letter via ordinary next-token decoding, with a "train your own for $17" writeup.
- [this-that-model-1.0](https://arxiv.org/abs/2609.23886) - Paper on flock-io's 2B typed decision model: ~30 ms decisions at "a millionth of a cent", but arithmetic collapses (0.560).
- [THX-01](https://huggingface.co/doofz/THX-01) - HAL-X's 322M multilingual encoder that answers typed questions and also returns numeric extractions, excerpts and citations. 1,024-token input limit.
- [THX-02](https://www.modelscope.cn/posts/438137) - HAL-X's 4.5B multimodal Qwen3.5-based decision model with an on-demand 60M thinking adapter. Successor to THX-01, ModelScope-first.
- [THX-03 Lite](https://huggingface.co/HAL-X-AI/THX-03-Lite) - HAL-X's multimodal decision model that can mark the sentences an answer rests on, pull exact values from text and PDFs, and draw boxes on images.
- [TinyDecide](https://huggingface.co/TheREZOR/TinyDecide) - 10M-parameter ELECTRA-small decision model with 4-bit engines for the browser, Python, Rust and an 8 MB ESP32-S3 microcontroller.
- [Torchcast Decision](https://huggingface.co/torchcast-ai/torchcast-decision-31b) - Torchcast AI's 4B–31B family whose 31B Gemma-4 fine-tune leads JevBench's capability board. The 12B and 27B are CC BY-NC.
- [Turion Jev 31B](https://huggingface.co/turion-ai/turion-jev-31b) - Turion AI's Gemma-4-31B-it LoRA-soup fine-tune, decontaminated against the public suite, also hosted at $0.021/M on Turion's API.
- [Valen](https://github.com/Valen-Team/Valen) - Multimodal family (0.8B–27B) scoring text, images and video against supplied candidates, plus bounding boxes for `bbox` questions in the same pass. [Paper](https://arxiv.org/abs/2612.19976)
- [vegaml](https://github.com/NandhaKishorM/vegaml) - Typed decisions from a frozen LM plus a small physics engine, with calibrated probabilities, conformal answer sets and an abstain flag.
- [Vela](https://huggingface.co/vllm-sr/Vela-2.0-0.3B) - KR Labs × vLLM Semantic Router family for routing, prompt-attack, PII and hallucination screening with span answers, now at Vela 3.1.
- [venn-vdm](https://github.com/markrussinovich/venn-vdm) - Mark Russinovich's personal project that trains typed decision heads in one call over embeddings you already have.
- [VideoJev](https://github.com/MCG-NJU/VideoJev) - Nanjing University's video model doing temporal grounding and QA as typed decisions. Its paper reports >100× QA speedup over autoregressive video LLMs at parity.
- [VLX-Decide](https://github.com/om-ai-lab/VLX-Decide) - OmAI Lab's 2B and 27B multimodal decision models that score grounded candidates (boxes, GUI targets, video spans) through a Mixture of Readouts. Custom OmAI license.
- [Wald-26B-A4B](https://huggingface.co/org2ai/Wald-26B-A4B) - org2ai's full-parameter decision training of Gemma-4-26B-A4B with a contamination scan, an optional confidence-gated think step and a 4B sibling.
- [WaterSheep](https://github.com/SamratDuttaOfficial/WaterSheep) - ModernBERT-base fine-tune answering `noul` / `choice` / `score` and multi-label questions over TypeSafe `/v1/systemone`, with a browser ONNX build.
- [WeMM-JEV](https://huggingface.co/Rover00/WeMM-JEV) - 27B decision model on Qwen3.8-27B taking text plus multiple images, with a probability per option in one forward pass.
- [Winnow-12B](https://huggingface.co/EldanRing/Winnow-12B) - GGUF-first local vision decision family (12B / E4B / E2B on Gemma 4), Ollama-ready.
- [xor](https://systemonemodels.ai/juspay/xor) - Juspay's merged-LoRA Qwen3.6-35B-A3B decision model with a pinned SGLang bundle, answering over text, images or video on TypeSafe `/v1/systemone`.
- [z3-mini-soup](https://huggingface.co/zils-ai/z3-mini-soup-preview) - Zils's Bittensor subnet 127 weight-average of three Qwen3.5-4B decision models that beats each ingredient on the private exam.

### Hosted

- [Aliyun Bailian Decision Model](https://help.aliyun.com/zh/model-studio/decision-model-api) - Alibaba Cloud's hosted decision model on the TypeSafe System One protocol, with DashScope SDKs; the TypeSafe SDK works by repointing the base URL.
- [Celeris-1](https://celeris.ai) - Celeris's hosted decision model over text, structured data or images that can attach a one-sentence reason to each answer.
- [Cicero](https://huggingface.co/butler-compute/Cicero) - Butler Compute's Qwen3.5-35B-A3B post-train answering over text, a chat or up to four images, hosted and as open weights. Benchmark numbers so far are vendor-run.
- [Databricks ai_decide](https://www.databricks.com/blog/introducing-aidecide-make-fast-decisions-your-governed-data) - SQL `ai_decide()` over governed data plus a REST endpoint, with answers Databricks calls compatible with the TypeSafe API. In beta.
- [Decider](https://openrouter.ai/perplexity/pplx-decider-v1.3) - Perplexity's decision model on the System One request shape, with `locate` span extraction in v1.3. Open weights on [Hugging Face](https://huggingface.co/perplexity-ai).
- [Decider 1](https://meragpt.com) - meraGPT's hosted System One decision model (unrelated to Perplexity's), with per-question independent evaluation and an "I don't know" option.
- [decide.sh](https://decide.sh) - Fine-tunable decision models for support, document review and compliance, hosted or on-prem, in early access. Tops JevBench's API composite.
- [Gemini Decision](https://aistudio.google.com/docs/decisions-api) - Google DeepMind's hosted decision models over text, images, audio, video and PDFs with up to 1,000 questions per request; Gemini Decision 2 adds a 256K context and full-range yes/no probabilities, so thresholds set on 1 need recalibrating.
- [GLiDE](https://fastino.ai) - Fastino's 0.4B–27B single-pass decision models distilled from reasoning teachers, hosted and as [open weights](https://huggingface.co/fastino/GLiDE-27B) under the Fastino Community License (free below a revenue cap, not OSI).
- [HeyGen Decision 1](https://developers.heygen.com/docs/models/heygen-decision) - HeyGen's typed-decision API over text, JSON, images, audio or video, with up to 400 named questions per request. Trial keys and OAuth are not accepted.
- [Instinct](https://github.com/SerendipityOneInc/instinct) - ZooWork's decision API: training-free readouts of frozen Qwen3.8-27B and Qwen3.5-4B, plus a tuned 4B with open weights and open Instinct-Reranker models (0.8B–4B) that return a stable P(yes) per candidate. [Paper](https://arxiv.org/abs/2612.00868)
- [Jev](https://typesafe.ai) - TypeSafe's System One model: Choice, Score and Noul over a state in one request, trained with RLCD. Hosted API; weights unpublished.
- [Jev Router](https://openrouter.ai/typesafe/jev-router) - TypeSafe's Jev-based router that picks the best model and reasoning effort for each request.
- [kettei](https://docs.sqwish.ai/introduction) - Sqwish Labs' decision models behind the OneHot API, adding ordinal expected-level answers and abstention policies; speaks Jev's format natively.
- [Mercury Decide](https://docs.inceptionlabs.ai) - Inception's System One decision model, from the diffusion-LLM lab behind Mercury, served on Inception's own API.
- [Microsoft-Decision-1](https://commandline.microsoft.com/microsoft-decision-1-model-foundry/) - Microsoft's Qwen3.5-9B post-trained for single-pass choice/noul/score plus rubric grading, generally available in Foundry with image input since 1.1.
- [Myles-G](https://www.launchables.ai/licensing) - Launchables' 12B and 31B decision tiers (self-reported Gemma 4 LoRA merges), hosted or licensed to run on your own hardware.
- [OpenAI Decisions API](https://developers.openai.com/api/docs/guides/decisions) - OpenAI's decision API: text or image context plus a fixed answer set, returning typed answers with confidence, with shared-input caching.
- [Parallel Decisions](https://docs.parallel.ai/decisions/decisions-quickstart) - Decisions grounded in the live web: Parallel retrieves evidence before answering and returns citations with every response.
- [Reflex](https://www.morphllm.com/products/reflex) - Morph's hosted decision model on the `/v1/systemone` wire, with priced state caching and published cache-reuse data. Unrelated to the open `reflex` runtime.
- [RightNow](https://www.rightnowai.co/docs/decision-model) - Hosted multimodal decision API with first-class abstention and idempotency keys that replay stored answers, built for long-running applications.
- [Sage](https://levanto.ai) - Levanto Labs' closed decision API, now Sage2 with typed extraction and streaming decisions that update as context changes.
- [Snowflake Decision](https://www.snowflake.com/en/blog/snowflake-decision-cortex-ai-functions/) - `AI_COMPLETE` applies choice/score/noul questions across whole tables inside Snowflake. Private preview, throughput-shaped (seconds per call).
- [Solar Decide](https://console.upstage.ai/api/systemone) - Upstage's beta decision model on the `/v1/systemone` schema with 512K context; `choice` is limited to 26 letter options.
- [Span-01](https://openrouter.ai/respan/span-01) - Respan's behavioral-monitoring model: describe a behavior and get present / absent / not-observable probabilities on a conversation. Open [Span-02](https://huggingface.co/respanai/span-02) weights are Apache.
- [SPX-CD](https://surdai.com/) - SurdAI's hosted router/cascade on the `/v1/systemone` shape rather than a single model, in public beta, with open [SPX-CD-Omni](https://huggingface.co/SurdAI/spx-cd-omni) weights.
- [SubQ Snap](https://subq.ai) - Subquadratic's multimodal decision model with a 384K context on a proprietary subquadratic sparse-attention stack.
- [Super Decider](https://github.com/Singularity-Compute/super-decider) - Singularity Compute's DiffusionGemma-26B-A4B decision model that thinks only when unsure, hosted and as open weights.
- [Tazo](https://tazolabs.com) - Audio-native decision model: raw call audio in, a calibrated probability per caller-defined option, no transcript. Open [weights](https://huggingface.co/tazolabs/tazo-decision-v1) are Apache.
- [Trio-Spark](https://github.com/machinefi/trio-spark) - MachineFi's hosted `/v1/systemone` decision model for text, images or sampled video frames. Closed weights.
- [wity-1](https://wity.alphanimble.com/) - Alphanimble's hosted decision model with an auto-reasoning mode. Closed API.
- [Zoom Decisions](https://developers.zoom.us/docs/ai-services/decisions/) - Zoom's hosted decision API for yes/no, choice and score questions over text and images, in standard and Pro tiers.

### Extraction models

- [CalOn](https://github.com/extraordinarylab/calon) - 0.6B encoder for zero-shot entity, relation and event extraction that returns exact spans with calibrated probabilities.
- [Clairic](https://developers.cloudflare.com/workers-ai/models/clairic/) - Cloudflare's open-weights System One extraction model that fills spans, numbers, dates, estimates and forecasts, each with `confidence` and `p_null`.
- [Inola Resolver](https://inola.ai/docs/models/resolver/) - Hosted model that answers open-ended questions with verbatim quotes and offsets, plus the probability that the text holds no answer. [Benchmarks](https://github.com/inola-ai/model-evals/tree/main/models/resolver)
- [LingDT-Decision-Extract-4B](https://huggingface.co/antdigital-ai/LingDT-Decision-Extract-4B) - Ant Digital's open 4B model that extracts schema-named spans with character offsets and answers choice, noul and score in the same prefill. The newer [Decision-Fast-1.1](https://huggingface.co/antdigital-ai/LingDT-Decision-Fast-1.1) can also select several correct options in one pass. No license stated on either. [Paper](https://arxiv.org/abs/2612.26357)
- [ReDefiNER](https://github.com/Jungroo-AI/redefiner) - 0.8B non-generative span extractor that follows an editable plain-English rulebook of types, rules and precedence; runs on CPU.

## Serving & runtimes

Run one, or turn any open model into one. Same request shape, no new training.

### Serve any open model

- [AnyJev](https://github.com/nokia-applied-research/AnyJev) - Nokia Applied Research's training-free method that turns any LLM into a Jev-style decision model, correcting positional and label bias.
- [djev](https://github.com/Davipar/djev-dev) - DiffusionGemma plus vLLM: an inference method rather than new weights, with native image inputs and a hosted API.
- [Flide](https://github.com/OmniJev/Flide) - Decision-model inference engine that forks the shared state exactly per question, giving up to 9.5× over vLLM and SGLang with bit-identical answers ([paper](https://arxiv.org/abs/2610.42148)).
- [hunch](https://github.com/undrgrnd-labs/hunch) - Embedding-based systemone proxy that distills a teacher decision model into vector space, giving decisions without a model call.
- [ippon](https://github.com/sqwishai/ippon) - Sqwish's Mac runtime for local decision models over text, images, audio and video, with an MCP server for coding agents.
- [jeff](https://github.com/logan-markewich/jeff) - Self-hosted drop-in on GLiFormer 400M that speaks the TypeSafe request shape.
- [jevmlx](https://github.com/bnsd55/jevmlx) - Jev-style constrained decisions for any MLX model on Apple Silicon, scoring every allowed answer in one pass so output is valid by construction.
- [jev-visual](https://github.com/hr98w/jev-visual) - Educational Jev-like visual inference experiment on Apple Silicon: shared context, direct candidate scoring, and local visual demos.
- [llama.cpp](https://github.com/ggml-org/llama.cpp/pull/29818) - `llama-server` serves `/v1/systemone` natively over GGUF decision-model checkpoints, on a laptop or CPU box.
- [LLM2Jev](https://github.com/Yinsongxu/LLM2Jev) - Adapts local language models into Jev-compatible Choice / Score / Noul decision engines via prefill-only binary inference.
- [MediaPipe Decision Maker](https://developers.google.com/edge/mediapipe/solutions/decision/decision_maker) - Google AI Edge's on-device task for choice, boolean and rubric questions in one pass, on Web, Android, iOS and Python.
- [Ollama](https://docs.ollama.com/capabilities/decision) - Native `/v1/systemone` on localhost for pulled decision models, plus a paid cloud option. Confidence measures peakedness, not correctness.
- [ollaya](https://github.com/ollaya-dev/ollaya) - Ollama-style CLI that pulls and serves Laya, decider, NLI and GLiClass models behind a TypeSafe-compatible `/v1/systemone` endpoint.
- [open-alternative-jev](https://github.com/ikermoel/open-alternative-jev) - In-process Python library for System One-style decisions from open weights, with an opt-in option-order averaging fix for position bias.
- [openjev](https://github.com/razorback16/openjev) - Open, Jev-compatible System One decision server on DiffusionGemma.
- [reflex](https://github.com/kshetrajna12/reflex) - Open recreation on Qwen3.5 that prefills the state once and scores every question in parallel from next-token logits, with a WebGPU demo.
- [SemIf](https://github.com/TheoLeeCJ/SemIf-OpenJev) - Runtime-defined semantic decisions from direct option logits. CUDA, MLX, and WebGPU, plus committed benchmarks.
- [SGLang](https://docs.sglang.io/docs/supported-models/decision_models) - Native `/v1/decisions` and `/v1/systemone` endpoints that turn any served generation model into a decision model, no decision-specific training.
- [simple-jev](https://github.com/featherless-ai/simple-jev) - Turns any open model into a classifier / Jev endpoint. From Featherless.
- [StartLux-Prism](https://github.com/StartLuxLabs/StartLux-Prism) - StartLux's GGUF int8/4-bit engine serving its Decision family on `/v1/systemone`, 5.3× faster than vLLM FP8 with bit-identical answers.
- [sys1](https://github.com/alvarobartt/sys1) - Rust self-hosted server for TypeSafe-compatible structured decisions.
- [system-one](https://github.com/sgoedecke/system-one) - Turns any open LLM into a System One classifier via batched single-token choice inference, TypeSafe SDK compatible.
- [vllm-jev](https://github.com/mode-io/vllm-jev) - Mode's native vLLM serving for Jev and decision models, with prefill-only letter-logit scoring inside vLLM rather than an adapter shim.
- [vLLM Structured Decisions](https://docs.vllm.ai/en/latest/models/structured_decisions_models/) - Upstream vLLM serves `/v1/systemone` across several read strategies; probabilities can vary with batch composition unless `VLLM_BATCH_INVARIANT=1`.
- [von](https://github.com/wfzyx/von) - Non-autoregressive local drop-in with sub-15 ms decisions. Archived; its README points new projects to d1-omni-600M.

## Applications

Agents and tools where a System One model picks the action and code runs it.

### Screen & device control

- [Action Decision Models](https://github.com/RAIVNLab/action-decision-models) - Computer-use decision models that learn short-term lookahead to pick among an actor's candidate actions, for test-time scaling and as RL rewards.
- [computer-use-jev](https://github.com/paulsmith/computer-use-jev) - Drives native macOS apps through the Accessibility API; Jev picks the next action and target from a live snapshot and stops when confidence drops.
- [contextgem](https://github.com/shcherbak-ai/contextgem) - Document-extraction framework that added decision-model support, with typed readouts for extraction schemas.
- [JevAgent](https://github.com/taoszhang/JevAgent) - VLM policies with a linear decision head, trained with SFT then RL, that pick game and mobile-GUI actions in one forward pass. Weights CC BY-NC. [Paper](https://arxiv.org/abs/2612.26255)
- [jev-browser](https://github.com/jkudish/jev-browser) - Headless browser agent where Jev picks click, type, select or done and code owns budgets and stop gates. MCP server, CLI or library.
- [jev-browser-use](https://github.com/wy-coliney/jev-browser-use) - Split-brain browser agent: Jev clicks, Codex thinks and verifies.
- [jev-ultrafast](https://github.com/browser-use/jev-ultrafast) - Browser agent where Jev picks an operation and an indexed element in one request; now built into Browser Use as ultrafast mode.
- [momo-code](https://github.com/momozi1996/momo-code) - Self-evolving Pi-based coding agent with five Jev decision gates (tool, tactic, route, diff, promote) running in shadow mode.
- [tiptour-macos](https://github.com/milind-soni/tiptour-macos) - Local macOS computer-use app where Jev picks from locally detected controls and the app executes and validates each action.
- [typesafe-computer-use](https://github.com/awlevin/typesafe-computer-use) - Computer use for about $0.0002 a step: OCR the screen, Jev classifies the next action, code clicks. macOS.

### Domain agents

- [embodied-jev](https://github.com/FBddcz/embodied-jev) - MuJoCo robot decision workbench: MiniCPM-2B or Jev-class APIs pick the next action, with physics previews.
- [jev-chat-jarvis](https://github.com/jev-chat/jev-chat-jarvis) - Chat copilot for Android, Windows, macOS and iOS: Jev judges intent and risk and drafts replies you fill in with one tap. Read-only.
- [jev-drone](https://github.com/RomanSlack/jev-drone) - Camera-only autonomous drone in MuJoCo with Jev in the loop at 2.5 Hz.
- [jev-job-search](https://github.com/qbeka/jev-job-search) - Job-application agent where Jev makes every fixed-answer form decision and nothing is sent unapproved.
- [Jevline](https://github.com/tsale/jevline) - Incident scoping from one confirmed-malicious process: Jev decides, round by round, which linked processes, hosts and accounts join the incident.
- [jev-social](https://github.com/socai-io/jev-social) - Local-first research agent for Instagram, TikTok and LinkedIn: Jev picks each step and a local CLI runs it in your signed-in Chrome.
- [jev-trader](https://github.com/jarrodwatts/jev-trader) - Experimental: one Jev buy/sell decision every Monad block (about 300 ms) on the Kuru MON-USDC book. Dry-run by default.
- [Jev with Foresight](https://arxiv.org/abs/2611.05448) - Driving agent where a language world model predicts where each candidate maneuver leads and Jev compares the foreseen outcomes, not raw coordinates. [Code](https://github.com/ys-qu/jev-ad)
- [laya-coreml](https://github.com/mizorewww/laya-coreml) - Laya typed decisions on Core ML and the Apple Neural Engine, with reproducible speed and energy benchmarks.
- [neo4jev](https://github.com/jexp/neo4jev) - Jev navigates a Neo4j graph by classifying over each node's neighboring relationships.
- [QuantDinger](https://github.com/OpenByteInc/QuantDinger) - Open-source AI trading OS with a fail-open Jev decision gate before live entry orders; exits always bypass AI.
- [RightSize](https://github.com/unionai-oss/model-factory/tree/main/model-factory-resource-tuner) - Union.ai's 1.7B pointer-head decision model and benchmark for sizing Kubernetes pod requests, picking the size with the lowest expected cost.
- [system1-agents](https://github.com/ThinkFlowLab/system1-agents) - Prebuilt agents with a System 1 model (Jev, Laya or Cua-S1) as the brain for browser, computer use, robotics and games, with per-scenario timings.
- [typesafe-assist](https://github.com/JanOstrowka/typesafe-assist) - Home Assistant conversation agent where Jev maps spoken commands onto built-in intents; free-text intents fall back to another agent.
- [typesafe-mario](https://github.com/fhshaik/typesafe-mario) - Jev plays Super Mario Bros. from structured emulator state.

### Context & memory

- [distill](https://github.com/samuelfaj/distill) - Token-saver for agent sessions with a documented Jev routing layer.
- [fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction) - Claude Code plugin that replaces compaction summaries by having Jev score every tool call and result in one request and drop stale ones.
- [invalidate](https://github.com/chopratejas/invalidate) - Invalidation layer for AI memory: every fact gets a lease, and new evidence ends it.
- [memsearch](https://github.com/zilliztech/memsearch) - Zilliz's agent memory layer, with optional Jev reranking and a published Chinese/English reranking evaluation.
- [rizzo-flow](https://github.com/Rizzo-AI-Academy/rizzo-flow) - Open, local take on Jev: typed decisions from an LLM without generating a single token.
- [stuntd](https://github.com/bladedevoff/stuntd) - Local proxy that learns your app's typed LLM decisions and answers them itself with a Laya head. Jev- and OpenAI-compatible.
- [winnow](https://github.com/GhalebDweikat/winnow) - Claude Code hook that splits large tool results into blocks, asks Jev whether each is relevant, and stubs the ones that aren't.

### Routing & supervision
- [agentconnect](https://github.com/agentconnect-md/agentconnect) - Multi-agent collaboration across Slack, Telegram and GitHub, using Jev for agent routing, model selection and support triage.
- [Astra-Ares](https://github.com/miuuyy/Astra-Ares) - Experimental patched Codex CLI where Jev judges each step and turns GPT-6's thinking effort up or down mid-task.
- [BLIP-Live-Jev](https://github.com/SalesforceAIResearch/BLIPLiveJev) - Salesforce's controller that decides when a streaming-video assistant should speak, leaving the answer to another model. Weights CC BY-NC.
- [decision-cascade](https://github.com/slavabars/decision-cascade) - Local decision engine with a cheap-to-strong cascade, ECE/Brier calibration tracking, SystemOne-protocol interop, pre-trained head packs and an MCP server.
- [FluidInference/FluidUse](https://github.com/FluidInference/FluidUse) - Local computer use on Apple Silicon: Laya for on-device typed decisions and CUA-S1-FORMS for form filling via the macOS Accessibility API.
- [Foreman](https://github.com/thruwire/foreman) - Jev as a fast supervisor over slower coding agents, judging whether work is complete, requirements met, tests sufficient, or a human needed.
- [hermes-jev-skills](https://github.com/kerpopule/hermes-jev-skills) - Jev skill suite for Hermes, Claude Code and Codex: model routing, memory, compaction, skill selection, computer and browser use.
- [JevAgentHarness](https://github.com/JevAgentHarness/JevAgentHarness) - AgentDecisionBench authors' proxy routing each coding-agent step to a fast or strong model; within 3 points of success at 28–64% less spend on 74 Terminal-Bench 2.0 tasks.
- [jev-codex-router](https://github.com/0xNatoshi/jev-codex-router) - Per-turn model and reasoning-effort routing for Codex, driven by Jev. Archived.
- [JevRouter](https://github.com/BillionsBobby/JevRouter) - Jev-powered router across models, tools, and subagents.
- [jev-router](https://github.com/dominicrico/jev-router) - Claude Code plugin where Jev picks Haiku, Sonnet or Opus and reasoning effort per prompt, step and subagent, with effort caps.
- [jev-seo](https://github.com/AgriciDaniel/jev-seo) - Live SEO audit from one homepage URL, judged by Jev, with PDF, XLSX or Markdown reports.
- [kadi](https://github.com/zencefilefendi/kadi) - Small local judge in front of a frontier model that answers routine decisions under a distribution-free disagreement bound and escalates the rest.
- [mu](https://github.com/qybaihe/mu) - Hands 40 kinds of yes/no calls inside the pi coding agent to a small model, cutting wasted tokens and approvals.
- [pi-jev](https://github.com/TheoOliveira/pi-jev) - Pi coding-agent extension for semantic tool and skill routing, typed evaluations, optional auto-approval and a post-run `jev-gate` CLI.
- [shapeshift](https://github.com/anishfn/shapeshift) - One text box that morphs into the right UI as you type, with Jev classifying intent online and a keyword fallback offline.
- [vLLM Semantic Router](https://github.com/vllm-project/semantic-router) - Programmable decision layer that routes requests across models, enforces safety checks and picks reasoning effort, using the Vela decision models.

### Review & verification

- [AgentDoG-Jev](https://huggingface.co/AI45Research/AgentDoG-Jev-Qwen3.5-4B) - Shanghai AI Lab's single-pass safety guards (0.8B–8B) that judge whole agent trajectories.
- [Canny](https://github.com/qkal/Canny) - Stops coding agents from claiming done without evidence: deterministic hooks decide what needs checking, Jev judges the result.
- [Gavel-1](https://huggingface.co/collections/grafanalabs/gavel-1) - Grafana Labs' decision models that grade a whole agent session as fail, partial or pass; the 5B and 2B are open, the 27B is Grafana Cloud only.
- [guardrails-md](https://github.com/berget-ai/guardrails-md) - OpenCode plugin where a System One model judges every bash command before it runs against destructive, credential and guardrails.md rules.
- [jev-review](https://github.com/devagrawal09/jev-review) - Staged code-review workflow with a local dashboard, using Jev to score and sort findings before a human opens the queue.
- [onlyread](https://github.com/onlyreadai/onlyread) - Chrome extension that makes AI browser agents read-only, using a decision model to refuse send, post, edit and delete actions. AGPL-3.0.
- [perch](https://github.com/lakeday-org/perch) - Semantic code and security scanner with plain-English rules judged by decision models, via hosted Perch Cloud or your own endpoint.
- [sedum](https://github.com/sedum-dev/sedum) - Plain-English Playwright tests where Jev only picks targets and actions and judges claims, while code owns every action and verdict.
- [snifftest](https://github.com/DanRWilloughby/snifftest) - Prose linter that sniffs out AI writing tells: zero-dependency countable rules plus one judgment model.

### Search & data

- [blink](https://github.com/ellipsis-dev/blink) - Codebase search powered by Jev decisions: typed questions find where a task lives in a repo.
- [docjev](https://github.com/jerryjliu/docjev) - Fast document classifier and PDF splitter: Jev assigns each page a category from plain-English rules and finds document boundaries.
- [Jevbox](https://github.com/extend-hq/jevbox) - Extend's self-hosted document library whose search is a decision-model beam search through folders, documents and sections.
- [jevcrawl](https://github.com/RayenMlayeh/jevcrawl) - MCP server and CLI that crawls sites for agents, finding the answer page 2× more often than Crawl4AI at 1/10 the cost of Claude crawling.
- [jev-curate](https://github.com/AkashPriyadarshii/jev-curate) - Dataset sifter for synthetic and pretraining corpora: a Rust streaming core sends Jev keep/drop decisions over Parquet rows.
- [jevfetch](https://github.com/a2sys-ai/jevfetch) - Web-reading tool for LLM agents that returns only the verbatim page parts relevant to a question.
- [jevframe](https://github.com/ktaletsk/jevframe) - Semantic AI for Pandas and Polars: classify and score DataFrame rows with natural-language questions and full probabilities.
- [jevgrep](https://github.com/dzhng/jevgrep) - Codebase search for coding agents: Jev judges folders, files and declarations and returns verbatim excerpts. Matched baseline 8/10 on a ten-task SWE-bench at ~30% lower cost.
- [jev-search](https://github.com/superagents-lab/jev-search) - Web search pipeline where Jev handles source selection, query understanding, and relevance ranking.
- [jev-tree](https://github.com/reachjalil/jev-tree) - Recursive Jev choice over a taxonomy: selects from more than 255 options without hitting the choice cap.
- [jev-voice-browser](https://github.com/moritzkremb/jev-voice-browser) - Voice-driven browser where Jev decides intent and target per spoken word and Playwright acts.
- [jgrep](https://github.com/keltokhy/jgrep) - Grep where the pattern is a description: filters lines by meaning for about a thousandth of a cent each.
- [killmyidea](https://github.com/monteduro/killmyidea) - Startup-idea judge: Jev decides whether to kill it, fix it or ship it.
- [pg-jev](https://github.com/realZachi/pg-jev) - PostgreSQL extension (on PGXN) where `jev(rows, 'plain-language condition')` filters, ranks and classifies rows, batching 20 rows per request.
- [skimmer](https://github.com/dorkitude/skimmer) - Go CLI that skims pages, files and lists with Jev and keeps only what serves the goal.
- [Truffler](https://github.com/kieranklaassen/truffler) - Rails intent search that stores Jev answers to declared typed questions as named embedding dimensions and ranks records in one SQL query.
- [vexjoy-agent](https://github.com/notque/vexjoy-agent) - `/do` routes plain-English requests via Jev and gates work with reviews, tests and a learning loop.

### Train & adapt

- [dspy-side-questions](https://github.com/cmpnd-ai/dspy-side-questions) - DSPy optimizer that learns extra yes/no side questions for a decision-model call; reports up to +49 points at about twice the cost.
- [Jeff (jeffhub)](https://github.com/firelex/jeff) - Library of decision functions: one open 0.8B base with a LoRA adapter per narrow question, with calibrated confidence and abstention.
- [jev-align](https://github.com/sutro-sh/jev-align) - Sutro's tool for building calibrated AI functions from human feedback, optimizing Jev judgments with GEPA.
- [Jevstiller](https://github.com/tomerglick57/Jevstiller) - Proxy that distills a repeated Jev call into a small local model, answers locally once agreement is verified, and keeps auditing a random slice.
- [jimothy](https://github.com/AndrewPrifer/jimothy) - Turns Jev usage into small local classifiers: `--teacher typesafe-ai/jev` labels the data, then a MiniLM model runs it in Node or the browser.
- [ms-swift](https://github.com/modelscope/ms-swift/blob/main/docs/source_en/BestPractices/Decision.md) - ModelScope's training framework, with a `decision` task type for nine model families, proper-scoring-rule losses and automatic temperature calibration.
- [System One Studio](https://layastudio.biplovgautam.com.np/) - Open-source local fine-tuning app (MLX on Mac, PyTorch on NVIDIA, AMD or CPU) that scores the fine-tune against the base before publishing.
- [tasksource-jev-typed-decisions](https://huggingface.co/datasets/tasksource/tasksource-jev-typed-decisions) - Typed-decision training corpus converted from hundreds of tasksource tasks, with a license field on every row.
- [Unsloth](https://unsloth.ai/docs/basics/train-your-own-decision-model-with-unsloth) - Unsloth's guide to attaching a decision head to Qwen, Gemma or Llama bases with 4-bit LoRA, or further tuning Laya and Clef.
- [Zils](https://github.com/ooo-hq/zils-agent-skills) - Hosted fine-tuning for decision models via a Claude Code and Cursor plugin that finds decision calls in a repo and runs a LoRA job under a cost limit you approve.

### Apps & utilities
- [ai-cli](https://github.com/vercel-labs/ai-cli) - Vercel Labs terminal client whose `decide` command sends a state and typed questions to `typesafe-ai/jev` on AI Gateway.
- [Bud Decision Studio](https://github.com/BudEcosystem/Bud-Decision-Studio) - Bud Ecosystem's desktop app that checks your hardware, pulls Jev-like models and serves them locally.
- [classifier.dev](https://github.com/mrmps/classifier-dev) - Zero-shot text classification as a URL (`classifier.dev/spam,not+spam/your+text`) that returns a label with calibrated confidence, no key needed.
- [git-ontology-agent](https://github.com/gogoymh/git-ontology-agent) - Makes every agent request a git branch; an ontology decides what to redo or merge, with decision models as judges.
- [jevdo](https://github.com/yinhong-zhou/jevdo) - "Just Jev it": a Jev-first agent loop with reusable actions for DeepSeek Harness.
- [jev-highlight-cutter](https://github.com/gnipbao/jev-highlight-cutter) - Local FFmpeg video highlight cutting with Jev scoring and traceable clip selection.
- [jeview](https://github.com/andududu/jeview) - Local visualizer for Jev: a live view of every call your code makes.
- [jevmail](https://github.com/fazlerocks/jevmail) - Open-source, read-only local Gmail triage into needs-reply, updates, promos and spam, at about 3 cents per 1,000 emails.
- [jev-pokemon](https://github.com/christianmat/jev-pokemon) - Jev plays Pokémon Red, and beat it in 37h40m.
- [jev-tools](https://github.com/NomenAK/jev-tools) - Six evidence-oriented tools for pi and omp coding agents, Jev-API-compatible.
- [json-render](https://github.com/vercel-labs/json-render) - Vercel Labs generative-UI framework with an experimental mode where Jev picks components from your catalog instead of a model writing markup.
- [karpo-browser](https://github.com/machinepulse-ai/karpo-browser) - Karpo's browser for AI agents: a System 1 decision model does the page steps while your agent plans, reads and answers.
- [opencode-decisions](https://github.com/atvari-eu/opencode-decisions) - OpenCode plugin that runs decision models inside OpenCode sessions.
- [os1-her](https://github.com/nickvasilescu/os1-her) - Her-inspired, voice-first personal operating system on the Hermes agent framework, with Jev as the judgment layer.
- [pi-durable-news-agent](https://github.com/disler/pi-durable-news-agent) - Durable news agent on a cron tick where Jev ranks every story as Hype, Facts or Signal. Runs on a Mac mini.
- [semdecide](https://github.com/sharziki/semdecide) - Jev calls as Unix-pipeline predicates: routing, scoring, and JSONL filtering with stable exit codes, plus an agent-safety guard recipe.
- [unclutter](https://github.com/kitze/unclutter) - Browser extension that removes page clutter: Jev scores elements against reusable rules, the extension hides the junk.
- [yapsketch](https://github.com/farouqaldori/yapsketch) - Talk-and-point bug reporting in Swift: Jev matches what you said to what you pointed at and picks the screenshot, for pasting into Claude Code or Cursor.

## SDKs & Adapters

### Official

- [@ai-sdk/typesafe-ai](https://ai-sdk.dev/providers/ai-sdk-providers/typesafe-ai) - Official Vercel AI SDK provider for `experimental_decide` over Choice, Score and Boolean, plus `box` image grounding on Jev 1.14.
- [skills](https://github.com/typesafe-ai/skills) - Official agent skill for designing System One workflows from Claude Code, Codex, and other skill-compatible agents.
- [typesafe-sdk-js](https://github.com/typesafe-ai/typesafe-sdk-js) - Official TypeScript / JavaScript client.
- [typesafe-sdk-python](https://github.com/typesafe-ai/typesafe-sdk-python) - Official synchronous and asynchronous Python client.

### Community clients

- [Community SDKs](https://systemonemodels.org/examples/tools/) - Unofficial Go, Rust, Ruby, PHP, .NET, Elixir and Swift clients. Check the last commit before depending on one.
- [llm-openai-decisions](https://github.com/simonw/llm-openai-decisions) - Simon Willison's `llm` plugin for the OpenAI Decisions API: evaluate text and images with predicates, choices, and scores.
- [llm-typesafe](https://github.com/simonw/llm-typesafe) - Simon Willison's `llm` plugin for Jev and other TypeSafe models.
- [qualm](https://github.com/qddegtya/qualm) - TypeScript wrapper where every decision needs a required `unsure` branch, so ignoring uncertainty is a compile error.
- [Switch](https://github.com/osolmaz/switch) - TypeScript framework for finite-choice agents: your code defines state and legal transitions, a decision model picks among them, with traces and replay.
- [system-one-foundation-models](https://github.com/peterfriese/system-one-foundation-models) - Swift 6 bridge putting Laya (on-device or self-hosted), Clef, OpenAI Decisions and Jev behind Apple's Foundation Models interface.

### Frameworks & integrations

- [AnyDecisionModel](https://github.com/mattt/AnyDecisionModel) - Swift package with one typed-decision API over local MLX, Core AI and llama.cpp models or the Jev API.
- [dbt-decisions](https://github.com/dbt-labs/dbt-decisions) - Official dbt Labs package for running System One decisions inside SQL.
- [decisions (R)](https://cran.r-project.org/web/packages/decisions/index.html) - R package that sends texts and images to TypeSafe, OpenAI, OpenRouter, Microsoft Foundry or any SystemOne-format server, one tidymodels-style row per input.
- [DSPy](https://dspy.ai/current/tutorials/jev_decisions/) - Choice, Noul and Score as experimental DSPy output types, plus ReAnchor, an optimizer that fits their thresholds and weights to the program's metric.
- [Effect DecisionModel](https://effect.website/docs/v4/api/effect/ai/DecisionModel) - Provider-neutral typed decisions for Effect, with an explicit `Unanswered` channel instead of failing the whole call. Marked unstable.
- [eve](https://github.com/vercel/eve) - Vercel's open agent framework, where Jev is the default model behind `decide`, `auto` model selection and tool-approval policies.
- [feelings](https://github.com/obie/feelings) - Ruby probabilistic conditionals: an `if` that asks any decision model a typed question, ported from the Probably language's `feels`.
- [hono-jev-router](https://github.com/yusukebe/hono-jev-router) - Semantic HTTP routing middleware for Hono: route requests by meaning, from Hono's creator.
- [iamaamir/system-one](https://github.com/iamaamir/system-one) - Provider-neutral TypeScript and Pi runtime: write a `choice` / `noul` / `score` decision once, run it on Jev, Reflex or any `/v1/systemone` endpoint.
- [jevcore](https://github.com/PerryLink/jevcore) - Offline-by-default, egress-disclosed adapter giving agents in MCP hosts or plain Node only Jev's typed `noul` / `choice` / `score` surface.
- [jev-layer](https://github.com/typakon4/jev-layer) - Portable System-1 decision layer for agent harnesses (Hermes, OMP, Codex, MCP): Jev recommends, the host checks permissions and executes.
- [jev-mcp](https://github.com/jkudish/jev-mcp) - MCP server of Jev judgment tools: verify, screen, find, rerank, classify, decide, compare, extract, review, and gate.
- [LangChain](https://docs.langchain.com/oss/python/integrations/providers/typesafe) - Official `langchain-typesafe` package exposing decisions as a Runnable, plus beta agent middleware for per-turn model routing and risk-gated tool calls.
- [laya-mlx](https://github.com/mizorewww/laya-mlx) - Native MLX runtime for Laya on Apple Silicon, no GPU server needed.
- [LiteLLM](https://docs.litellm.ai/docs/decisions) - Gateway serving `/v1/decisions` and `/v1/systemone` over one provider list, so keys, budgets, spend tracking and fallbacks apply to decisions.
- [llama-index-jev](https://github.com/wiktorb2004/llama-index-jev) - LlamaIndex reranker and selectors backed by Jev across TypeSafe, OpenRouter, Vercel and Cloudflare, with published BEIR deltas.
- [n8n-nodes-typesafe-ai](https://github.com/typesafe-ai/n8n-nodes-typesafe-ai) - TypeSafe's official n8n nodes: Evaluate adds typed answers to items, Route does choice/noul/score routing with confidence fallback.
- [NoulXP](https://pypi.org/project/noulxp/) - Open packaging standard for System One models: a `systemone.yaml` manifest lets any compatible engine serve a model over HTTP or MCP.
- [OpenInference decision spans](https://github.com/Arize-ai/openinference/blob/main/spec/spans/decision.md) - Arize's OpenTelemetry conventions for tracing decision-model calls in a `decision.*` namespace apart from `llm.*`.
- [Pydantic AI](https://pydantic.dev/docs/ai/models/decision/) - `TypeSafeModel` turns an agent's typed output fields into noul, choice or score questions, with a generative fallback for steps that need writing.
- [receptron/laya](https://github.com/receptron/laya) - Run Laya from Node.js / TypeScript via ONNX Runtime; the ~1.7 GB weights download from Hugging Face on first use.
- [Spring AI DecisionModel](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/models/openai/decision.html) - Java decision abstraction (pre-release) over OpenAI Decisions, local Ollama and any `/v1/systemone` server, wired into RAG reranking and guardrails.
- [system-one-adapter-python](https://github.com/typesafe-ai/system-one-adapter-python) - Drop-in `TypeSafeClient` replacement backed by OpenAI or Anthropic, for comparing Jev against an LLM on the same questions.
- [system-one-connector](https://github.com/itsmostafa/system-one-connector) - Go MCP connector (formerly typesafe-mcp) that gives Claude Code, Codex and other agents access to Jev, d1, CLM, Laya and other decision models.
- [Transformers](https://github.com/huggingface/transformers/releases/tag/v5.23.0) - Version 5.23.0 adds `AutoModelForDecision` and a `decision` pipeline that load the decision heads shipped with open models. Experimental.
- [typesafeai-dotnet-sdk](https://github.com/saibimajdi/typesafeai-dotnet-sdk) - Community .NET SDK for noul / choice / score.
- [@typia/jev](https://github.com/samchon/typia/tree/master/packages/jev) - Turns TypeScript types into Jev questions at compile time and decodes the answers back.

## Baselines

Cheaper classifiers for comparison, without Jev's request shape. A decision model earns its cost only by beating them on probabilities, latency or cost.

- [EvalScope](https://evalscope.readthedocs.io/en/latest/best_practice/decision_evaluation.html) - ModelScope's eval framework, grading any System One endpoint on its OpenDecisions mirror with per-kind accuracy, calibration metrics and a load-test mode.
- [fastText](https://github.com/facebookresearch/fastText) - Classic non-generative text classification library. Archived in 2024.
- [GLiClass](https://github.com/knowledgator/gliclass) - Zero-shot classifier over labels given at inference time, in one forward pass. The closest non-LLM baseline for dynamic-choice workloads.
- [GLiNER](https://github.com/urchade/GLiNER) - Lightweight zero-shot structured extraction: you name the entity types at inference time.
- [GLiNER2](https://github.com/fastino-ai/GLiNER2) - Fastino's successor to GLiNER: one schema-conditioned encoder for classification, extraction and relations in one pass.
- [jeffy](https://github.com/nicobrenner/jeffy) - 68 pretrained logistic-regression classifiers that run and retrain on CPU, from banking77 intents to Doom and poker game-state deciders.
- [ModernBERT](https://github.com/AnswerDotAI/ModernBERT) - Modernized BERT encoder under most fast classifiers, including Laya's English checkpoint.
- [Outlines](https://github.com/dottxt-ai/outlines) - Constrained generation that compiles schemas, regexes and grammars into token masks. The control condition any decision-model comparison should include.
- [RouteLLM](https://github.com/lm-sys/RouteLLM) - Trains and serves routers that pick which LLM should handle a query by cost and expected quality, rather than answering it. Unmaintained since 2024.
- [semantic-router](https://github.com/aurelio-labs/semantic-router) - Embedding-space route layer for LLMs and agents. Chooses a path from utterance similarity without a generative call.
- [SetFit](https://github.com/huggingface/setfit) - Prompt-free few-shot text classification on Sentence Transformers. Strong when labels are fixed at train time.
- [XGrammar](https://github.com/mlc-ai/xgrammar) - Grammar engine behind vLLM, SGLang, TensorRT-LLM and MLC that masks tokens to JSON schemas, regexes and CFGs. Still marked beta.

## Evaluation

Boards and suites to compare on, the datasets inside them, and probes of known failure modes.

### Leaderboards & indexes

- [AgentDecisionBench](https://arxiv.org/abs/2610.21412) - Measures decision models from isolated questions up to running an agent; the top isolated-question model solved only 69.5% of agent tasks. Ships a [harness](https://github.com/JevAgentHarness/JevAgentHarness).
- [AIM System One Index](https://aimultiple.com/system-one) - AIMultiple's independent board of classification, bias and browser-automation tasks with per-decision latency and cost, covering carriers other boards miss.
- [Artificial Analysis Decision Index](https://artificialanalysis.ai/evaluations/artificial-analysis-decision-index) - Six weighted evals combined into a Decision Score (accuracy minus Brier) plus an invariance metric, with cost and latency as separate axes.
- [AS1Bench](https://arxiv.org/abs/2612.22634) - Tencent's 15,696 agent-lifecycle decisions (skill choice, memory, verification, safety) across 18 models; items from real agent trajectories score lower. [Data](https://huggingface.co/datasets/tencent/AS1Bench)
- [AudioJevBench](https://benchmarkheaven.com/audio-jev-bench) - Audio decision suite (intent, escalation, command safety, sentiment, urgency, speaker verification, sound events), mostly sealed items.
- [Cyber-Jev-Bench](https://github.com/inclusionAI/cyber-jev-bench) - Ant Group's text and vision leaderboards for cybersecurity decisions, from alert triage to agent tool permissions. Test items are private.
- [DecisionBench](https://huggingface.co/datasets/akhilaaa3/decision-bench) - Two 80-scenario tiers, rules-based (medium) and judgment-call (hard), with a cost-per-decision axis. What Jev-Omni reports on.
- [Decision-Bench / Argo-Bench](https://github.com/TextQLLabs/Decision-Bench) - TextQL's benchmark (unrelated to the dataset above) where frontier LLM agents take typed actions on a simulated 235-table warehouse, graded by their consequences.
- [DecisionBench (delegation)](https://arxiv.org/abs/2605.19099) - Measures emergent delegation in long-horizon agent workflows (delegation rate, routing fidelity, vendor self-preference) against a perfect-delegation ceiling 15–31 points above measured.
- [DecisionBench (Hanno Labs)](https://github.com/Hanno-Labs/decision-bench) - Archived benchmark of document-grounded typed decisions scored on accuracy, ECE, NLL and coverage, with separate applied and reasoning tracks.
- [DecisionPivot](https://github.com/StartLuxLabs/DecisionPivot) - StartLux's benchmark of item groups differing in one decisive detail, scored on pair accuracy, confident errors and calibration. First-party, with training-data overlaps removed.
- [DecisionRobust](https://arxiv.org/abs/2610.19118) - 1,058 curated text, image and injection attacks; finds resistance to perturbation does not imply resistance to injection.
- [evals.typesafe.ai](https://evals.typesafe.ai) - TypeSafe's workflow evals: four production-shaped workflows scored against frontier LLM reference probabilities.
- [Evaluating and Benchmarking the System One Model Jev](https://arxiv.org/abs/2609.37647) - Independent academic harness running Jev 1.13 zero-shot on 37 datasets against open LLMs, plus sequential-decision and memorization probes, with all raw responses released.
- [fast-decisions](https://huggingface.co/datasets/fastino/fast-decisions) - Fastino's held-out suite of 17 operational domains scoring Jev, SemIf, Laya and GLiFormer on the same inputs. First-party to GLiNER2.5-Decide.
- [ForecastBench](https://forecastbench.org/) - Probabilistic forecasts of real future events, scored with difficulty-adjusted Brier as outcomes resolve.
- [Image JevBench](https://benchmarkheaven.com/image-jev-bench) - Held-out image-decision suite with mostly sealed items, frozen hashes and contamination tracking.
- [InstinctBench](https://github.com/naturalintell/instinctbench) - Finance, legal, healthcare and other professional decisions built from public records, comparing one-step and reasoning models. No expert panel has reviewed the items, and one decision type is non-commercial.
- [JevAdvBench](https://arxiv.org/abs/2609.31142) - Adversarial benchmark for the class: black-box attacks flip 46.3% of Jev's correct decisions and 34.0–51.7% on eight open models.
- [JEVal](https://arxiv.org/abs/2610.03935) - Bilingual suite of 11,257 instances over 36 datasets plus multi-turn episodes; finds decision models overstate probabilities and lose episode success as errors accumulate.
- [jevals](https://github.com/openlayer-ai/jevals) - Openlayer's agent evals and guardrails as Jev decisions, one request per trace, runnable locally on Kev or Laya.
- [JevBench](https://benchmarkheaven.com/jev-models) - Benchmark Heaven's (not TypeSafe's) decision-model leaderboard: 1,500 typed decisions per system scored on intelligence, calibration, speed and cost, with open-weights and API boards.
- [JevBench (coherence)](https://github.com/JevBench/jevbench) - Separate project sharing the name: metamorphic tests of whether typed probabilities stay coherent when a question is transformed. Coherence is not accuracy.
- [Jev Decision Index](https://huggingface.co/spaces/multimodalart/jev-decision-index) - Community index ranking Jev reproductions on private tests only, with a 37-benchmark public panel in five areas and fixed-hardware latency shown alongside.
- [Jev-ToM](https://arxiv.org/abs/2610.18610) - Theory-of-Mind suite of 11,117 questions from nine ToM benchmarks, comparing five typed decision models against seven generative baselines.
- [LLMRouterBench](https://arxiv.org/abs/2601.07206) - ACL 2026 Findings routing benchmark: 21 datasets, 33 models and 10 routing algorithms in one framework with cost curves and latency. [Code](https://github.com/ynulihao/LLMRouterBench).
- [LocalLLaMA/typed-decisions](https://huggingface.co/datasets/LocalLLaMA/typed-decisions) - Community typed-decision suites (customer service, invoices, security incidents, agent traces) that open implementations report against.
- [LocalLLaMA/typed-extraction](https://huggingface.co/datasets/LocalLLaMA/typed-extraction) - Benchmark for the System One extraction request shape that scores hallucinated fields, misses and `p_null` AUROC.
- [MMDM](https://arxiv.org/abs/2611.14309) - 5,448 fresh questions across 16 categories with 2 to 1,024 options; no model exceeds 36.81% on hard multi-select.
- [OpenDecisions](https://arxiv.org/abs/2610.17205) - 2,352-question set mirroring JevBench's task mix, released with a paper where untrained Gemma 4 31B read through its logits scores 79.6 to Jev's 80.1.
- [PWS-Decisions](https://github.com/parallel-web/pws-decisions-benchmark) - Parallel's 300 closed-ended questions that need current or niche live-web facts, scored by exact match. First-party, and it measures web grounding rather than decision skill.
- [RollerCoasterTycoonBench](https://www.vals.ai/blogs/building-rctbench) - Vals AI's benchmark where decision models run a 96-week OpenRCT2 park by acting on their top option, with every decision step browsable.
- [RouterBench](https://github.com/withmartian/routerbench) - Martian × UC Berkeley's 405K+ precomputed outcomes from 11 LLMs across 8 datasets, so routers train and compare without live queries.
- [RouterEval](https://arxiv.org/abs/2503.10657) - EMNLP 2025 Findings routing benchmark (200M+ records, 8,500+ LLMs); finds a capable router improves as the candidate pool grows. [Code](https://github.com/MilkThink-Lab/RouterEval).
- [s1kit](https://github.com/Eliot5566/s1kit) - Runs your labelled YAML cases against any `/v1/systemone` server, picks confidence cutoffs for a target precision, and fails CI when accuracy drops.
- [S1MB](https://huggingface.co/blog/hotchpotch/system-one-mosaic-benchmark) - System One Mosaic Benchmark from bekko's author: decisions built from public NLP datasets under one Borda-count leaderboard.
- [SO-Arena](https://arxiv.org/abs/2611.15777) - Separates capability from reliability (stability under option changes, recognizing no valid option); the best System One model ranks only seventh in reliability. [Code](https://github.com/holdrain/SO-Arena)
- [sysone-bench](https://github.com/instax-dutta/sysone-bench) - Head-to-head of System One models: Laya vs Jev on byte-identical inputs.
- [System1-Arena](https://arxiv.org/abs/2610.21244) - 92,125 typed questions plus 138 closed-loop environments; top System-1 models match fast closed LLMs on single decisions, while large open LLMs win multi-step loops.
- [System One Bench](https://github.com/alilibx/system-one-bench) - Runnable suite with frozen, hash-checked datasets in English, French and Arabic, scoring accuracy, calibration, cost and latency with local timing kept apart from API runs.
- [TypedBench](https://arxiv.org/abs/2610.11392) - Academic benchmark from DFKI, RPTU, Imperial and Mila; finds the hosted model wording-sensitive and underconfident enough that trusting its probabilities can cost more than the top answer.
- [XDecideBench](https://arxiv.org/abs/2611.01370) - Nine suites across 122 languages under one scoring contract; the English-best model loses significantly in a quarter of suite-language cells.

### Component datasets

- [Amazon ESCI](https://github.com/amazon-science/esci-data) - Shopping-query relevance classification (exact / substitute / complement / irrelevant) at Amazon scale. A Jev Decision Index component.
- [API-Bank](https://github.com/AlibabaResearch/DAMO-ConvAI/tree/main/api-bank) - Alibaba's tool-use benchmark for whether a model picks the right API call. A Jev Decision Index component.
- [ARC](https://allenai.org/data/arc) - AI2's grade-school science MCQs in Easy and Challenge splits. Used in Jev vs Luna Decisions comparisons.
- [Banking77](https://github.com/PolyAI-LDN/task-specific-datasets) - 77 fine-grained banking intents over 13k queries. CC BY 4.0.
- [BFCL](https://gorilla.cs.berkeley.edu/leaderboard) - Berkeley Function Calling Leaderboard, the standard for tool-call accuracy. A Jev Decision Index component.
- [BRIGHT](https://arxiv.org/abs/2407.12883) - Reasoning-intensive retrieval benchmark scored by nDCG. The Jev Decision Index's reranking component.
- [CLINC150 / OOS-Eval](https://github.com/clinc/oos-eval) - 150 in-scope intents plus explicit out-of-scope examples. Useful for routing, abstention, and confidence-threshold tests. CC BY 3.0.
- [GPQA](https://github.com/idavidrein/gpqa) - Graduate-level, Google-proof MCQs; the Diamond subset is the hard tier. Used in Jev vs Luna Decisions comparisons.
- [GSM8K](https://github.com/openai/grade-school-math) - Grade-school math word problems, repurposed as 4- and 10-option MCQs in the Jev vs Luna comparison.
- [HellaSwag](https://rowanzellers.com/hellaswag) - Commonsense sentence-completion MCQs. Used in Jev vs Luna Decisions comparisons.
- [MASSIVE](https://github.com/alexa/massive) - Multilingual intent-and-slot dataset (about 1M utterances, 52 languages). CC BY 4.0.
- [MMLU](https://github.com/hendrycks/test) - The standard 57-subject multitask MCQ benchmark. Used in Jev vs Luna Decisions comparisons.
- [MMLU-Pro](https://github.com/TIGER-AI-Lab/MMLU-Pro) - Harder MMLU successor with 10-option questions. Used in Jev vs Luna Decisions comparisons.
- [MuSR](https://github.com/Zayne-sprague/MuSR) - Multistep soft-reasoning MCQs (murder mysteries, object placements, team allocation). Used in Jev vs Luna Decisions comparisons.
- [PhishNChips](https://huggingface.co/datasets/AreLit/PhishNChips) - 2,000-email phishing benchmark plus a grid showing how system-prompt config swings detection. A Jev Decision Index component.
- [safeagents-judge-bench](https://huggingface.co/datasets/harness-hub/safeagents-judge-bench) - Real coding-agent tool calls to allow or block, labeled mostly by a panel of models.
- [SWE-Decision](https://huggingface.co/datasets/uchicagobooth/SWE-Decision) - Chicago Booth's training dataset of program-testing and model-routing decisions, with probability labels as well as outcomes.
- [ToolRet](https://github.com/mangopy/tool-retrieval-benchmark) - ACL 2025 tool-retrieval benchmark: 7.6k tasks over a 43k-tool corpus, scored by nDCG@10. A Jev Decision Index component.
- [When2Call](https://aclanthology.org/2025.naacl-long.174/) - Evaluates when to call a tool, ask a follow-up, or admit the tools can't answer. A Jev Decision Index component.
- [WinoGrande](https://github.com/allenai/winogrande) - Pronoun-resolution commonsense MCQs, adversarially filtered. Used in Jev vs Luna Decisions comparisons.

### Probes & studies

- [Arize decision-model benchmark](https://arize.com/blog/decision-model-benchmark/) - Eight decision models on hallucination detection, evaluator suites and routing; negated phrasing collapses ROC AUC for several (Liquid d1 0.92→0.17).
- [Benchmarking hosted and local System One models on regulated and sensitive text](https://arxiv.org/abs/2612.22646) - Across 27,740 tax, contract and pharmacovigilance items, two open 27B models match Jev's AUROC, while Jev alone flips labels on 1% of repeat requests. [Code](https://github.com/shaman-narayanasamy/system-one-eval)
- [Calibrated Decisions at Scale](https://arxiv.org/abs/2609.24052) - 27 Jev questions coded 195,857 police crash narratives, audited against 2,416 blinded human judgments.
- [Can Decision Models Replace LLMs in Real-World Contact Center Classification and Judging Tasks?](https://arxiv.org/abs/2611.22949) - Many decision models match frontier LLMs on contact-center classification, but most rarely choose the no-answer option.
- [Decision Models as Policy Gates for Coding Agents](https://arxiv.org/abs/2611.02155) - Writing each rule with examples and counterexamples helps decision models catch more risky tool calls, usually with fewer false alarms.
- [Decision Models as Rerankers](https://arxiv.org/abs/2611.35121) - 19 decision models against nine commercial rerankers on 35 test sets; the best match top rerankers at 20–45% of the cost.
- [Escalate or Close](https://arxiv.org/abs/2611.08229) - In two-tier web-attack triage, Jev and Clef escalate at least 97.6% of every held-out attack family but also 37% of benign look-alikes.
- [Frontier quality at 1% of the cost](https://airbnb.tech/ai-ml/frontier-quality-at-1-of-the-cost-a-production-benchmark-of-llm-classifiers/) - Airbnb's production classifier benchmark: Jev is the most accurate off-the-shelf model under 100 ms, but a fine-tuned Gemma4-E2B on logprobs beats everything tested.
- [Glance](https://github.com/yoheinakajima/glance) - Reads yes/no, pick-one and rating answers from a frozen open VLM's logits, with preregistered comparisons against hosted models on fresh photos.
- [GongCue](https://www.gong.io/blog/gongcue-fast-decision-model-sales-conversations) - Gong's internal 9B decision model for sales calls, compared on real production questions against its LLM pipeline, Jev, d3 and pplx-decider. Weights not released.
- [gwskills](https://arxiv.org/abs/2612.10543) - A Jev router asking one yes/no question per skill restores skill loading that a large library breaks, from 8% to 96% of sessions on SkillsBench.
- [Human-Readable Values Improve Hallucination Detection by Decision Models](https://arxiv.org/abs/2612.46346) - Writing dates, times and amounts in plain form helps decision models catch replies that a tool result doesn't support. [Code](https://github.com/kofoworola/jev-format-study)
- [Janus](https://github.com/FirasSX914/Janus) - Measures a confidence threshold on your labeled data, then routes Jev vs a larger model. Ships no default: on Banking77 routing wins; on Web of Science it says do not route.
- [Jev and the return of the zero-shot classifier](https://www.glean.com/blog/jev-zero-shot-classifier) - Glean tests Jev against its production LLM baselines: much better expert routing and faster, but a weak reranker that ties most candidates.
- [jev-behavior-study](https://github.com/RINNECODER/jev-behavior-study) - Independent probe of Jev 1.13.0's option-order bias, lost-in-the-middle facts, and wrong actions from correct prerequisites, with raw payloads.
- [jev-benchmarks](https://github.com/AbdelStark/jev-benchmarks) - Independent calibration, selective-risk, and latency measurements of Jev against GLiNER and other baselines.
- [jev-multilingual-benchmark](https://github.com/webmaster-ramos/jev-multilingual-benchmark) - Jev 1.13.0 vs chat, guard and decision models in 25 languages; a bare swear word in a name field is caught 21/27 times in English, Spanish, Russian, Japanese and Chinese, 15/80 in the rest.
- [jev-ood-calibration](https://github.com/scienthoon/jev-ood-calibration) - Independent calibration test on tasks Jev cannot have seen: 900 rule-generated tickets plus public benchmarks, with ECE noise floors and a temperature refit.
- [jev-phishing-bench](https://github.com/anisselbd/jev-phishing-bench) - Jev vs Claude Haiku 4.5 on 2,000 phishing emails: accuracy, calibration, latency, and cost, reproducible.
- [jev-rerank-bench](https://github.com/anessbelbati/jev-rerank-bench) - Jev vs Cohere Rerank 4, zerank-2 and a chat baseline on 14 datasets, raw responses saved; nDCG@10 is a tie, not a win.
- [JevOss](https://github.com/mertkayacs/jevoss) - Perturbation probes for any `/v1/systemone` server, with temperature and conformal fits on your own labels and paired bootstrap comparisons between runs.
- [Judgment, not generation](https://www.harness.io/blog/judgment-not-generation-rebuilding-our-ai-api-classifier-on-jev) - Harness rebuilt its API classifier on Jev yes/no questions: about 1,200× cheaper, with every error in the 0.3–0.8 probability band.
- [Measure Before You Train](https://arxiv.org/abs/2610.32955) - Inbox-routing study where ~200 labels give logistic regression the best accuracy, yet a hosted decision model ties it statistically on every field.
- [MedDM-Bench](https://arxiv.org/abs/2612.05872) - 7,515 linked chest X-ray and record encounters: decision models answer 10× faster, but a calibrated generative model wins on risk prediction.
- [mini-Jev](https://github.com/r-ms/mini-jev) - Preregistered test on frozen Qwen3-4B: reading option-letter logits matches grammar-constrained JSON accuracy at up to 4× the speed.
- [Needles, Haystacks, and Numbers Between 0 and 1](https://rustfoundation.org/media/needles-haystacks-and-numbers-between-0-and-1/) - Rust Foundation scores every new crates.io crate for malware with a decision model and publishes precision at each threshold.
- [Question-Bottleneck Scoring](https://arxiv.org/abs/2612.15884) - Log-odds from six plain-language yes/no questions complement a 300-feature production fraud model at a listed fintech. [Code](https://github.com/finic-ai/question-bottleneck-scoring)
- [S1Arena-MM](https://arxiv.org/abs/2611.29773) - 51,060 image, video and audio decisions plus 102 game loops across 33 open models, comparing System One models with multimodal LLMs.
- [Saving Time and Money with Decision Models](https://builders.ramp.com/post/decision-models-for-reporting) - Ramp builds reporting queries in code from Jev choices, cutting median build time from 18 s to 3 s, though decision models trail LLMs by ~10 points.
- [skill-scanner System One Analyzer](https://github.com/cisco-ai-defense/skill-scanner/blob/main/docs/architecture/analyzers/system-one-analyzer.md) - Cisco found its System One screen rated malicious agent skills as safer than benign ones (AUC 0.25–0.31), so it's advisory only.
- [TDM-Gauntlet](https://arxiv.org/abs/2611.20191) - Swaps typed decision models into 24 published ACL-venue papers' pipelines; Jev zero-shot replaces the fine-tuned predictor on 12 of 46 test sets.
- [Tiered Classification with Decision Models](https://www.jbed.net/blog/2026-12-16-tiered-decision-models/) - On 500 CFPB complaints, one flat leaf question with summed parent probabilities beats two-call cascades on accuracy and latency. [Code](https://github.com/JBed/cfpb-tabular-plus-text)
- [Title and Abstract Screening for Systematic Reviews with Jev](https://www.mdpi.com/2078-2489/17/11/1160) - On 4,527 human-screened records, Jev at a prespecified 0.5 cutoff kept every included study at a fraction of an LLM's cost. [Code](https://github.com/matsuikentaro1/jev-title-abstract-screening)
- [Typed Decision Models: An Early Evidence Audit](https://arxiv.org/abs/2609.32160) - Review of 28 early papers finding the typed readout has no independent accuracy advantage over label-probability readouts; the gains are latency and cost.
- [Vals AI: An Independent Evaluation of TypeSafe's Jev](https://www.vals.ai/blogs/independent-evaluation-of-jev) - SEC 10-K claim verification and a preregistered LegalBench slice: Jev ties GPT-6 Astra/Sol/Luna on claims at ~1/500th of Astra's cost but finishes last of 12 on LegalBench.
- [Why a 50x faster decision model made our AI agent slower](https://www.rudderstack.com/blog/faster-decision-model-made-our-agent-slower/) - RudderStack's shadow test: Jev needed an LLM to gather evidence first, so decisions ran 60% slower and 7% costlier.

## Reading

### Docs & ecosystem

- [agentic-rl](https://github.com/cookiespiggy/agentic-rl) - Chinese-language zero-to-GRPO agentic RL course ending in a runnable project comparing encoder and LLM judges.
- [awesome-decision-models](https://github.com/AnotiaWang/awesome-decision-models) - Another curated list of decision models, maintained independently of this one.
- [awesome-jev](https://github.com/yibie/awesome-jev) - The largest community-curated Jev list.
- [awesomejev.com](https://awesomejev.com) - Daily-refreshed community directory of Jev projects. Less curated, good for exhaustive search.
- [Confidence](https://docs.typesafe.ai/confidence) - How Choice/Score confidence differs from probability, and how to gate act / review / escalate in code. Noul has no confidence field.
- [Cookbooks](https://docs.typesafe.ai/cookbooks) - Official patterns, from parallel questions and citation checks to OCR confidence boxes, hierarchical classification and LLM guardrails.
- [Decision Models in Hugging Face](https://huggingface.co/blog/decision) - Hugging Face's explainer on the state-and-questions interface, serving in Transformers and llama.cpp, and training on the Hub.
- [Don't Call It a Decision Model](https://typesafe.ai/blog/dont-call-it-a-decision-model) - TypeSafe's naming essay: Jev makes *judgments*, code makes *decisions*, and judgment traces should be observable.
- [Hitchhiker's Guide to System 1 Models](https://arxiv.org/abs/2610.33775) - Roitman (2026). Survey with a five-family taxonomy of decision-model architectures, scoring rules, RLCD and 18 application domains.
- [How to build with TypeSafe](https://docs.typesafe.ai/concepts/how-to-build-with-system-one) - Keep control flow in code. Split work into atomic questions, then combine the answers and route on uncertainty.
- [Introducing System One Models & Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) - TypeSafe's launch post: RLCD, parallel sampling, and how this differs from an LLM.
- [JEV Breakdown: the first AI model built for code](https://www.youtube.com/watch?v=2Bs0Ink_-Uo) - Rob Shocks' video walkthrough of Choice / Score / Noul in the TypeSafe playground, with speed and cost numbers.
- [Jev Can Now See Images](https://www.theaiautomators.com/jev-image-questions-screenshot-automation/) - The AI Automators test Jev's image questions and `box` on 200 public bug reports and 1,000 controlled tickets, including where confidence breaks down.
- [jev-cookbook](https://github.com/datawhalechina/jev-cookbook) - Datawhale's Chinese-language Jev notebooks, from the three question primitives to 18 applied recipes, evaluation and local fine-tuning.
- [Jev in the Wild](https://arxiv.org/abs/2609.30216) - Survey of 2,170 public GitHub Jev projects, mapping application domains and decision-use patterns.
- [Jev-Like Models in Decision Systems](https://github.com/OmniAI-Lab-CUHKSZ/REAL_JEV) - CUHK-Shenzhen survey of 316 references plus the JevLimit benchmark across 60 configurations; benchmark code and data not yet released.
- [Jev means structured output is interesting again](https://www.seangoedecke.com/jev-means-structured-output-is-interesting-again/) - Sean Goedecke on why a model that only returns typed answers makes structured output load-bearing.
- [Jev Showcase](https://github.com/cobusgreyling/Jev) - Unofficial Choice / Score / Noul fan-out demos from Cobus Greyling that treat confidence as a second axis. A showcase, not a library.
- [jev.store](https://www.jev.store) - Community store for Jev apps, extensions and tools, with a submit flow.
- [Latent Space: Jev, a System One model that only decides](https://latent.space/p/ainews-jev-a-system-one-model-that) - Launch-day writeup on what a decision-only model changes for latency and cost.
- [Lies, Damned Lies, and Benchmarks](https://typesafe.ai/blog/antibenchmaxxing) - TypeSafe's case against benchmaxxing, and why it ships no standard benchmark table and retires its own evals once posted.
- [madewithjev.com](https://madewithjev.com) - Community directory of 850+ Jev builds indexed by use case, with author-reported cost and speed.
- [OpenRouter Decisions API](https://openrouter.ai/docs/api/api-reference/alphadecisions/submit-a-decisions-request) - Alpha multi-provider API for decision models from nine publishers under one `state` + `questions` request shape.
- [Perplexity Decider: how we train, evaluate, and use it](https://www.perplexity.ai/hub/blog/perplexity-decider) - Perplexity's detailed write-up of Decider's staged fine-tune and LoRA training recipe, evaluation, and production agreement study.
- [System One (docs)](https://docs.typesafe.ai/concepts/system-one) - Official definition of the model class and the Choice / Score / Noul primitives.
- [systemonemodels.org](https://systemonemodels.org) - Independent hub tracking System One models, open alternatives, community SDKs and examples.
- [Turning GLM-5.3-Flash into a Jev-like decision model](https://www.privatemode.ai/blog/system-one-from-glm-flash) - Training-free first-token readout on GLM-5.3-Flash, on par with Jev on accuracy and speed but several times costlier per decision.
- [What we learned putting decision models inside a production AI agent](https://beetl.io/blog/decision-models-in-a-production-agent/) - Lessons from beetl from ranking datasets with Jev and Luna Decisions: score every candidate in one request and rank rather than threshold.

### Jev under the microscope

- [Actor, Judge, or Teacher? Understanding Decision Models in Long-Horizon Agents](https://arxiv.org/abs/2611.17167) - Liu, Zhu, Wang et al. (2026). Decision models flail as agent actors but judge steps well in hindsight, and as GRPO step rewards lift a 1.5B policy past a 7B trained on outcomes alone.
- [Beyond Ranking](https://arxiv.org/abs/2611.11480) - Jev reranks ahead of dedicated cross-encoders but is overconfident, and a two-parameter recalibration fixes most of it.
- [Can the Confidence and Decisions of System 1 Models Be Trusted?](https://arxiv.org/abs/2611.12521) - Audit of seven open decision models: runtime confidence is a fixed rescaling of the top probability, and batching questions silently changes answers.
- [Careful with your Decisions](https://arxiv.org/abs/2612.11370) - A decision model sharing a backbone with a provider's LLM is a cheap surrogate for jailbreaking, injecting and distilling that LLM.
- [ChoiceBreak](https://arxiv.org/abs/2612.47668) - Jailbreak that makes decision models write harmful text by having them repeatedly choose the next word.
- [Clone-Invariant Choice Heads](https://arxiv.org/abs/2611.39947) - Five paraphrased clones of a wrong option cut accuracy from 96% to 57%; training-free and adapter fixes recover up to 24 points.
- [Coherent Probabilities for Vision Decision Models](https://arxiv.org/abs/2611.30096) - Vision decision models are under-additive at every scale; training on regrouped options shrinks the gap without accuracy loss.
- [Confidence Is Not a Promise](https://arxiv.org/abs/2610.36311) - Point-estimate thresholds broke the promised accuracy in 147 of 190 evaluations, while Learn then Test kept it in all. [Code](https://github.com/pcbrom/typed-deciders-audit)
- [Confident, Not Calibrated](https://arxiv.org/abs/2612.00235) - Calibration audit of Laya: only 28% of items keep their answer across 11 option orders, and its shipped temperatures make calibration worse.
- [DECIBEL](https://arxiv.org/abs/2612.41429) - Audits decision models for judging biases against the backbones they were trained from; answer order and authority cues persist most. [Code](https://github.com/DECIBEL-Audit/DECIBEL)
- [Decision Hijacking](https://arxiv.org/abs/2609.28613) - Prompt injection shifts Jev's action probabilities but rarely makes it pick the attacker's target, even with adaptive attacks.
- [Decision Models Are Fast but Lenient Judges](https://arxiv.org/abs/2612.12159) - Scale AI finds Jev accepts 37% of wrong answers to questions it solves itself; a reference answer, not rewording, fixes it.
- [Decision Models vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places](https://arxiv.org/abs/2609.29769) - Rao & Callison-Burch (2026). LLM judges cost 16–357× more than Jev or Perplexity's Decider yet repeat over 85% of their most confident errors, capping cascade gains.
- [Evaluating Jev-Style Decision Models Against LLM Judges for Data Selection](https://arxiv.org/abs/2612.01182) - An open backbone's plain option readout selects data as well as hosted Jev: the gain comes from one-pass scoring, not decision fine-tuning.
- [Fast Decisions, Hidden Risks](https://arxiv.org/abs/2611.38709) - Measurement study of 1,359 vulnerabilities in 523 System One apps, with 17 vulnerability types and 34 root causes.
- [Faster Decisions Do Not Make Better Agents](https://arxiv.org/abs/2610.13092) - Across 4,500 agent runs, decision-model savings get absorbed by reasoning and recovery steps, and mobile success rates decline.
- [Fast Models, Slow Evidence](https://arxiv.org/abs/2610.02267) - Paired Laya-vs-Jev evaluation on 11 agent decision points (Jev wins 9), whose self-audit shows omitted costs and in-sample thresholds inflating savings.
- [FlipJev](https://arxiv.org/abs/2610.38895) - Jev resists common prompt injections, but universal adversarial suffixes flip 43% of unseen documents and transfer across tasks.
- [Good Judgment, Bad Advice](https://arxiv.org/abs/2610.24649) - Pre-specified Terminal-Bench study where a Jev controller raises agent cost 19% at identical pass rate, worse than a placebo.
- [Hidden Risks of Jev](https://arxiv.org/abs/2610.04985) - Security, privacy and dual-use audit of hosted typed decisions, showing injected state steers decisions toward attacker-chosen answers.
- [JEV-as-a-Judge: Accept When Confident, Escalate When Unsure](https://arxiv.org/abs/2609.26550) - Li, Miao, Krishnan & Padman (2026). Jev comes within three points of GPT-6 where a verdict can be read off the text but not where it must be derived; a confidence-gated cascade edges out GPT-6 at 41% of its fee.
- [Jev as a judge: How counterfeit policy steers Jev](https://securitylabs.datadoghq.com/articles/jev-as-a-judge-how-counterfeit-policy-steers-jev/) - Datadog Security Labs steer Jev's verdicts with a forged classification policy, bypassing LangChain's experimental tool-risk gating.
- [JevBreak](https://arxiv.org/abs/2611.03759) - Black-box attack using only returned probabilities steers seven decision models to an attacker-chosen wrong option 32–99% of the time.
- [JevProbe](https://arxiv.org/abs/2610.18612) - Scan of 228 deployed Jev apps: 81.5% flip decisions under option manipulation, and 98.6% of those have security impact.
- [Jev's Architecture Unmasked](https://archerhume.com/posts/jevs-architecture-unmasked) - Community teardown of Jev's probable architecture; the write-up kev's open models are built from.
- [Latency doesn't lie: Jev is (probably) Qwen3.5-35B-A3B!](https://modaic.dev/blog/latency-doesnt-lie) - Latency, throughput and tokenizer fingerprints, checked against known-backbone controls, point to Qwen3.5-35B-A3B under Jev.
- [Model jaggedness](https://docs.typesafe.ai/model-jaggedness) - First-party failure modes: literal reading, math, dates, indirection, distractors, option order, generation. Keep arithmetic in code.
- [Nudging Decision Models](https://arxiv.org/abs/2611.09264) - Three decision models pick a preselected default 97.5–99.9% of the time and react more to automatic than reflective nudges, the reverse of reasoning LLM agents.
- [Order-Blind, or Just Blind to the Test?](https://arxiv.org/abs/2612.34397) - Jev passes the standard position-bias test while still favoring one option slot, because the test averages the middle slots.
- [Prompt Optimization for Decision Models](https://arxiv.org/abs/2612.23206) - Adapts six prompt optimizers to tune per-option descriptions for Jev; agentic rewriters gain most, up to +15.6 points on 199-tool MetaTool. [Code](https://github.com/BjBodner/decision-model-prompt-optimizers)
- [Reading Right, Acting Wrong](https://arxiv.org/abs/2610.18579) - Most wrong agent actions by System One models follow a correct reading of the state; the failure is in combining the facts.
- [Reducing Order Sensitivity in Decision Models](https://arxiv.org/abs/2611.31174) - Tree attention treats options as parallel branches, reaching order invariance at ≤1.1 points of accuracy, even without retraining.
- [Removing Position Bias in Decision Models](https://arxiv.org/abs/2612.17970) - Prefix-trie masking fails on hybrid Qwen3.5 because Gated DeltaNet state leaks across options; Rev models isolate it for order invariance by construction. [Weights](https://huggingface.co/collections/delip/rev-gen1)
- [Reproducible LoRA Inference Through Deterministic Split-K Reduction](https://arxiv.org/abs/2611.10334) - vLLM's atomic Split-K LoRA kernels make replayed probabilities drift but rarely flip decisions; a deterministic Triton kernel removes the drift.
- [Rules of Thumb for Decision Models](https://arxiv.org/abs/2611.39712) - Screens 60 request tweaks across 8 models: nearest-neighbour examples and one-line option descriptions help, personas and politeness don't.
- [S1-Evo: Experience-Guided Evidence Competition Attacks](https://arxiv.org/abs/2611.16937) - Self-evolving attacks exploiting System One's option competition and margin feedback, with 71.99% mean success on Jev 1.14.
- [Same Facts, Different Decision](https://arxiv.org/abs/2611.27016) - Fact-invariant argumentation attacks flip about a third of Jev's correct decisions; the Provenance Gate defense blocks all of them with one extra query.
- [Same Statement, Different Script](https://github.com/pirrer/taiwan-sovereignty-decision-models) - Writing the same Taiwan statement in Simplified rather than Traditional Chinese moves Jev, Clef and OpenAI Decisions toward the PRC position.
- [Swap, Replicate, Read the Mass](https://arxiv.org/abs/2611.00496) - 1.64M-decision bias audit where option swaps flip 0–72.6% of outcomes; recommends permutation audits before procurement.
- [SystemOneAgents](https://arxiv.org/abs/2611.21053) - Compiles tool schemas into multiple-choice questions a decision model answers in one pass, then builds the MCP call in code. [Code](https://github.com/eltzanis/SystemOneAgents).
- [System One models Are Not Better Rerankers](https://arxiv.org/abs/2610.32318) - Same-backbone control on six Qwens up to 27B: reranker fine-tuning beats decision fine-tuning by 5–29 nDCG points up to 9B.
- [To Jev or Not to Jev](https://arxiv.org/abs/2611.00505) - 14 System-1 judges on 11 benchmarks; given a reference answer, they match GPT-5.6 with reasoning on PPE best-of-16 at about a sixteenth of the cost.
- [Too Fast to Doubt?](https://arxiv.org/abs/2611.27679) - Two-shot prompt injection succeeds 81.2% of the time against Jev-like models, while a little chain-of-thought blocks most of it.
- [Type-Safe Is Not Error-Free](https://arxiv.org/abs/2609.26758) - Models follow the option *name*, not its definition: yes/no names raise decision flips up to 70.4 pp over a 0/1 control, at a 0% type-error rate.
- [Under Insufficient Evidence, Decision Models Become Confidently Wrong, and a Decision Sink Fixes It](https://arxiv.org/abs/2612.16699) - Without enough context, decision models turn confidently wrong; one evidence-independent extra option cuts this from 33–39% to 2–4%.
- [VisualJevBench](https://arxiv.org/abs/2611.25435) - 800 images and 3,200 questions across four visual attack surfaces, including universal attacks that transfer to unseen images.
- [What Can't Jev Decide?](https://arxiv.org/abs/2610.24929) - Select-and-find stays accurate to 20,000 tokens and 64 options, but decisions needing sixteen state updates collapse to 53–80%.
- [When Multiple Choices Are Correct](https://arxiv.org/abs/2610.29217) - Thresholding for multiple valid choices gets the exact set right only 39–65% of the time, because probability piles onto one option.
- [When Should Decision Models Compare Candidates?](https://arxiv.org/abs/2611.20335) - Compares pointwise, setwise and cross-candidate readouts: pointwise stays competitive, and candidate interaction helps only on some tasks.
- [Where the Image Sits](https://arxiv.org/abs/2611.28535) - Placing the image as a suffix flips 41% of Jev's decisions; averaging two forward passes is at least as accurate as prefix placement.

### Foundations

- [AdaMenu](https://arxiv.org/abs/2611.19005) - Retrieval builds a query-adaptive menu so one decision-model request covers up to 1,016 labels, past the 255-option cap.
- [Agents Thinking Fast and Slow: A Talker-Reasoner Architecture](https://arxiv.org/abs/2410.08328) - Christakopoulou, Mourad & Matarić / DeepMind (2024). Splits an agent into a fast conversational Talker (System 1) and a slow planning Reasoner (System 2).
- [Build your own decision model](https://nishtahir.com/build-your-own-decision-model/) - Nish Tahir (2026). Explainer with demo and Qwen code: a softmax over constrained option tokens instead of JSON generation, and why raw probabilities aren't calibrated.
- [Calibrated Decision Rewards (RLCDR)](https://arxiv.org/abs/2611.25135) - Turns an LLM into a one-pass decision-model judge used as a reference-free RL reward, matching answer-key training on MATH.
- [Code Owns the Simulation, Jev Owns the Evaluation](https://arxiv.org/abs/2610.01834) - Jev fails when answers need simulation, but with code-supplied lookahead and physics it becomes an expert controller.
- [DeciderGraph](https://arxiv.org/abs/2612.12067) - A procedural graph fixes the allowed paths and a 9B decision model picks each branch, at 9–170× less cost per correct answer than LLM agents.
- [Decision-Native Recommendation](https://arxiv.org/abs/2610.34124) - DICE scores each candidate item in its own branch over a shared backbone, giving order-invariant next-item choices with calibrated confidence. [Code](https://github.com/acoding-xuan/DICE-Code)
- [DecisionRank](https://arxiv.org/abs/2610.42128) - On-policy distillation of an LLM's ranking behavior into decision-model scores; a 1.7B student beats its 27B teacher on TREC DL.
- [DecisionReplay](https://arxiv.org/abs/2611.34627) - Probability vectors and cost/latency for 17 commercial models on 35 benchmarks, with a replay simulator. Models are wrong together (72% share the same wrong option).
- [Dense interpretable embeddings from decision models](https://nodolabs.co.uk/blog/cloudflare-decision-models) - Stacks Clef-flash yes/no probabilities over LLM-written questions into embeddings whose every dimension has a meaning.
- [Distilling System 2 into System 1](https://arxiv.org/abs/2407.06023) - Yu, Xu, Weston & Kulikov / Meta (2024). Compiles intermediate-thought techniques into single-pass outputs.
- [DM-PRM: Credit Assignment Has Been Addressed via Decision Models](https://arxiv.org/abs/2611.27068) - A decision model used zero-shot as a process reward model lifts GRPO on ALFWorld by over 20 points for a 1.5B policy.
- [Do Semantic Query Engines Need LLMs?](https://arxiv.org/abs/2612.00949) - Without labels, a 9B decision model matches or beats a 120B LLM on most SemBench queries at a twelfth of the cost. [Code](https://github.com/IBM-Labs/decide-sql)
- [Drift Monitor](https://arxiv.org/abs/2612.06122) - A 3.35B model reads an agent session and emits one drift digit whose probabilities decide when to call a stronger advisor.
- [Dual-processing accounts of reasoning, judgment, and social cognition](https://pubmed.ncbi.nlm.nih.gov/18154502/) - Evans (2008). Review of dual-process theories. System 1 is a family of accounts, not one algorithm.
- [EfficientJev](https://arxiv.org/abs/2612.17597) - Training-free fix for option-order bias: O(log K) balanced option layouts instead of K! permutations, plus KV reuse across layouts.
- [FrugalGPT](https://github.com/stanford-futuredata/FrugalGPT) - Chen, Zaharia & Zou / Stanford (2023). The LLM cascade: answer with the cheapest model, escalate only when needed. [Paper](https://arxiv.org/abs/2305.05176).
- [Gleipnir](https://arxiv.org/abs/2611.35673) - Open one-pass monitors for AI control; the 27B matches the strongest reasoning monitor at 229× lower cost but misses many evasive attacks.
- [JevBench: Metamorphic Coherence Testing](https://arxiv.org/abs/2611.31533) - 50 label-free metamorphic relations over 12,000 tests; additivity fails so broadly that a uniform chance model out-scores every real model.
- [Jevidence](https://arxiv.org/abs/2611.36493) - Linear probe on attention features that returns supporting evidence for a decision in the same forward pass, at 2–7% added latency.
- [JevPTS](https://arxiv.org/abs/2612.15110) - Prefill-time scaling: repeating state, question and options in one pass lifts 29 of 32 scores with no generated tokens.
- [JevRSI](https://arxiv.org/abs/2611.22432) - Harness where System 1 acts and asynchronous System 2 interventions improve it, needed less over time as the fast path absorbs them. [Code](https://github.com/usail-hkust/JevRSI).
- [Judgment under Uncertainty: Heuristics and Biases](https://www.science.org/doi/10.1126/science.185.4157.1124) - Tversky & Kahneman (1974). Heuristic judgment under uncertainty.
- [LLM-as-Jev](https://arxiv.org/abs/2610.02076) - Frozen LLMs match training-free readouts on the same backbone and scale to any option count; KL-anchored fine-tuning adds gains without hurting text generation.
- [Lost in Translation, Not in Confidence](https://arxiv.org/abs/2611.33307) - 25 open models across 14 languages lose accuracy in every language while confidence falls only half as much.
- [MDLM](https://github.com/kuleshov-group/mdlm) - Masked diffusion language model (NeurIPS 2024) for parallel, non-autoregressive generation.
- [Objev](https://arxiv.org/abs/2612.04416) - One-pass decision models (0.8B–9B) that choose among object candidates (masks, boxes or tracks) instead of options in text. Weights CC BY-NC-SA. [Code](https://github.com/FudanCVL/Objev)
- [OmniDecisionBench](https://arxiv.org/abs/2611.28924) - 45 datasets and 193K records across 4 typed interfaces; renders-options-only nearly triples Jev 1.14's selective risk.
- [One Offset, Many Models](https://arxiv.org/abs/2611.39674) - Weight-space audit of 31 open decision-model releases: one constant, prompt-independent offset explains most of their gain.
- [Optio-Audio-Jev](https://arxiv.org/abs/2612.04027) - Option-count-free readout (one token per option) for open audio decision models that holds up at 50+ options where Jev-style heads collapse. [Code](https://github.com/idiap/optio-audio-jev)
- [P(Yes): Test-Time Scaling of Decision Models](https://arxiv.org/abs/2610.25474) - Training-free search that proposes complete answers and optimizes P(Yes), taking Qwen3.8-27B from 2 to 30 of 128 exactly solved puzzles and lifting four decision models, Jev included.
- [Reasoning the Fast and Frugal Way](https://pubmed.ncbi.nlm.nih.gov/8888650/) - Gigerenzer & Goldstein (1996). Simple heuristics that work with incomplete information.
- [REFLEX with Jev](https://arxiv.org/abs/2609.26532) - Jev takes bounded agent decisions and a strong LLM the uncertain ones: 72.7% fewer strong-model calls, but little gain where routing is easy.
- [RELOAD](https://arxiv.org/abs/2611.07736) - Trained-together layer loops that extend a model's solvable reasoning depth beyond its training distribution.
- [RLiD](https://arxiv.org/abs/2611.02455) - RL directly over a large decision model's option probabilities, reaching 99.3% on ALFWorld, then distilled back into plain LLMs.
- [SanSi](https://arxiv.org/abs/2610.07730) - "System 1.5" paper: a looped typed readout that iterates the decision head, +13.5 points over the same-shaped single-pass model.
- [Small Heads, Strong Decisions](https://arxiv.org/abs/2611.15592) - Retrains five readouts under one protocol on Qwen3-0.6B: head complexity barely matters, and backbone size dominates.
- [System-1.x: Learning to Balance Fast and Slow Planning with Language Models](https://arxiv.org/abs/2407.14414) - Learns when to use fast direct planning and when to search, instead of always picking one.
- [System 2 Attention](https://arxiv.org/abs/2311.11829) - Weston & Sukhbaatar / Meta (2023). The LLM regenerates the context it should attend to before answering: deliberate filtering on top of fast attention.
- [TandemBench](https://arxiv.org/abs/2611.05827) - 1,200 multi-agent team-plan questions where 40 decision models sit near chance on optimality verification, and some report better alternatives even when the optimal plan is present.
- [The Value of Thinking: Learning When to Reason in Hybrid Decision Models](https://arxiv.org/abs/2611.16961) - One frozen backbone serves single-pass answers and full reasoning, with a self-routing block that thinks only when its estimated value exceeds a per-request price.
- [Thinking, Fast and Slow](https://en.wikipedia.org/wiki/Thinking,_Fast_and_Slow) - Daniel Kahneman. The book TypeSafe cites for the System 1 / System 2 framing.
- [Visual Jev](https://arxiv.org/abs/2609.25845) - Independent question branches over a shared image prefix: 3.7× faster per question at 32 questions, beating hosted Jev on accuracy. [Code](https://github.com/guanxuyu-sv/Visual-Jev)
- [When Can You Trust a Jev Probability?](https://arxiv.org/abs/2612.07552) - Which SFT and RL objectives yield calibrated typed probabilities; a Brier term in the reward keeps confidence separating right from wrong.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
