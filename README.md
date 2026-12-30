# PolicyPal-HR-policy-assistant-over-a-PDF

PolicyPal is an end-to-end Retrieval-Augmented Generation (RAG) project that enables employees to ask natural-language questions about company HR policies using information extracted from a PDF employee handbook.

The system processes and cleans handbook documents, applies section-based chunking, and uses hybrid retrieval combining BM25 keyword search and semantic embeddings to retrieve relevant policy sections. A cross-encoder re-ranking approach further improves retrieval accuracy. Gemini LLM generates context-grounded answers in structured JSON format with section-level citations and refuses questions that cannot be answered from the handbook.

The pipeline was evaluated on a 30-question golden dataset, achieving 96% Hit@1 retrieval accuracy with re-ranking, 96.7% answer correctness, 96% citation accuracy and 100% refusal accuracy. Automated evaluation, LLM-as-a-judge faithfulness checks and retrieval-versus-generation error analysis were also implemented.
