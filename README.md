# USF Academic Advising Assistant (Private RAG)

A production-ready, privacy-preserving AI agent designed to help University of South Florida (USF) Computer Science students navigate advising, registration, and departmental resources.

## 🚀 The Architecture
This project implements a **Retrieval-Augmented Generation (RAG)** architecture that runs entirely locally for inference, ensuring that sensitive student data and queries never leave the local machine.

* **Orchestration:** Langflow
* **Vector Database:** DataStax Astra DB (Cloud-based storage with local 768-dim embeddings)
* **LLM (Reasoning):** Llama 3.1 (via Ollama)
* **Embeddings (Semantic Search):** Nomic-Embed-Text (via Ollama)



## 🛠️ Key Technical Features
* **Data Sovereignty:** By utilizing Ollama for local model hosting, this agent fulfills high standards for data privacy.
* **Grounded Responses:** Employs a "Stringify" Parser layer to map search results from the USF Undergraduate FAQ directly to the LLM context, virtually eliminating hallucinations.
* **Conversational Memory:** Integrated Message History component allows for natural follow-up questions (e.g., "Where is his office?" after asking about a specific advisor).

## 📋 Prerequisites
To run this flow, you will need:
1.  **Ollama** installed and running locally.
2.  **Llama 3.1** and **Nomic-Embed-Text** pulled:
    ```bash
    ollama pull llama3.1
    ollama pull nomic-embed-text
    ```
3.  A **DataStax Astra DB** account with a collection configured for **768 dimensions** (Cosine similarity).

## 📖 Usage
1.  Import the provided `.json` flow file into **Langflow**.
2.  Update the **Astra DB** component with your Application Token and Database ID.
3.  Upload the `CSE Undergraduate FAQ.docx` to the **Read File** component.
4.  Run the **Ingestion** path to index the data.
5.  Open the **Playground** and start chatting!

## ⚖️ License
Distributed under the MIT License. See `LICENSE` for more information.