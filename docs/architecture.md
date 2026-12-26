# PageTrail architecture

PageTrail will answer questions against a collection of PDFs and link each factual claim to its supporting page. The same document and evidence formats will serve any domain. This document describes the proposed design for Phases 2–6. The [project README](../README.md) describes the Phase 1 setup and full roadmap.

## Data flow

```text
Indexing, when PDFs or index settings change
PDFs -> page text -> chunks with page metadata -> embeddings -> FAISS index
                               |                                   |
                               +------------ chunk store ---------+

Answering, for each question
Question -> query embedding -> FAISS search -> evidence passages
                                                     |
                                                     v
                                   answer generation and citation checks
                                                     |
                                                     v
                                    cited answer or reason for abstention
```

Indexing runs separately from answering so queries can reuse the processed chunks and vectors. `Data/pdfs/` is the source of record. `Data/processed/` is reserved for rebuildable artifacts such as chunk records, a FAISS index, and its manifest.

## Module boundaries

| Component | Inputs | Outputs |
| --- | --- | --- |
| PDF extraction | Source PDF and document identifier | Ordered page records with text and extraction status |
| Chunking | Page records and chunk settings | Chunks with stable identifiers and source metadata |
| Embedding and indexing | Chunks and embedding configuration | Local FAISS index, vector-to-chunk mapping, and manifest |
| Retrieval | Question, index, and chunk records | Ranked evidence with scores and page metadata |
| Answering and citations | Question and bounded set of evidence passages | Answer with verified source references or abstention with a reason |
| Evaluation | Labeled cases and outputs from retrieval and answering | Per-case results and aggregate metrics |
| Interface | User question and answer result | Answer, cited pages, or abstention message |

Evaluation will call retrieval and answering directly. The Streamlit layer will call the same answering workflow.

## PDF processing and metadata-aware chunking

- **Extraction.** Open each PDF read-only with PyMuPDF and extract text in physical page order. Record an extraction status for empty or unreadable pages, including pages that appear to contain only images. Inspect text quality before choosing cleanup rules. Optional OCR can be evaluated separately if scanned PDFs limit coverage.
- **Page metadata.** Store a `document_id`, the filename and relative source path, the one-based physical `page_number`, and the page text. The physical page number is the PDF viewer position, which can differ from the number printed on the page. Track a content fingerprint so a changed source triggers reprocessing.
- **Chunk boundaries.** Prefer paragraph or sentence boundaries within a single page. Apply limited overlap within that page when a section needs multiple chunks. Choose the chunk length using the embedding model's input limit and tune it against retrieval results.
- **Chunk metadata.** Each chunk carries its `chunk_id`, document ID, filename, relative path, page number, and text. Assign chunk IDs deterministically for the same source version and chunk settings. Use this metadata to resolve citations even if retrieval returns chunks in a different order.

## Embeddings and FAISS retrieval

Use a compact Sentence Transformers model on CPU. Embed chunks in small batches and reuse their vectors across queries. Encode questions with the same model and compatible settings. The initial FAISS index will use exact inner-product search over normalized vectors, which gives cosine similarity scores and is simple to evaluate on a small collection.

Persist the index alongside a vector-to-chunk mapping and a manifest recording the source fingerprints, chunk settings, and embedding model identifier and revision. Load a matching set of artifacts, and rebuild it when its inputs change. For each question, retrieve the top *k* chunks, resolve their text and source metadata, and cap the evidence sent to the model. Tune *k* and any relevance threshold on validation cases. Similarity scores are ranking signals and need empirical calibration before they can inform abstention.

## Answer generation, citations, and abstention

Pass the question and retrieved passages to the language model with a short evidence ID for each passage. The model should answer from the supplied passages and return the evidence IDs supporting each factual claim. The answer layer will reject unknown IDs, resolve valid IDs to stored source metadata, and check whether each claim follows from its cited text before presenting it. Claims that fail this check should be revised or dropped. Display the filename and page beside each supported claim, for example `reference.pdf, p. 4`. Use labeled evaluation cases to measure how often the evidence check catches unsupported claims.

If retrieval finds too little relevant evidence or the supplied passages cannot support the requested answer, explain that PageTrail could not find enough evidence in the PDFs. If a question has independently answerable parts, cite the supported parts and identify the gaps. When cited sources conflict, describe the conflict with both citations and abstain from resolving it unless the evidence supports a resolution.

Keep model access behind a small interface that accepts the question and evidence and returns a structured result. Start by evaluating a small quantized local model on the M1. Bound the prompt length and measure peak memory and latency before selecting a model. A hosted backend may be added later as an explicit opt-in because it would receive retrieved document text.

## Evaluation strategy

Build a labeled set of questions with expected answers, supporting document and page pairs, and explicit unanswerable cases. Include paraphrases, questions needing evidence from multiple pages, and plausible questions whose answers are absent. Start with the three supplied PDFs and add examples from other domains as the collection grows. Use separate validation and held-out test cases so threshold and prompt tuning do not affect the final measurement.

| Quality dimension | Measurement |
| --- | --- |
| Retrieval quality | On answerable cases, measure Recall@k over labeled evidence pages and reciprocal rank of the first correct page. |
| Answer correctness | Compare the answer with the reference using a rubric that credits supported paraphrases and records missing facts. |
| Faithfulness and citations | Review whether each factual claim is supported by its cited passages and whether the displayed citation identifies the correct document and page. |
| Hallucination | Track the proportion of factual claims that are unsupported or contradicted by source evidence. |
| Abstention | Track correct abstentions on unanswerable cases and false abstentions on answerable cases. |

Save retrieved IDs, scores, answer text, citations, and model and index settings with each run. Comparing these outputs helps distinguish missed evidence from incorrect generation and makes regressions easier to reproduce.

## Resource choices

Use a local, CPU-only index and one compact embedding model with small batches. Keep artifacts on disk so the embedding model can be released after retrieval if model memory becomes a bottleneck. Record runtime and peak memory with the quality metrics as the collection grows. PyMuPDF is the only Phase 1 dependency. Later phases will add packages as their components are implemented.
