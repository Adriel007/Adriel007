# Adriel Domingues de Souza Andrade

AI engineer and independent researcher working on running large language models efficiently on CPUs and edge devices. Currently AI Researcher at Data Overseas. Based in Baixada Santista, Brazil.

## What I work on

- **Efficient LLM inference:** post-training quantization and CPU inference (llama.cpp kernels, 2-bit formats).
- **RAG and agents:** retrieval pipelines, knowledge graphs, multi-agent orchestration and tool integration (MCP).
- **Applied research:** open-source code and preprints, with the limits of each result stated next to the numbers.

## Highlights

- **SASORI** - open-source post-training quantization for CPUs. A 27B-parameter model went from 54 GB to about 7 GB (87% smaller), keeping 98.6% of the original GSM8K score (one run, measured with a GPU emulation of the format).
- **Qwen4-35B-A3B in 2 bits** - about 12 tokens per second on an Intel i5 laptop with 15 GB of RAM and no GPU (compact version, about 8 GB of RAM in use). The standard Q4_K file does not load on that machine. Perplexity is worse than the baselines and it needs an x86 CPU with AVX2.
- **Luscent (Dec 2025 - Nov 2026)** - AI engineer and back-end developer: ML pipelines, RAG systems and LLM integrations with Neo4j, FAISS and PostgreSQL for a platform serving European private banks.
- **8 preprints on Zenodo** (not peer reviewed) on LLM quantization, interpretability and Edge AI.
- **Open source** - merged contributions to Yandex projects (Odyssey and ClickHouse Tools).

## Projects

| Project | What it is |
|---|---|
| [sasori](https://github.com/Adriel007/sasori) | 2-bit post-training quantization for CPU inference |
| [matrioska](https://github.com/Adriel007/matrioska) | Multi-agent LLM orchestrator for code generation (Python, Docker) |
| [cognito](https://github.com/Adriel007/cognito) | KV cache management for long-context LLMs |
| [AirQuant](https://github.com/Adriel007/AirQuant) | Running 70B-parameter models on a single T4 GPU |

## Stack

- **AI and LLM:** Python, PyTorch, Hugging Face, llama.cpp, RAG, agents, MCP
- **Data:** SQL, PostgreSQL, Neo4j, FAISS
- **Back end and tools:** Node.js, FastAPI, PHP, Docker, Git

## Education

- MBA in Artificial Intelligence, PUC Minas (in progress)
- Data Science technologist degree, Fatec Baixada Santista Rubens Lara (2026)
- Bachelor's degree in Information Systems, Fatef (in progress)

## Earlier work

- Built Fardo, a voice assistant, in technical school (featured at EXPOTEC 2022).
- Author of a chapter in the Ciência em Debate collection (Markov chains for text generation).

## Links

- Hugging Face: [huggingface.co/FardoX](https://huggingface.co/FardoX)
- LinkedIn: [adriel-domingues-de-souza-andrade](https://www.linkedin.com/in/adriel-domingues-de-souza-andrade/)
- Lattes: [6544247512849142](https://lattes.cnpq.br/6544247512849142)
- Email: adrielsouzaandrade8@gmail.com
