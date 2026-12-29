# RAG for Production

A practical learning project covering core Retrieval-Augmented Generation (RAG) workflows, from document ingestion and retrieval to answer generation and advanced retrieval techniques.

**Project customization:** Pravink

## Topics covered

- Document ingestion and chunking
- Retrieval and answer generation
- History-aware generation
- Recursive character splitting
- Semantic and agentic chunking
- Multimodal RAG
- Retrieval methods and multi-query retrieval
- Reciprocal rank fusion
- Hybrid search
- Reranking

## Project structure

The numbered Python scripts and Jupyter notebooks are organized as progressive examples. Supporting sample documents are stored in `docs/`.

## Setup

1. Create and activate a Python virtual environment.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Create a `.env` file in the project root and add your API key:

   ```env
   OPENAI_API_KEY=your_api_key_here
   ```

4. Run the Python examples from the project root, or open the notebooks in Jupyter.

## Important notes

- Some examples require a valid OpenAI API key and may incur API usage costs.
- Run the examples in sequence where later steps depend on artifacts created earlier (for example, the vector database).
- This is a practical RAG learning and experimentation repository; the title does not imply that every example is production-hardened. Before production deployment, add appropriate security, access controls, evaluation, observability, testing, and operational safeguards.
- Review the original source and applicable licenses/attributions before redistributing or publishing this project.

---
Customized by **Pravink**.
