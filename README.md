Azure AI Search + Copilot Studio: Citation‑Ready Policy Assistant
This repository contains a working implementation of a retrieval‑based Copilot Studio agent that produces grounded answers with clean citations, using:

Azure Blob Storage for PDF policies
Azure AI Search for:

Chunking
Document skillsets
Semantic Ranking
Metadata mapping

Copilot Studio, using:
HTTP Retrieval
Custom Generative Prompting
Grounded answer assembly
Clean file‑level citations

Azure AI Search Components
Index (policy-citations-chunk-index.json)
Defines the searchable fields including content, source_file, and page.
Skillset (policy-citation-skillset.json)
Uses text splitting to chunk PDFs into page‑level segments.
Indexer (policy-doc-chunk-indexer.json)
Runs the ingestion pipeline from Blob → Index.

Copilot Studio Components
1. Flow (GetPolicyAnswerWithCitations.json)

Implements:
HTTP call to Azure AI Search
Chunk extraction
Custom grounding prompt
Answer synthesis + citation formatting

Custom Prompt (custom-prompt.md)
Summarise using ONLY the retrieved chunks; always cite the original source file.

2. Topic (AskPolicyQuestions.yml)
Entry point for users interacting with the Copilot.

Sample Semantic Query
See: azure-search/sample-queries/sample-semantic-query.json

Setup Instructions:
Creating variables
Adding the HTTP node
Binding search results
Prompt chaining for citations

Process Flow
See Process_Flow_v1.png

Status
This project is ready to clone and deploy for:
HR policy copilots
Compliance Q&A
Document lookup copilots
Internal enterprise copilots needing grounded, auditable answers