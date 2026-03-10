# RAG-Based Financial Analysis Assistant

## Project Overview
This project is a sophisticated AI-powered financial analysis workstation built with **LangChain**, **Streamlit**, and **Google's Gemini API**. It utilizes Retrieval-Augmented Generation (RAG) to accurately extract, analyze, and cross-reference data from complex financial documents (e.g., SEC 10-K filings). 

The system is specifically optimized to prevent "hallucinations" in financial reporting by strictly grounding its answers in the provided context.

## Core Technologies
* **Framework:** LangChain & Streamlit
* **LLM Engine:** `gemini-2.5-flash-lite` (Optimized for high throughput and logical reasoning)
* **Embedding Model:** `gemini-embedding-1.0`
* **Vector Store:** FAISS (Facebook AI Similarity Search)

## Prerequisites
Before running the application, ensure you have the following installed:
* Python 3.8 or higher
* A valid **Google Gemini API Key**

## Setup & Installation

**1. Unzip the project folder and navigate to the directory:**
Open your terminal (Mac/Linux) or Command Prompt (Windows) and navigate to the project root folder:
```bash
cd path/to/CHATBOT-AIEB-MAIN
#2. Install required dependencies:Run the following command to install all necessary Python libraries:
pip install -r requirements.txt
#3. Configure your API Key (CRITICAL STEP):
#For security reasons, the API key has been removed from the source code. You must insert your own Google API Key to run the Gemini model.

#Open chat_with_pdf_gemini_with_history.py in your code editor.

#Locate the following line near the top of the file:
#GOOGLE_API_KEY = "YOUR_API_KEY_HERE"

#Replace "YOUR_API_KEY_HERE" with your actual API key.

#Running the ApplicationOnce the dependencies are installed and the API key is configured, start the Streamlit web interface by running:
streamlit run chat_with_pdf_gemini_with_history.py
#This will automatically open the chatbot interface in your default web browser.
#Testing the SystemYou can test the system using the provided sample document located in the folder: Amazon-2024-Annual-Report (5).pdf. Drag and drop this PDF into the web interface and try asking complex financial questions (e.g., cross-statement analysis between Net Income and Operating Cash Flow).