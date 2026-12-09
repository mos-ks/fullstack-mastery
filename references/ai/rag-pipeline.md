# Retrieval pipeline (RAG): parsing, chunking, embeddings, reranking

AI decision, as of 2026-11. Back to the [AI index](../ai.md). Re-verify versions, licences and prices before committing.

*How should documents be parsed, chunked, embedded, retrieved and reranked, and when is RAG the wrong tool?*

Retrieval quality is mostly decided before the vector store: parse with layout awareness (Docling), chunk on the document's own structure so a chunk is a citable unit, embed with a strong multilingual open model (Qwen3-Embedding or harrier-oss), retrieve hybrid (dense + BM25), then rerank (Qwen3-Reranker). Measure on your own goldset; MTEB rank does not transfer to German legal or technical text. Skip RAG when the corpus fits in context or an agent can search it with tools. The store itself is covered in `search-vector`.

## Recommendation

- **Default:** Docling → structure-aware chunks with heading paths → Qwen3-Embedding (or harrier-oss-v1) → hybrid dense + BM25 with RRF → Qwen3-Reranker → top 5 to 10 under a token cap, all measured on a goldset
- **Runner-up:** bge-m3 (dense + sparse in one model) with bge-reranker-v2-m3, when you want one CPU-friendly multilingual stack
- **Switch when (most common):** Corpus fits in context → long context + caching; code or IDs → agentic search; scans → VLM OCR
- **Why:**
  - Recall is a coverage and parsing problem before a model problem: ingesting annexes and whole documents moves hit rates more than swapping embedders
  - Qwen3-Embedding and harrier-oss-v1 are the strongest permissively licensed multilingual embedders on MTEB Multilingual v2; bge-m3 remains a solid CPU option
  - Anthropic's contextual-retrieval study: context-prefixed chunks + BM25 + reranking cut failed retrievals by 67%
  - Cross-lingual retrieval: BM25 adds little and can hurt, so weight fusion per query type and measure on a goldset
- **Choose otherwise when:**
  - Corpus fits in context and answers are interactive on Claude → long context with prompt caching, no RAG
  - Code, logs, IDs, structured records → agentic search with grep/SQL/full-text tools
  - Scans or handwriting (batch records) → a VLM OCR (PaddleOCR-VL, olmOCR, or a vision LLM) with human review
  - Formula-heavy scientific PDFs → MinerU (check its licence terms)
  - No GPU, cloud-hosted product with a DPA → Cohere embed-v4 + Rerank 4 or Voyage-4 + rerank-2.5
  - Multimodal or on-device retrieval → EmbeddingGemma

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Docling (parsing)** | IBM-originated, LF AI & Data document converter: PDF, DOCX, PPTX, HTML, images to a structured document (layout, reading order, tables, formulas) and Markdown/JSON. | MIT (code); default models Apache-2.0 / CDLA-Permissive-2.0 / MIT | library | Default parser for PDFs and office documents in commercial products. | The source already has structure (HTML, XML, legal APIs); use the structure directly. |
| **MinerU (parsing)** | OpenDataLab's PDF-to-Markdown/JSON pipeline with VLM backend, strong on scientific papers, formulas and Chinese/English layouts. | MinerU Open Source License: Apache-2.0 plus terms (commercial licence above 100M MAU or USD 20M monthly revenue; online services must state they use MinerU); earlier versions AGPL-3.0 | library | Scientific/technical PDFs with many formulas. | You need a plain OSI licence on everything you ship. |
| **Marker (parsing)** | Datalab's PDF/document-to-Markdown converter built on Surya OCR, optional LLM-assisted mode. | Code GPL-3.0 historically (one source reports Apache-2.0 from v2, unconfirmed); model weights modified OpenRAIL-M: free for research, personal use and organisations under USD 5M funding/revenue, paid above | both | Personal and small-company projects converting books/papers to Markdown. | A client product above the licence threshold. |
| **Unstructured / LlamaParse / VLM OCR (parsing)** | Unstructured: open-source partitioners plus a hosted ETL platform. LlamaParse: LlamaIndex's hosted parser. VLM OCR: Mistral OCR, olmOCR, PaddleOCR-VL, Gemini/Claude vision on page images. | Unstructured Apache-2.0 (OSS) + proprietary platform; LlamaParse proprietary; olmOCR Apache-2.0; PaddleOCR-VL Apache-2.0; Mistral OCR proprietary API | both | Odd file types (Unstructured) or scanned/handwritten pages (VLM OCR). | Clean digital PDFs; Docling is enough and local. |
| **Structure-aware chunking (+ contextual headers)** | Chunk on the document's own units (article, section, paragraph, table, annex), prefix each chunk with its heading path, keep a parent pointer; fixed windows only for structureless prose. | n/a (technique; Docling HybridChunker implements it) | library | Legal, standards, manuals: anything with numbered structure. | Flat prose with no headings: 300 to 800-token windows with about 15% overlap. |
| **Open embedding models (local)** | Qwen3-Embedding 0.6B/4B/8B; microsoft/harrier-oss-v1 (0.6B to 27B); BAAI/bge-m3 (dense + sparse + ColBERT); google/embeddinggemma; multilingual-e5. | Qwen3-Embedding Apache-2.0; harrier-oss-v1 MIT; bge-m3 MIT; EmbeddingGemma Gemma terms; e5 MIT. Avoid jina-embeddings v3+/rerankers for commercial use (CC-BY-NC) | self-hosted | Default for any GDPR-sensitive or high-volume corpus. | No GPU and a huge corpus with a deadline; a hosted model may be cheaper in time. |
| **Hosted embedding and rerank APIs** | Cohere embed-v4 and Rerank 4, Voyage-4 and rerank-2.5 (MongoDB), OpenAI text-embedding-3, Gemini embedding, Mistral embed. | Proprietary services | hosted | Cloud-hosted products without a GPU, where the provider has a DPA and EU processing. | Data must stay on your hardware. |
| **Rerankers (local cross-encoders)** | Qwen3-Reranker 0.6B/4B/8B, BAAI/bge-reranker-v2-m3, mixedbread mxbai-rerank-v2. | Qwen3-Reranker Apache-2.0; bge-reranker-v2-m3 Apache-2.0; mxbai-rerank-v2 Apache-2.0; jina-reranker-v3.5 CC-BY-NC-4.0 (not for commercial use) | self-hosted | Every production RAG pipeline. | Corpus is tiny and top-5 recall is already near perfect on your goldset. |
| **Skip RAG: long context or agentic search** | Put the whole corpus in a 1M-token context (with prompt caching), or give an agent search tools (grep, SQL, full-text, file reads) and let it iterate. | n/a | both | Corpora under a few hundred thousand tokens, code, or structured data with good keys. | Large corpora, cross-lingual queries, local models with limited context, or strict per-answer citations at scale. |

