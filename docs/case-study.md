# DocIntel case study

A reviewer needs to answer a question across policy, finance, and supplier documents and show where the answer came from. DocIntel keeps the answer, ranking signals, and supporting text together in one workspace. The bundled corpus is illustrative and includes a sample regulatory brief, a board report, and a vendor agreement.

## Engineering decisions

- **Retain provenance during chunking.** Overlapping chunks carry document IDs, headings, and character offsets. The viewer uses those offsets to highlight the source passage when a user opens a citation.
- **Rank passages with two lightweight signals.** BM25 and TF-IDF cosine measure term overlap differently. Reciprocal rank fusion combines their rankings without requiring comparable raw scores or a model download.
- **Keep extractive synthesis available offline.** The sample workflow needs no account or API key. The optional provider can receive the query and retrieved excerpts. Its numbered references must point to retrieved passages. Users can inspect the passage to judge whether it supports the claim.

## Review the implementation

Start with [chunker.ts](../src/engine/chunker.ts), [retrieval.ts](../src/engine/retrieval.ts), and [synthesizer.ts](../src/engine/synthesizer.ts). The [engine tests](../src/engine/__tests__) cover offset binding, ranking, and provider fallback. The PDF path extracts embedded text, so scanned documents need text extraction before ingestion.
