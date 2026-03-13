# Financial Multi-Document RAG Chatbot (Powered by Gemini & LangChain)

A robust, Retrieval-Augmented Generation (RAG) chatbot built with Streamlit, LangChain, and Google Gemini API. This application allows users to upload multiple financial documents (e.g., SEC 10-K Annual Reports) and perform complex, cross-document comparative analysis using advanced vector search techniques.

## Key Features

* Multi-PDF Processing: Seamlessly upload and process multiple PDF documents simultaneously.
* Advanced RAG Architecture: Utilizes FAISS for fast vector similarity search and LangChain's MMR (Maximum Marginal Relevance) to eliminate "Retrieval Domination" (ensuring chunks are drawn evenly across all uploaded documents).
* Conversational Memory: Retains chat history within the session, allowing for follow-up questions and contextual analysis.
* Financial Data Optimized: Specifically tuned parameters (k=15, lambda_mult=0.3) to handle dense financial reports (tested on Amazon, Microsoft, and Alphabet 10-K filings).
* Interactive UI: Clean, user-friendly web interface powered by Streamlit.

## Tech Stack

* Frontend: [Streamlit](https://streamlit.io/)
* LLM & Embeddings: [Google Gemini API](https://ai.google.dev/) (gemini-pro)
* Orchestration: [LangChain](https://python.langchain.com/)
* Vector Database: [FAISS](https://github.com/facebookresearch/faiss) (Facebook AI Similarity Search)
* Document Parsing: PyPDFLoader & RecursiveCharacterTextSplitter

## Installation & Setup

### 
1. Clone the repository
```bash
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>
### 2.Create a virtual environment (Recommended)
python -m venv chatbot_env
source chatbot_env/bin/activate  # On Windows use: chatbot_env\Scripts\activate

### 3. Install dependencies
pip install -r requirements.txt

### 4. Set up your API Key
Create a .env file in the root directory and add your Google Gemini API key:
GOOGLE_API_KEY="your_api_key_here"

### 5. RUN
streamlit run chat_with_pdf_gemini_with_history.py
