# SmartDoc AI

An intelligent Retrieval-Augmented Generation (RAG) system designed to retrieve relevant information from academic PDF documents and generate context-grounded answers with page references.

## Project Overview

SmartDoc AI explores how Retrieval-Augmented Generation can improve question answering over academic documents.

The project uses an academic AI course book as its knowledge source. It implements and compares multiple retrieval strategies, then uses a Large Language Model (LLM) to generate answers grounded in retrieved document passages.

## Objectives

- Extract and preprocess text from PDF documents.
- Split documents into meaningful chunks.
- Generate semantic embeddings and store them in a vector database.
- Implement and evaluate dense and hybrid retrieval.
- Improve retrieval using query rewriting and reranking.
- Generate context-grounded answers with page citations.
- Evaluate generated answers using an LLM-based judge.

## RAG Pipeline

1. **Document Loading:** Extract text from the academic PDF.
2. **Text Preprocessing:** Clean extracted text and remove unnecessary content.
3. **Chunking:** Split text into overlapping chunks while preserving page metadata.
4. **Embedding Generation:** Convert chunks into vector representations.
5. **Vector Storage:** Store embeddings in ChromaDB.
6. **Retrieval:** Retrieve relevant chunks using dense and hybrid search.
7. **Reranking:** Reorder retrieved passages using a cross-encoder.
8. **Generation:** Generate answers using the retrieved context.
9. **Evaluation:** Evaluate retrieval performance and answer quality.

## Technologies Used

| Component | Technology |
|---|---|
| Programming Language | Python |
| Development Environment | Jupyter Notebook |
| PDF Processing | PyMuPDF |
| Text Splitting | LangChain |
| Embedding Model | sentence-transformers/all-MiniLM-L6-v2 |
| Vector Database | ChromaDB |
| Keyword Retrieval | BM25 |
| Reranking | cross-encoder/ms-marco-MiniLM-L-6-v2 |
| LLM Provider | Groq |
| Evaluation | Retrieval Metrics and LLM-as-a-Judge |

## Dataset

The knowledge source is the CS433 Selected Topics in Artificial Intelligence course book.

- Format: PDF
- Pages: 169
- Processed text chunks: 359
- Chunk size: 1,000 characters
- Chunk overlap: 150 characters

The source PDF is not included in this public repository.

## Retrieval Experiments

Three retrieval configurations were compared:

1. **Dense Retrieval:** Semantic search using document embeddings.
2. **Hybrid Retrieval:** Combines dense retrieval and BM25 using Reciprocal Rank Fusion (RRF).
3. **Hybrid + Query Rewriting + Reranking:** Enhances retrieval through manually rewritten queries and cross-encoder reranking.

### Retrieval Evaluation Results

| Retrieval System | Hit@5 | Precision@5 | Recall@5 | MRR |
|---|---:|---:|---:|---:|
| Dense Retrieval | 0.75 | 0.25 | 0.5625 | 0.5833 |
| Hybrid Retrieval | 0.50 | 0.15 | 0.4167 | 0.3333 |
| Hybrid + Rewriting + Reranking | 1.00 | 0.25 | 0.7292 | 0.8333 |

**Note:** Retrieval metrics were calculated using a manually reviewed ground-truth set of four questions. These results are preliminary and should not be considered a comprehensive benchmark.

## Answer Generation Evaluation

The answer generation component was evaluated using an LLM-as-a-Judge approach.

| Metric | Average Score |
|---|---:|
| Faithfulness | 4.92 / 5 |
| Relevance | 5.00 / 5 |

- Number of evaluated questions: 12
- 11 out of 12 answers received a faithfulness score of 5.
- All 12 answers received a relevance score of 5.

These scores represent automated LLM-based evaluations and are not a substitute for independent human assessment.

## Project Structure

```text
SmartDoc-AI/
│
├── experiments/
│   ├── data/                         # Local source PDF (not committed)
│   ├── SmartDoc_AI.ipynb
│   ├── baseline_evaluation.csv
│   ├── baseline_summary.csv
│   ├── evaluation_dataset.json
│   ├── retrieval_results.json
│   ├── retrieval_system_comparison.csv
│   ├── retrieval_system_summary.csv
│   └── rewritten_queries.json
│
├── .gitignore
├── README.md
└── .env                              # Local API key (not committed)
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/amrkhaled100/SmartDoc-AI.git
cd SmartDoc-AI
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

### 3. Install Dependencies

Install the required packages used in the notebook, including:

```bash
pip install pymupdf langchain langchain-text-splitters sentence-transformers chromadb rank-bm25 python-dotenv groq pandas numpy tqdm
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Never commit your actual API key.

### 5. Add the Source PDF

Place the course PDF in:

```text
experiments/data/CS433_AI_Book.pdf
```

The source PDF is excluded from Git and must be provided locally.

### 6. Run the Notebook

Open:

```text
experiments/SmartDoc_AI.ipynb
```

Run the notebook cells sequentially.

## Future Improvements

- Build a professional web interface using Next.js.
- Support uploading and processing multiple PDF documents.
- Add conversational memory for follow-up questions.
- Expand the retrieval evaluation dataset.
- Perform human evaluation of generated answers.
- Add document management and source visualization.

## Current Status

The current implementation focuses on the RAG pipeline, retrieval experiments, answer generation, and evaluation in a Jupyter Notebook.

The Next.js frontend and additional production features are planned future improvements.