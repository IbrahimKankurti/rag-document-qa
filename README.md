# 📄 RAG Document Q&A

Ask questions about your own documents and get answers grounded in their content, not just the model's general knowledge.

![demo](assets/demo.gif)  <!-- add a screenshot or GIF -->

## ✨ Features
- Ingests PDF documents and splits them into chunks
- Embeds chunks with [embedding model] and stores them in [FAISS / Chroma / ...]
- Retrieves the top-k relevant chunks for each question
- Generates answers with [LLM] using the retrieved context
- [Source citations / chat history / UI, if applicable]

## 🏗️ How It Works
```
PDF → Chunking → Embeddings → Vector Store
                                   ↓
Question → Embedding → Similarity Search → Top-k Chunks → LLM → Answer
```

## 🧰 Tech Stack
| Component | Choice |
|---|---|
| Language | Python |
| Embeddings | [ ] |
| Vector store | [ ] |
| LLM | [ ] |
| Framework | [LangChain / LlamaIndex / none] |

## 🚀 Getting Started
```bash
git clone https://github.com/IbrahimKankurti/rag-document-qa.git
cd rag-document-qa
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
export [API_KEY_NAME]=your_key                    # if needed
python RAG-Application.py
```

## 💬 Example
**Document:** *Attention Is All You Need*

**Q:** What is the main advantage of the Transformer over RNNs?
**A:** [paste a real output from your app]

## 📁 Project Structure
```
├── RAG-Application.py   # main app
├── Data.ipynb           # data exploration / prep
├── requirements.txt
└── Attention All We Need.pdf   # sample document
```

## ⚠️ Limitations & Next Steps
- [e.g. PDFs only, no OCR]
- [e.g. add evaluation, reranking, a Streamlit/Gradio UI]
