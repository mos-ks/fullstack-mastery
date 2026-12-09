# Speech (STT, TTS, diarization) and document vision/OCR

AI decision, as of 2026-11. Back to the [AI index](../ai.md). Re-verify versions, licences and prices before committing.

*Which speech-to-text, text-to-speech, diarization and document-vision models should an app use, locally or hosted?*

Speech and document vision are now good enough to run locally for German and other EU languages. For STT, Whisper large-v3-turbo through faster-whisper is the safe default, and NVIDIA Parakeet TDT 0.6B v3 is faster and stronger on European languages. For TTS, Chatterbox (MIT, 23 languages) on a GPU and Kyutai Pocket TTS (CPU, German voice) at the edge. Diarization with pyannote community-1. For documents, a small OCR-specialised VLM (PaddleOCR-VL) beats large general models. Licences matter more here than anywhere else in the AI stack: several popular voices and TTS models are non-commercial.

## Recommendation

- **Default:** STT: Whisper large-v3-turbo via faster-whisper with VAD; TTS: Chatterbox multilingual on GPU; diarization: pyannote community-1; documents: PaddleOCR-VL (or Docling for born-digital PDFs)
- **Runner-up:** STT: Parakeet TDT 0.6B v3; TTS: Qwen3-TTS (Apache-2.0)
- **Switch when (most common):** Streaming voice agents → Qwen3-ASR or Voxtral Realtime; tiny device voice → Piper; no GPU, DPA ok → EU speech API
- **Why:**
  - Whisper via faster-whisper is MIT, 99 languages, runs int8 on a CPU, including on small ARM boards
  - Parakeet v3 and Canary v2 publish German WER around 4.4 to 5 on FLEURS under CC-BY-4.0, and are much faster than Whisper on a GPU
  - Chatterbox (MIT) and Qwen3-TTS (Apache-2.0) cover German with cloning; Kokoro has no German and XTTS-v2/Voxtral TTS are non-commercial
  - On OmniDocBench v1.6 sub-1.2B OCR models beat a 235B general VLM, so a small local model is enough for documents