## Pros and cons

- **Docling (parsing)** (Very active; v2.149.0 on 2026-11-08)
  - Pros: Keeps structure (headings, tables, page/bbox provenance) for citation-grade chunks · Fully local, permissive licences on code and default models · Hierarchical and hybrid chunkers built in; VLM pipeline option for hard pages
  - Cons: Slow on CPU for large scanned corpora; GPU helps · Handwriting and very complex layouts still need a VLM/OCR model
- **MinerU (parsing)** (Very active; 4.1 line in late 2026)
  - Pros: Top-tier accuracy on formulas and dense academic layouts · Now commercially usable for small companies after leaving AGPL
  - Cons: Custom licence with attribution duty for online services; some default weights reported without a licence tag · Heavier install (GPU, VLM backend)
- **Marker (parsing)** (Active; v2 in July 2026; hosted Datalab API)
  - Pros: Fast, good Markdown output, strong on books and papers · Hosted API if you don't want GPUs
  - Cons: Weight licence has a revenue cap; check before commercial use
- **Unstructured / LlamaParse / VLM OCR (parsing)** (Mature; VLM-based OCR leads 2026 parsing benchmarks (OmniDocBench, olmOCR-Bench))
  - Pros: Unstructured covers 60+ file types including email and HTML · VLM OCR handles scans and handwriting that layout pipelines miss
  - Cons: Hosted parsers send whole documents to a third party (GDPR) · VLM OCR can hallucinate text; keep a human check for regulated records
