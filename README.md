# PDF Chatbot with Local Ollama + Qdrant

A Streamlit-based PDF chatbot that:
- uploads a PDF
- splits it into chunks
- stores embeddings in Qdrant
- answers questions from the PDF using local Ollama

## Tech Stack
- Streamlit
- LangChain
- Qdrant
- Ollama
- PyPDF

## Models Used
- LLM: `qwen2.5:3b`
- Embeddings: `nomic-embed-text`

## Setup

### 1. Create virtual environment
```bash
python -m venv venv
venv\Scripts\activate