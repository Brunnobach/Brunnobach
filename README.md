<div align="center">
Hi, I'm Brunno Bachmann
Software Engineer

Python · FastAPI · PostgreSQL · Docker · Local LLMs and RAG with Ollama and pgvector

LinkedIn · Email

</div>
About me
I'm a software engineer working mainly with Python. I build backend services and retrieval-augmented generation (RAG) systems that run on local models, and my main open-source project is Impostos Brasil.

Before software I studied bioprocess and biotechnology engineering (B.Eng., Universidade Positivo).

I'm based in Curitiba, Brazil. I'm a Brazilian and Italian citizen and can work in the EU without a visa. Open to remote and EU roles.

Featured projects
impostos-brasil
An open-source RAG app for Brazilian tax law. It answers questions about the consumption tax reform (EC 132/2023 and LC 214/2025) and about current federal, state and municipal tax rates, always citing the legal basis.

The legislation is split by legal provision (article, paragraph, item) instead of fixed-size windows.
Search is hybrid: PostgreSQL full-text search in Portuguese plus pgvector, merged with Reciprocal Rank Fusion.
The tax_rates table holds 1,352 official tax rates: federal taxes, all 27 states and 25 of the 27 state capitals. Each row stores its legal basis and source.
When the current year's official value hasn't been published, the previous year's official value is used and a note on the row explains why.
Runs 100% locally with Ollama (qwen2.5:3b for answers, bge-m3 for embeddings).
Stack: Python, FastAPI, PostgreSQL 16, pgvector, Ollama, Docker Live: impostos-brasil.duckdns.org

rag-technical-assistant
A RAG service for technical PDFs. You upload a PDF, the service extracts and chunks the text, embeds it with sentence-transformers and stores it in ChromaDB. /query returns an answer assembled from the retrieved passages, with document and page citations. By default it does not generate free-form text; a local model can rewrite the answer as an option. It needs no cloud LLM key.

Stack: Python, FastAPI, sentence-transformers, ChromaDB, Docker, pytest, GitHub Actions Demo: brunnobach.github.io/rag-technical-assistant

Tech stack
Languages: Python, SQL

Backend and data: FastAPI, REST APIs, PostgreSQL, pgvector, SQLAlchemy

AI: RAG, local LLMs with Ollama, embeddings

Tools: Docker, Docker Compose, pytest, GitHub Actions, Git, Linux

Languages
Portuguese: native
English: fluent
German: basic (A1-A2)
Norwegian: basic (A1-A2)
Contact
I'm open to software engineering roles, remote or in the EU.

LinkedIn
Email
