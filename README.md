# Advanced-RAG-Aadhaar-Document-Assistant
Advanced Retrieval-Augmented Generation system using BM25, FAISS, Hybrid Search, Cross-Encoder Reranking, RRF, and a local Hugging Face LLM.
<img width="509" height="2268" alt="image" src="https://github.com/user-attachments/assets/a334fc42-10dd-4531-9824-ed672ad67fc3" />
Advanced RAG Aadhaar Document Assistant
Project Overview
This project implements an advanced Retrieval-Augmented Generation (RAG) system using an Aadhaar acceptable-documents PDF.

The objective is to retrieve relevant information from documents and generate context-based answers using a local LLM.

Technologies Used
Python
Jupyter Notebook
PyPDF
PDFPlumber
Sentence Transformers
FAISS
BM25
Reciprocal Rank Fusion
Cross-Encoder Reranking
Hugging Face Transformers
FLAN-T5
RAG Pipeline
PDF Data Extraction
Text Cleaning
Document Chunking
Sentence Embeddings
FAISS Vector Search
BM25 Keyword Search
Hybrid Retrieval
Reciprocal Rank Fusion
Cross-Encoder Reranking
Context Retrieval
Local LLM Answer Generation
Evaluation
The project evaluates retrieval performance using:

Hit Rate
Mean Reciprocal Rank (MRR)
Additional evaluation of answer faithfulness is planned.

Example Questions
Can a passport be used for Aadhaar enrolment?
Which documents are accepted as proof of address?
Can an electricity bill be used?
What documents can OCI cardholders submit?
Running the Project
Clone or download this repository.
Install dependencies using requirements.txt.
Download the appropriate source PDF.
Update the PDF path in the notebook.
Open the notebook in Jupyter.
Run cells in sequence.
Project Status
Advanced retrieval pipeline implemented. Local LLM integration and grounded answer generation are being developed and tested.

Author
Naveen Kumar
