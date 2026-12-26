# RBI Compliance and Risk Analysis RAG Model

A Retrieval-Augmented Generation (RAG) system that compares Reserve Bank of India (RBI) circulars. The included documents are from 2017, 2024, 2025 and 2026. The application provides comparative regulatory insights, compliance gap identification, and actionable product recommendations for fintech operators.

## Architecture and Tech Stack

The system is built on a "Local-First/Free-Stack" architecture prioritizing privacy, speed, and cost-efficiency:

- Large Language Model: Groq (llama-3.1-8b-instant).
- Embeddings: BAAI/bge-small-en-v1.5, run locally with FastEmbed. The model downloads on first use.
- Parsing: LlamaParse API specifically configured to ingest and structuralize complex RBI regulatory tables into clean Markdown.
- Structural Chunking: MarkdownNodeParser for context-aware extraction, preventing arbitrary token splitting across related paragraphs.
- Vector Database: ChromaDB configured for persistent local storage.
- Retrieval: one LlamaIndex query engine that uses the five closest passages for each question.
- Interface: Streamlit with a minimalist, flat CSS design system.

## Key Capabilities

1. Year Tagging: Reads the year from each PDF's file name and stores it with the text. A file with no year in its name is tagged 2017, so name files like `January_2026.pdf`.
2. Cross-Year Comparison: Answers questions about how a rule changed between years.
3. Structured Answers: For comparisons, the model is asked to reply under these headings:
   - Historical Baseline
   - New Mandate
   - Product Action Items
4. Sources: Shows the PDF name, year and passages behind each answer.

## Local Execution

To run the application on your own hardware:

1. Clone this repository.
2. Install the dependencies via `pip install -r requirements.txt`.
3. Create a `.env` file in the root directory and populate it with your API keys:
   GROQ_API_KEY="your-groq-key"
   LLAMA_CLOUD_API_KEY="your-llamacloud-key"
4. Execute `python -m streamlit run main.py`.
5. Ask a question. The included `chroma_db` folder is already indexed.

To add your own circulars, set `SHOW_SIDEBAR = True` in `main.py`, restart the app, upload the PDFs in the sidebar and click "Extract & Index via LlamaParse".

## Deployment Notes

This application is designed to be fully compatible with Streamlit Community Cloud. When deploying, ensure that your `chroma_db` directory is pushed to your remote repository so the runtime is instantly initialized with your pre-computed vectors, avoiding redundant LlamaParse API calls on every server reboot.
