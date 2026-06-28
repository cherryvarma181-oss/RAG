This project is a **Retrieval-Augmented Generation (RAG) based AI-powered document question-answering system** that enables users to interact with their own documents using natural language. Instead of relying solely on a language model's pre-trained knowledge, the application retrieves relevant information directly from uploaded documents and uses it to generate accurate, context-aware responses. This significantly reduces hallucinations and ensures that answers remain grounded in the provided content.

The application consists of two primary components: a **Python Flask backend** and a **responsive web frontend**.

### Backend (Python + Flask)

The backend exposes three REST API endpoints that handle the complete document processing and AI workflow:

* **`/upload`** – Accepts PDF and TXT files uploaded by users. The documents are parsed, segmented into manageable chunks, converted into vector embeddings using **Sentence Transformers**, and indexed with **LlamaIndex** for efficient semantic retrieval.

* **`/ask`** – Receives user questions, performs semantic similarity search on the indexed documents to retrieve the most relevant chunks, and sends the retrieved context along with the user's query to **Google Generative AI (Gemini)**. The model generates responses that are grounded in the uploaded documents rather than relying on general knowledge.

* **`/rewrite`** – Allows users to rewrite previously generated answers in a different tone or style, such as making the response more professional, concise, detailed, beginner-friendly, formal, or conversational, without changing the underlying meaning.

The backend integrates several modern AI technologies:

* **LlamaIndex** for document indexing and retrieval.
* **Sentence Transformers** for generating semantic vector embeddings.
* **Google Generative AI (Gemini)** for high-quality natural language generation.
* **Flask** for serving REST APIs and managing client requests.

### Frontend (HTML, CSS & JavaScript)

The frontend provides a clean, intuitive chat interface that enables users to interact seamlessly with the AI system. Users can upload one or more documents, ask questions in natural language, and receive responses within a conversational chat interface.

Key frontend features include:

* Drag-and-drop or file picker support for PDF and TXT uploads.
* Real-time chat interface for asking document-related questions.
* Display of AI-generated answers in an organized conversation format.
* Option to rewrite responses with different writing styles.
* Responsive and user-friendly design built using HTML, CSS, and JavaScript.

### Working Process

1. Users upload PDF or TXT documents.
2. The backend extracts text from the documents.
3. The extracted content is divided into smaller chunks.
4. Each chunk is converted into vector embeddings using Sentence Transformers.
5. LlamaIndex indexes these embeddings for efficient semantic retrieval.
6. When a user asks a question, the system retrieves the most relevant document chunks.
7. The retrieved context and user query are sent to Google Gemini.
8. Gemini generates an accurate, context-aware response based on the retrieved information.
9. Users can optionally rewrite the generated answer in a preferred writing style using the rewrite endpoint.

### Key Features

* AI-powered document question answering.
* Retrieval-Augmented Generation (RAG) architecture.
* Support for PDF and TXT document uploads.
* Semantic search using vector embeddings.
* Context-aware answers grounded in uploaded documents.
* Answer rewriting with customizable writing styles.
* RESTful Flask API architecture.
* Responsive and interactive chat interface.
* Reduced AI hallucinations through retrieval-based generation.
* Scalable and modular design suitable for knowledge assistants, research tools, enterprise document search, educational platforms, and internal documentation systems.

Overall, this application demonstrates how Retrieval-Augmented Generation combines document retrieval with large language models to create a reliable AI assistant capable of answering questions based specifically on user-provided documents, making it significantly more accurate and trustworthy than a standalone language model.
