# Domain-Specific-RAG-Chatbot
AI-powered chatbot for PDF question answering using Retrieval-Augmented Generation (RAG), Sentence Transformers, FAISS and Groq.
# Domain-Specific RAG Chatbot for PDF Question Answering

## Project Overview
This project is an AI-powered chatbot that allows users to upload PDF documents and ask questions based on their content.

It uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from uploaded documents and generate context-based answers.

## Technologies Used
- Python
- Google Colab
- Sentence Transformers
- FAISS Vector Database
- Groq LLM API
- PyPDF
- Gradio

## Key Features
- Upload multiple PDF documents
- Extract text from PDF files
- Split text into smaller chunks
- Generate text embeddings
- Store and search embeddings using FAISS
- Retrieve relevant document content
- Generate answers using an LLM
- Display source document and page information
- Interactive chatbot interface

## System Workflow
1. Upload PDF documents.
2. Extract text from each PDF.
3. Split extracted text into chunks.
4. Generate embeddings.
5. Store embeddings in FAISS.
6. Retrieve relevant chunks based on user questions.
7. Generate answers using the retrieved context.
8. Display answers with source information.
   ## System Architecture

![RAG Chatbot Architecture](architecture.png)

## How to Run
1. Open the notebook in Google Colab.
2. Install the required libraries.
3. Configure the required API access in the Colab environment.
4. Run the notebook cells in order.
5. Upload PDF documents.
6. Ask questions using the chatbot interface.

## Project Status
Core implementation completed and chatbot tested successfully.

## Team Project
Domain-Specific RAG Chatbot for PDF Question Answering
