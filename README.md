# RAG Experiments

Two notebook-based experiments with retrieval-augmented generation (RAG): answering questions using web content and uploaded PDFs.

## Notebooks

| Notebook | Approach |
| --- | --- |
| [Web page RAG](RAG_model_By_using_WebBaseLoader.ipynb) | Loads web content with LangChain, splits it into chunks, indexes embeddings in Chroma and uses Gemini to answer questions. |
| [PDF RAG](ZERO_Cost_RAG_model_.ipynb) | Uses PyPDFLoader, local sentence-transformer embeddings, Chroma and an OpenRouter-hosted model to answer questions, with a fallback when the PDF lacks information. |

Both notebooks show the basic retrieval pipeline: load, chunk, embed, retrieve and generate.

## Try the experiments

Open a notebook in Google Colab or Jupyter and follow the installation cells. Supply your own API key for the selected model provider and upload a suitable PDF when prompted. Model names and free-tier availability may change.
