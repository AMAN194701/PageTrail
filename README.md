# PageTrail

**Every answer has a source. Every source has a page.**

PageTrail is a source-grounded PDF question-answering project. Its goal is to let readers ask questions in plain language, get answers supported by their documents, and verify each claim on the cited page. It is designed for PDFs from any domain, including manuals, policies, reports, research papers, and course materials. The three university PDFs in `Data/pdfs/` are the initial development dataset.

Searching a PDF by keyword can miss passages that express the same idea in different words. Across several PDFs, it can also be hard to locate the passage that supports an answer. PageTrail will retrieve relevant passages, show where the evidence came from, and abstain when the available evidence cannot support an answer.

**Current status:** Phase 1 (foundation and architecture). The features below describe the planned application.

## Planned features

- Ask a question across a collection of PDFs in natural language.
- Retrieve relevant passages by meaning while retaining each passage's source and page.
- Answer from retrieved evidence and cite the original filename and page next to each supported claim.
- Explain when the available evidence is insufficient to answer.
- Evaluate retrieval, answer correctness, faithfulness, and hallucination with a repeatable set of questions.

## Proposed architecture

1. **Ingest.** Extract text page by page with PyMuPDF, then split it into chunks that retain document and page metadata.
2. **Index.** Use Sentence Transformers to embed the chunks and FAISS to index the vectors for semantic search.
3. **Answer.** Retrieve relevant chunks for each question. A language model uses those passages to draft an answer. PageTrail checks the cited evidence and abstains when it cannot support an answer.
4. **Evaluate and present.** Measure retrieval and answer quality independently. A Streamlit interface will show the answer and its sources.

The initial design uses CPU inference, a small embedding model, bounded context, and a local index to fit an 8 GB MacBook Air M1. The ingestion, retrieval, and answer-generation stages have separate inputs and outputs so each can be tested or replaced independently. [Architecture and data flow](docs/architecture.md)

## Technology stack

| Technology | Role | Phase |
| --- | --- | --- |
| Python | Project runtime | 1 |
| PyMuPDF | Read PDFs and extract page text | Dependency in 1, first use in 2 |
| Sentence Transformers | Generate text embeddings | 3 |
| FAISS (CPU) | Search a local vector index | 3 |
| Configurable language model | Generate answers from retrieved evidence | 4 |
| Python evaluation scripts | Measure retrieval and answer quality | 5 |
| Streamlit | Provide the user interface | 6 |

## Development phases

| Phase | Deliverable |
| --- | --- |
| 1. Foundation and architecture | Project layout, setup, dependency configuration, and architecture documentation |
| 2. PDF extraction and metadata-aware chunking | Page text and chunks traceable to the source PDF |
| 3. Embeddings and semantic retrieval | Sentence Transformers embeddings and a FAISS index |
| 4. RAG answer generation | Evidence-grounded answers, page-level citations, and abstention |
| 5. Evaluation | Retrieval quality, answer correctness, faithfulness, and hallucination measurements |
| 6. Streamlit interface, testing, and documentation | User interface, end-to-end checks, and usage documentation |

## Setup

Use Python 3.11 or later for Phase 1. Run these commands from the `PageTrail/` directory in a macOS terminal.

1. Create a virtual environment if `.venv/` is missing.

   ```sh
   python3 -m venv .venv
   ```

2. Activate it.

   ```sh
   source .venv/bin/activate
   ```

3. For a fresh environment, install the foundation dependency. If the active environment already satisfies `requirements.txt`, skip this step.

   ```sh
   python -m pip install -r requirements.txt
   ```

4. Verify the PyMuPDF import.

   ```sh
   python -c 'import pymupdf; print("PyMuPDF import OK")'
   ```

The import check is the Phase 1 smoke test. PDF processing begins in Phase 2.

## Project structure

```text
PageTrail/
├── .gitignore
├── README.md
├── requirements.txt
├── Data/
│   ├── pdfs/          # Original PDFs, including the three sample documents
│   └── processed/     # Future generated artifacts, excluded from Git
├── docs/
│   └── architecture.md
├── evaluation/       # Future evaluation cases and scripts
├── src/              # Future application code
└── tests/            # Future automated tests
```
