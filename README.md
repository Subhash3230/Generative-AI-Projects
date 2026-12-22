# 🤖 PDF-Based Question Answering System using RAG

## 📌 Project Overview

This project implements a Retrieval-Augmented Generation (RAG) based Question Answering System using Python, LangChain, FAISS, Hugging Face Embeddings, and Google Gemini.

The system extracts information from PDF documents, converts the content into vector embeddings, stores them in a FAISS vector database, and retrieves relevant information to generate context-based answers using Google's Gemini LLM.

## 🎯 Objectives

- Build a document-based Question Answering System.
- Understand Retrieval-Augmented Generation (RAG).
- Extract and process PDF documents.
- Generate text embeddings using Hugging Face.
- Store and retrieve document embeddings using FAISS.
- Integrate Google Gemini for answer generation.

## 🛠️ Technologies Used

- Python
- LangChain
- Google Gemini API
- FAISS Vector Database
- Hugging Face
- Sentence Transformers
- Jupyter Notebook

## ⚙️ Project Workflow

1. **PDF Loading:** Load PDF documents using PyPDFLoader.
2. **Text Splitting:** Split document content into smaller chunks using RecursiveCharacterTextSplitter.
3. **Embedding Generation:** Generate embeddings using the all-mpnet-base-v2 model.
4. **Vector Database:** Store document embeddings in FAISS.
5. **Similarity Search:** Retrieve the top 3 relevant document chunks based on the user's question.
6. **Prompt Engineering:** Prepare a prompt using the retrieved context.
7. **LLM Integration:** Send the prompt to Google Gemini.
8. **Answer Generation:** Generate answers based on the retrieved PDF content.

## 📦 Libraries Required

```bash
pip install langchain-community langchain-text-splitters langchain-huggingface faiss-cpu sentence-transformers google-genai python-dotenv pypdf
```

## 🚀 How to Run

1. Clone this repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Install the required dependencies.

3. Place your PDF document (`tcss.pdf`) in the notebook's working directory.

4. Open the Jupyter Notebook.

```bash
jupyter notebook
```

5. Open `PDF_Question_Answering_using_RAG.ipynb`.

6. Provide your Google Gemini API key when prompted.

7. Run the notebook cells sequentially.

## 🔐 API Configuration

This project uses the Google Gemini API.

Get an API key from Google AI Studio:

https://aistudio.google.com/apikey

Never upload your API key or other credentials to GitHub.

## 📊 Example Question

**Question:** What is the revenue of TCS in the last year?

The system retrieves relevant information from the PDF and generates an answer using Google Gemini.

## 👨‍💻 Author

**Subhash Mancha**

B.Tech – Computer Science and Engineering (Data Science)