- **Choose otherwise when:**
  - Live captions or voice agents needing streaming → Qwen3-ASR via vLLM or Voxtral Mini Realtime; Sortformer for streaming diarization
  - Languages outside the EU 25 → Whisper or Qwen3-ASR
  - Tiny device or notification voice → Piper (run as a separate service because of GPL-3.0; check each voice's MODEL_CARD)
  - Edge assistant on CPU → Pocket TTS
  - Top voice quality for a commercial product and a DPA is acceptable → ElevenLabs (EU residency on Enterprise) or Azure Speech in an EU region
  - EU-hosted STT without own GPUs → Gladia or Speechmatics
  - Reasoning over a page (charts, 'which value is out of spec') rather than reading it → a general VLM (Qwen-VL family or Claude vision)

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Whisper large-v3-turbo via faster-whisper / whisper.cpp (STT)** | OpenAI's open Whisper model run through CTranslate2 (faster-whisper, int8 on CPU or GPU) or whisper.cpp (C/C++, CPU/CUDA/Metal). | MIT (model, faster-whisper, whisper.cpp) | self-hosted | General-purpose, any-language transcription with minimal setup. | You need low-latency streaming captions. |
| **NVIDIA Parakeet TDT 0.6B v3 / Canary 1B v2 (STT)** | NeMo transducer (Parakeet) and encoder-decoder (Canary, also speech translation) models for 25 European languages. | CC-BY-4.0 (attribution; commercial use allowed) | self-hosted | High-volume batch transcription of European-language audio on a GPU box. | You need languages outside the 25 or a light install. |
| **Qwen3-ASR / Voxtral Mini Realtime (STT, LLM-based)** | Audio-LLM transcribers: Qwen3-ASR-1.7B (52 languages and dialects, streaming via vLLM) and Mistral's Voxtral-Mini-4B-Realtime (13 languages). | Apache-2.0 (both) | self-hosted | Accuracy-critical transcription on a local GPU box. | Edge devices or CPU only. |
| **Chatterbox (TTS)** | Resemble AI's 0.5B TTS with zero-shot voice cloning, emotion/exaggeration control, 23 languages including German (multilingual now in the base repo). | MIT (all output carries a PerTh watermark) | self-hosted | High-quality narration and podcasts on a GPU. | CPU-only edge device. |
| **Kyutai Pocket TTS / Qwen3-TTS (TTS)** | Pocket TTS: 100M streaming CPU model (en, fr, de, pt, it, es). Qwen3-TTS: 0.6B/1.7B streaming models, 10 languages incl. German, voice design and 3 s cloning. | Pocket TTS CC-BY-4.0, gated, cloning only with consent; Qwen3-TTS Apache-2.0 | self-hosted | Pocket TTS for assistants on edge devices; Qwen3-TTS for low-latency voice agents on a GPU. | You need a voice library of dozens of fixed speakers. |
| **Piper / Kokoro (lightweight TTS)** | Piper: tiny VITS voices, real-time on a Raspberry Pi. Kokoro: 82M high-quality model. | Piper engine GPL-3.0 since moving to OHF-Voice/piper1-gpl (old MIT repo archived 2025-10); voices vary per MODEL_CARD (German thorsten-high CC0, mls CC-BY-4.0). Kokoro Apache-2.0 | self-hosted | Notifications, fallbacks, very small devices. | Long-form listening content (podcasts). |
| **pyannote community-1 / NeMo Sortformer (diarization)** | Who spoke when: pyannote's open pipeline (offline) and NVIDIA's streaming Sortformer (max 4 speakers). | pyannote community-1 CC-BY-4.0, gated; Sortformer CC-BY-4.0 | self-hosted | Meetings and interviews (pyannote); live captions with few speakers (Sortformer). | Single-speaker voice notes; skip diarization. |
| **Document vision/OCR: PaddleOCR-VL, olmOCR-2, Qwen-VL family** | Small OCR-specialised VLMs (PaddleOCR-VL-1.6 0.9B, MinerU2.5-Pro, GLM-OCR, olmOCR-2-7B) and general VLMs (Qwen3-VL/Qwen3.5) for reasoning over pages. | PaddleOCR-VL Apache-2.0 (check card); olmOCR-2 Apache-2.0; Qwen VL licences vary by size (check each card) | self-hosted | Scans, forms, tables, and handwritten records with human review. | Born-digital PDFs; Docling's text layer is exact and cheaper. |
| **Hosted speech and vision APIs** | STT: OpenAI gpt-4o-transcribe, Deepgram, AssemblyAI, ElevenLabs Scribe, Gladia (France), Speechmatics (UK). TTS: ElevenLabs, OpenAI, Azure Speech. Vision/OCR: Mistral OCR, Claude/GPT/Gemini vision, Azure Document Intelligence. | Proprietary services | hosted | Hackathons, phone-call agents at scale, and when the best voice quality matters more than locality. | Private voice notes or regulated documents without a DPA and EU processing. |

## Pros and cons

- **Whisper large-v3-turbo via faster-whisper / whisper.cpp (STT)** (Very mature; model from 2024-10; faster-whisper's last release is 1.2.1 (2025-10), so it is stable but slow-moving)
  - Pros: 99 languages including German; robust to noise and accents · int8 on CPU is fast enough for voice notes on a small ARM board; whisper.cpp runs on anything · Huge ecosystem (WhisperX for word timestamps + diarization)
  - Cons: Hallucinates text on silence or music; use VAD · Not streaming-native; 30 s windows · Behind Parakeet/Canary/Qwen3-ASR on accuracy and speed on 2026 leaderboards
- **NVIDIA Parakeet TDT 0.6B v3 / Canary 1B v2 (STT)** (Mature; Parakeet v3 updated 2026-08-05, Canary v2 2026-08-31)
  - Pros: German FLEURS WER 5.04 (Parakeet v3) and 4.4 (Canary v2) per model cards · Parakeet is very fast (high RTFx) with timestamps; GGUF/ONNX ports exist · Canary adds DE→EN speech translation
  - Cons: NeMo toolchain is heavy, especially on aarch64 edge boards · 25 languages only
- **Qwen3-ASR / Voxtral Mini Realtime (STT, LLM-based)** (2026 releases; Qwen3-ASR-1.7B tops the English Open ASR average in an October 2026 snapshot (5.40 WER vs Whisper large-v3 7.16))
  - Pros: Best accuracy class; serve with vLLM beside your LLM · Streaming (Qwen via vLLM, Voxtral Realtime)
  - Cons: 2 to 4.4B parameters: GPU required · Timestamps need a separate aligner (Qwen)
- **Chatterbox (TTS)** (Active; multilingual V3 updated 2026-06-10; Turbo/Flash/Nano variants are English-only)
  - Pros: Natural, expressive German; cloning from a short clip · Permissive licence
  - Cons: GPU for good speed · Cloning needs consent handling; watermark is mandatory
- **Kyutai Pocket TTS / Qwen3-TTS (TTS)** (Pocket TTS updated 2026-10-21; Qwen3-TTS released 2026-01)
  - Pros: Pocket TTS: about 200 ms to first audio and 6x real time on a laptop CPU, German voice included · Qwen3-TTS: about 97 ms end-to-end streaming latency claimed, permissive licence
  - Cons: Pocket TTS voice range smaller than GPU models · Qwen3-TTS needs a GPU for its latency numbers
- **Piper / Kokoro (lightweight TTS)** (Piper voices repo updated 2026-11; Kokoro weights unchanged since 2025-04)
  - Pros: Piper: instant, CPU, many German voices · Kokoro: excellent English quality for its size
  - Cons: Piper's GPL matters if you ship it inside closed-source apps or firmware; run it as a separate service · Kokoro has no German voices · Both sound flatter than Chatterbox/Qwen3-TTS
- **pyannote community-1 / NeMo Sortformer (diarization)** (pyannote community-1 2025-09 (better than 3.1; paid hosted precision-2 exists); Sortformer v2 2026-09)
  - Pros: pyannote is language-agnostic and the de-facto standard; WhisperX combines it with Whisper · Sortformer streams with sub-second latency
  - Cons: Sortformer trained mainly on English; 4-speaker cap · Overlapping speech still error-prone
- **Document vision/OCR: PaddleOCR-VL, olmOCR-2, Qwen-VL family** (OmniDocBench v1.6: PaddleOCR-VL-1.6 96.34, MinerU2.5-Pro 95.75, GLM-OCR 95.22, Qwen3-VL-235B 89.78 (Roboflow, August 2026))
  - Pros: Small specialised models beat 200B general models on page parsing · vLLM serves them; data stays local
  - Cons: Handwriting is still the weak spot; benchmark scores are mostly printed pages · VLM OCR can invent plausible text
- **Hosted speech and vision APIs** (Mature; Gladia is EU-jurisdiction by default (about USD 0.61/h list); ElevenLabs EU residency only on Enterprise)
  - Pros: Best-in-class voices (ElevenLabs) and zero ops · Streaming STT with diarization as a feature
  - Cons: Voice is biometric-adjacent personal data; recordings leave your control (GDPR Art. 9 risk if used for identification) · Per-minute costs grow with usage; vendor lock-in on voices

## Traps

- Assuming 'open' means commercial: XTTS-v2 (Coqui Public Model License), Voxtral TTS (CC-BY-NC-4.0), F5-TTS weights and many cloned-voice datasets are non-commercial; Piper voices each carry their own licence.
- Shipping Piper inside closed-source apps or firmware after its move to GPL-3.0; run it as a separate process or service.
- Whisper without VAD: silence and music produce invented sentences.
- Voice cloning without recorded consent; Pocket TTS's licence and EU law both require it, and Chatterbox watermarks every output.
- Treating voice recordings as ordinary data: they are personal data, and voiceprints used for identification are special-category data under GDPR Art. 9.
- Running GPU TTS crons on a box that also serves an LLM without checking memory headroom; they can starve or crash the model server.
- Trusting VLM OCR output on regulated records without a human check; it can produce plausible but wrong digits.
- Using a 200B general VLM where a 1B OCR model is more accurate and 100x cheaper.

## Sources

- [openai/whisper-large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo), 2024-10-04
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper), 2025-10
- [nvidia/parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3), 2026-08-05
- [nvidia/canary-1b-v2](https://huggingface.co/nvidia/canary-1b-v2), 2026-08-31
- [Open ASR Leaderboard paper](https://arxiv.org/abs/2510.06961), 2025-10
- [Qwen/Qwen3-ASR-1.7B](https://huggingface.co/Qwen/Qwen3-ASR-1.7B), 2026-01-30
- [mistralai/Voxtral-Mini-4B-Realtime-2602](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602), 2026-03-11
- [ResembleAI/chatterbox](https://huggingface.co/ResembleAI/chatterbox), 2026-06-10
- [kyutai/pocket-tts](https://huggingface.co/kyutai/pocket-tts), 2026-10-21
- [Qwen/Qwen3-TTS-12Hz-0.6B-Base](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-0.6B-Base), 2026-01
- [OHF-Voice/piper1-gpl releases (v1.3.0: change licence to GPLv3)](https://github.com/OHF-Voice/piper1-gpl/releases), 2025
- [rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices), 2026-11-02
- [hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M), 2025-04-10
- [pyannote/speaker-diarization-community-1](https://huggingface.co/pyannote/speaker-diarization-community-1), 2025-09-29
- [nvidia/diar_streaming_sortformer_4spk-v2](https://huggingface.co/nvidia/diar_streaming_sortformer_4spk-v2), 2026-09-23
- [Roboflow: best open-source OCR models](https://blog.roboflow.com/best-open-source-ocr-models/), 2026-08
- [PaddleOCR-VL paper](https://arxiv.org/pdf/2510.14528), 2025-10
- [EU alternatives to OpenAI Whisper (2026)](https://eupicks.pages.dev/blog/eu-speech-to-text-whisper-alternatives), 2026
- [Gladia vs ElevenLabs](https://gladia.io/competitors/gladia-vs-elevenlabs), 2026
