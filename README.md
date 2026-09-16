# MG-Retriever: Explainable Arabic Medical Graph-RAG

MG-Retriever is an **explainable and reliability-oriented Graph-RAG framework for Arabic medical question answering**, developed using the **Arabic Healthcare Dataset (AHD)**.

The system constructs a medical knowledge graph from Arabic question-answer data, combines **lexical, vector, and graph retrieval**, generates grounded Arabic answers, and verifies generated claims against retrieved evidence before producing the final response.

> Research prototype only. It is not intended to replace professional medical advice.

## Pipeline

```text
AHD Dataset
   ↓
Data Preprocessing & Chunking
   ↓
Medical Entity Extraction
   ↓
Relation Extraction & Validation
   ↓
Neo4j Knowledge Graph
   ↓
Multilingual E5 Embeddings & Vector Indexes
   ↓
Arabic Query Understanding & Entity Linking
   ↓
Hybrid Retrieval
   ├── Lexical Retrieval
   ├── Vector Retrieval
   └── Graph Retrieval
   ↓
Reranking & Evidence Assembly
   ↓
Grounded Answer Generation
   ↓
Claim Extraction & Verification
   ↓
Hallucination Mitigation
   ↓
Reliability Scoring
   ↓
Explainable Final Answer
```

## Main Features

- Arabic medical text preprocessing and normalization
- LLM-based medical entity and relation extraction
- Provenance-aware knowledge graph construction with Neo4j
- Multilingual E5 semantic embeddings
- Hybrid lexical, vector, and graph retrieval
- Arabic query analysis and entity linking
- Evidence-aware answer generation
- Atomic claim verification
- Unsupported-claim removal and abstention
- Reliability scoring and source citations
- Explainable output with supporting evidence and graph relations

## Knowledge Graph

The graph represents three main types of information:

- **MedicalEntity** — canonical diseases, symptoms, treatments, and tests
- **EvidenceMention** — occurrences of medical entities in source records
- **QARecord** — original AHD question-answer records

Validated medical relations connect entities while provenance links preserve the source evidence used to construct the graph.

## Evidence Policy

MG-Retriever distinguishes between content useful for **retrieval** and content that can actually support a medical claim.

- Question-origin text can help retrieve relevant records.
- Answer-origin text can support generated claims.
- Validated graph relations can support generated claims.
- Question-origin text is never treated as factual medical evidence.

This prevents statements appearing inside user questions from being incorrectly reused as medical facts.

## Tech Stack

- **Python**
- **Neo4j**
- **Sentence Transformers**
- **intfloat/multilingual-e5-base**
- **Groq API**
- **Docker**
- **LLMs for entity extraction, relation validation, query understanding, and generation**

## Repository Structure

```text
.
├── run.py
├── build_qa_index.py
├── docker-compose.yml
├── requirements.txt
├── .env.example
└── src/
    ├── step01_*   # Sampling & preprocessing
    ├── step02_*   # Chunking
    ├── step03_*   # Entity extraction
    ├── step04_*   # Relation extraction
    ├── step05_*   # Graph construction
    ├── step06_*   # Embeddings & vector indexes
    ├── step08_*   # Query understanding
    ├── step09_*   # Hybrid retrieval
    ├── step10_*   # Reranking
    ├── step11_*   # Evidence construction
    ├── step12_*   # Answer generation
    ├── step13_*   # Claim extraction
    ├── step14_*   # Claim verification
    ├── step15_*   # Hallucination mitigation
    ├── step16_*   # Reliability scoring
    └── step17_*   # Explainable output
```

## Setup

```powershell
git clone https://github.com/Soni-KR/Explainable-G-RAG-Arabic-Medical-QA.git
cd Explainable-G-RAG-Arabic-Medical-QA

py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1

python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Configure your `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
NEO4J_PASSWORD=your_neo4j_password
```

## Run

Once the Neo4j graph and vector indexes are available:

```powershell
python run.py --query "ما علاج الربو؟"
```

To inspect retrieval and evidence without generating an answer:

```powershell
python run.py --query "ما علاج الربو؟" --context-only
```

## Dataset

This project uses the **Arabic Healthcare Dataset (AHD)**.

The dataset itself is not redistributed in this repository.

## Research

This repository contains the implementation of:

**MG-Retriever: An Explainable and Reliability-Oriented Graph-RAG Framework for Arabic Medical Question Answering**

The main goal is to make Arabic medical RAG systems more **grounded, traceable, and reliable** by combining structured retrieval with post-generation claim verification.

## Disclaimer

This project is intended for **research and educational purposes only**. Generated answers have not been clinically validated and should not be used as a substitute for professional medical advice.