- **Structure-aware chunking (+ contextual headers)** (Established practice; Anthropic's contextual retrieval reported 49% fewer failed retrievals with contextual embeddings + BM25 and 67% with reranking added)
  - Pros: The chunk is the citation unit, so answers cite exact sections · Heading-path prefix gives each chunk the context it lost when cut out
  - Cons: Needs a parser that kept structure · LLM-generated contextual blurbs per chunk cost one call per chunk at ingest
- **Open embedding models (local)** (harrier-oss-v1 leads MTEB Multilingual v2 at 74.3 (27B, vendor-reported, October 2026 snapshot); Qwen3-Embedding-8B 70.58)
  - Pros: Data never leaves the box; no per-token cost · 32K context, Matryoshka dimensions (Qwen3), instruction-aware queries · vLLM pooling runner, TEI, llama.cpp or fastembed serve them
  - Cons: Big variants need GPU time; re-embedding a corpus on model change · Leaderboard averages hide German and domain gaps
- **Hosted embedding and rerank APIs** (Mature; voyage-4 family January 2026 ($0.02 to $0.12 per M tokens); Cohere Rerank 4 about $2 to $2.50 per 1,000 searches; Voyage rerank-2.5 $0.05 per M tokens (third-party price checks, October 2026))
  - Pros: No GPU; strong multilingual quality; Cohere and Mistral offer EU/private deployments
  - Cons: Every chunk and query goes to a third party; vendor lock-in on the vector space (re-embed to switch) · Model deprecations force re-indexing
- **Rerankers (local cross-encoders)** (Mature; vLLM serves Qwen3-Reranker via `/v1/rerank` and `/score`)
  - Pros: Typically the single biggest precision gain after hybrid retrieval · Small models run on CPU
  - Cons: Adds 50 to 300 ms per query; cap candidates at 50 to 100
- **Skip RAG: long context or agentic search** (Mainstream in 2026: Claude Opus/Sonnet 5.5 have 1M context; coding agents use tool search instead of vector indexes)
  - Pros: No ingestion pipeline, no stale index, no chunking errors · Agentic search handles identifiers, code and exact strings better than embeddings
  - Cons: Long context costs per call and is slow locally (1.5 to 1.9k tok/s prefill on a GB10-class box: about a minute for 100K tokens) · Agentic search costs several calls and needs a capable model; weak on paraphrase across languages

## Traps

- Fixed-size chunking of structured documents: splits tables and clauses, destroys citations.
- Mismatched query/document prefixes or instructions between indexing and querying; recall degrades silently.
- Thresholding raw cosine similarity (e5 scores bunch into 0.75 to 0.87); rank first, then apply a floor.
- Choosing an embedder by MTEB average; build a 50 to 200-question goldset in your language and domain and measure recall at k and MRR.
- Using CC-BY-NC models (jina-embeddings v3+, jina-reranker-v3.5) in a commercial product.
- Not tracking the embedded fraction of the corpus; a partial backfill makes half the corpus invisible.
- A thin re-parse overwriting a good stored parse; keep the better one.
- pgvector HNSW caps at 2,000 dimensions (halfvec 4,000); truncate Matryoshka embeddings accordingly.
- Sending documents to hosted parsers or embedders without a DPA when they contain personal data.
- Answer citations parsed from model text instead of built from retrieved chunk ids.

## Sources

- [Docling releases](https://github.com/docling-project/docling/releases), 2026-11-08
- [Docling LICENSE (MIT)](https://github.com/docling-project/docling/blob/main/LICENSE), 2026-11
- [MinerU LICENSE](https://github.com/opendatalab/MinerU/blob/master/LICENSE.md), 2026-11
- [Marker repository](https://github.com/datalab-to/marker), 2026
- [OmniDocBench (CVPR 2025) and leaderboard](https://github.com/opendatalab/OmniDocBench), 2026
- [PaddleOCR-VL paper (olmOCR-Bench results)](https://arxiv.org/pdf/2510.14528), 2025-10
- [Anthropic: Introducing Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval), 2024-09
- [Qwen3-Embedding model card](https://huggingface.co/Qwen/Qwen3-Embedding-8B), 2025-06
- [microsoft/harrier-oss-v1-0.6b model card](https://huggingface.co/microsoft/harrier-oss-v1-0.6b), 2026
- [MTEB leaderboard](https://huggingface.co/spaces/mteb/leaderboard), 2026-11
- [MMTEB paper](https://arxiv.org/abs/2502.13595), 2025-02
- [Cohere vs Voyage vs BGE reranker cost comparison](https://www.beri.net/article/cohere-vs-voyage-vs-bge-reranker-per-search-vs-per-token-cost-2026), 2026-10
- [Qwen3-Reranker model card](https://huggingface.co/Qwen/Qwen3-Reranker-4B), 2025-06
- [vLLM scoring/rerank models docs](https://docs.vllm.ai/en/latest/models/pooling_models/), 2026-11
