# awesome-ai-grimoire

## Diffusion models
- MIT Diffusion Models (2025): https://diffusion.csail.mit.edu/2025/index.html — deep theory plus math; covers the differential-equation background you need.
- Practical walkthrough playlist: https://www.youtube.com/playlist?list=PL_1TbuIu65A_G908tHHvTnyQsueR17rMh (hands-on focus; complements the MIT course).

## Agentic / RAG / LLM product stack
- LangChain Academy mini-courses: https://academy.langchain.com/collections?page=1 — quick, practical refreshers; the academy catalog is the “north” here.
- LlamaIndex developer guides and blog: https://developers.llamaindex.ai/ and https://www.llamaindex.ai/blog?tag=All&page=1 — roadmap for building agents and RAG systems.
- Book: Jay Alammar’s “LLM Book” — https://www.llm-book.com/ (good end-to-end systems view).

## Retrieval and indexing
- Approximate NN toolkits to know: Annoy, HNSW, LSH (choose per latency/recall budget).
- Embedder layer choices + evaluation: compare models, run offline similarity tests before A/Bs.

## Evaluation and ranking
- Similarity metrics and ranking metrics: cosine vs. dot-product, plus NDCG and friends for rerankers.
- Offline vs. online evaluation: ship offline filters first, then A/B online; multi-armed bandit approaches can trim noisy chunks dynamically (see Meta’s bandit-for-chunking writeups).

## Chunking strategies to try
- Statistical, hierarchical, recursive, token-based, and character-based chunking—pick per corpus size and latency constraints.
