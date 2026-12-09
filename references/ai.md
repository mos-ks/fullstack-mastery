# AI: LLM gateway, local serving, agents and MCP, RAG, evals, speech and vision

As of 2026-11. One file per decision; open only the ones the task needs. Each file holds the question, summary, recommendation with when to switch, every option (licence, hosting, pros and cons, best for, avoid if), traps and sources.

- [How apps reach models (LLM gateway)](ai/llm-gateway.md): Thin client module over official SDKs + OpenAI-compatible URL
- [Serving models locally](ai/local-serving.md): vLLM behind a proxy, apps call an alias
- [Agents, frameworks and tool protocols (MCP, A2A)](ai/agents-mcp.md): Plain code + provider SDK, typed outputs
- [Retrieval pipeline (RAG): parsing, chunking, embeddings, reranking](ai/rag-pipeline.md): Docling → structured chunks → Qwen3-Embedding → hybrid RRF → reranker
- [LLM evals, tracing and prompt management](ai/llm-evals-observability.md): OTel → Langfuse + eval suite in the repo gating merges
- [Speech (STT, TTS, diarization) and document vision/OCR](ai/speech-vision.md): faster-whisper; Chatterbox TTS; pyannote; PaddleOCR-VL
