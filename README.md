# RAG_Project
# RAG Document Question Answering System
An intelligent Retrieval-Augmented Generation (RAG) based application that allows users to upload documents and ask context-aware questions. The system retrieves relevant information from the document and generates accurate answers using modern NLP techniques.
# 📌 Project Overview
This project demonstrates how to combine document retrieval with language generation to build a powerful Question Answering system.
Users can upload a PDF (e.g., paracetamol.pdf) and interactively query the document through a simple web interface.
# 🚀 Features
📂 Upload and process PDF documents
🔍 Automatic text extraction
✂️ Smart text chunking
🧠 Embedding generation using transformer models
📦 Fast similarity search using FAISS
❓ Ask questions based on document content
🎯 Context-aware answer generation
📚 Display retrieved chunks with similarity scores
🌐 Interactive UI using Streamlit
# 🛠️ Tech Stack
Language: Python
Frameworks: Streamlit, LangChain
Models: HuggingFace Transformers (GPT-2)
Embeddings: Sentence Transformers
Vector Database: FAISS
PDF Processing: PyPDFLoader
Backend: PyTorch
# 🧠 System Architecture
Plain text
User Upload PDF
        ↓
Text Extraction (PyPDF)
        ↓
Text Chunking
        ↓
Embedding Generation
        ↓
FAISS Vector Storage
        ↓
User Query
        ↓
Similarity Search (Top-K Chunks)
        ↓
LLM (GPT-2)
        ↓
Final Answer
# 📂 Project Structure
Bash
# RAGproject
│
├── app.py                # Main Streamlit application
├── paracetamol.pdf       # Sample document
├── requirements.txt      # Dependencies
└── README.md             # Project documentation
# ⚙️ Installation
1.Clone the repository:
Bash
git clone https://github.com/RAGproject/RAGproject.git

2.Navigate to the project folder:
Bash
cd RAGproject

3.Create virtual environment (recommended):
Bash
python -m venv venv

4.Activate environment:
Bash
# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate

5.Install dependencies:
Bash
pip install -r requirements.txt

# ▶️ Run the Application
Bash
streamlit run app.py

# 🧪 Example Usage
1.Upload paracetamol.pdf
2.Ask questions like:
  What is paracetamol used for?
  What are the side effects?
  What is the dosage?
3.View:
  ✅ Generated answer
  📚 Retrieved chunks
  📊 Similarity scores
  
# 📈 Future Enhancements
Multi-document support
Advanced LLM integration (LLaMA, Mistral)
Cloud deployment
Chat-based interface
Performance optimization

# Screenshots
<img width="1920" height="1080" alt="Screenshot (148)" src="https://github.com/user-attachments/assets/f49c4f98-2de8-4e45-8df1-c9dde6ac71b0" />
<img width="1920" height="1080" alt="Screenshot (149)" src="https://github.com/user-attachments/assets/5bc6c14a-d4f9-4ead-90f3-38d19e23f56c" />


# 👩‍💻 Author
# Abinaya Duraisamy
# Abinayaduraisamy Github link =https://github.com/Abi05-04
# ⭐ Acknowledgements
  LangChain,
  HuggingFace,
  FAISS,
  Streamlit.
