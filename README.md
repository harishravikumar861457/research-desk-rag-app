# Research Desk – AI-Powered RAG Application

## Project Overview
Research Desk is an AI-powered document question-answering application built using Retrieval-Augmented Generation (RAG). It allows users to upload documents and ask questions based on their content. The application uses Groq LLMs and semantic search to generate relevant answers from uploaded documents.

## Features
- Upload documents in PDF, DOCX, TXT, MD, CSV, and IPYNB formats.
- Ask questions based on uploaded documents.
- AI-powered answers using Groq LLM.
- Semantic search and BM25-based retrieval.
- Relevant evidence passages for answers.
- Chat history and downloadable conversations.
- Simple and user-friendly Streamlit interface.

## Technologies Used
- Python
- Streamlit
- Groq API
- FastEmbed
- NumPy
- PyPDF
- Python-docx

## Installation

1. Clone the repository:

   `git clone https://github.com/harishravikumar861457/research-desk-rag-app.git`

2. Open the project folder:

   `cd research-desk-rag-app`

3. Install the required dependencies:

   `pip install -r requirements.txt`

## API Configuration

1. Get your Groq API key from https://console.groq.com/keys
2. Run the application and enter your API key in the sidebar.

Keep your API key private. Do not upload it to GitHub.

## Run the Application

```bash
streamlit run rag_app.py
```

Open the local URL displayed in the terminal, usually:

`http://localhost:8501`

## Project Objective
The main objective of this project is to make document-based information retrieval easier by combining AI-powered question answering with Retrieval-Augmented Generation.

## Author
Harish Ravi Kumar

## License
This project is developed for educational purposes.
