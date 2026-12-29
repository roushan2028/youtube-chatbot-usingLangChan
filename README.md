# YouTube RAG Chatbot

## Overview

This repository contains a Jupyter Notebook that demonstrates a Retrieval-Augmented Generation (RAG) chatbot for YouTube videos. You can ask questions about a video, and the chatbot uses relevant passages from its transcript to create an answer.

## Frameworks and tools

- **YouTube Transcript API** retrieves the video transcript.
- **LangChain** connects the text-splitting, embedding, retrieval, prompt, and model steps.
- **Ollama** runs the embedding and chat models locally: `nomic-embed-text` and `llama3.2:1b`.
- **FAISS** stores transcript chunk embeddings and searches for chunks relevant to a question.

## How it works

1. **Get the transcript:** The notebook uses `YouTubeTranscriptApi` to fetch English captions for the configured YouTube video ID.
2. **Prepare the text:** LangChain’s `RecursiveCharacterTextSplitter` divides the transcript into chunks of 1,000 characters, with 200 characters of overlap. Overlap helps preserve context between neighboring chunks.
3. **Create the vector store:** LangChain’s `OllamaEmbeddings` generates an embedding for each chunk using `nomic-embed-text`. `FAISS.from_texts` stores the chunks and their vectors for similarity search.
4. **Retrieve relevant context:** A LangChain retriever searches the FAISS index using similarity search and returns up to four relevant chunks for a question.
5. **Generate an answer:** The notebook formats the retrieved chunks as context and combines them with the question using a `PromptTemplate`. `ChatOllama` sends that prompt to `llama3.2:1b`, and `StrOutputParser` returns the response as text. The prompt tells the model to answer from the transcript context and say when it does not contain enough information.
6. **Connect the steps:** LangChain’s `RunnableParallel`, `RunnableLambda`, and `RunnablePassthrough` prepare the context and question, then pass them through the prompt and model as a chain.

The FAISS index is created in memory when the notebook runs; it is not saved as a persistent index.

## Requirements

- Python and Jupyter Notebook
- Ollama installed and running
- A YouTube video with accessible English captions

Install the Ollama models:

```bash
ollama pull nomic-embed-text
ollama pull llama3.2:1b
