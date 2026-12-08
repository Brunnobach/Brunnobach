<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f2027,50:203a43,100:2c5364&height=190&section=header&text=Hi%2C%20I%27m%20Brunno%20Bachmann&fontSize=54&fontColor=ffffff&desc=Software%20Engineer%20%C2%B7%20Python%2C%20FastAPI%2C%20PostgreSQL%2C%20Local%20LLMs%20and%20RAG&descSize=21&fontAlignY=40&descAlignY=66" alt="Hi, I'm Brunno Bachmann. Software Engineer · Python, FastAPI, PostgreSQL, Local LLMs and RAG" width="100%">

<br>

<a href="https://www.linkedin.com/in/brunno-bachmann-865429173"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:brunnobachmann@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge" alt="Email"></a>
<a href="https://impostos-brasil.duckdns.org"><img src="https://img.shields.io/badge/Impostos_Brasil-Live_site-1F6FEB?style=for-the-badge" alt="Impostos Brasil live site"></a>

</div>

---

## 👨‍💻 About me

- 🐍 **Software engineer** working mainly with Python: backend services and RAG systems that run on local models.
- 🇧🇷 My main open-source project is **[Impostos Brasil](https://github.com/Brunnobach/impostos-brasil)**, a RAG app for Brazilian tax law and official tax rates.
- 🧬 Before software I studied **bioprocess and biotechnology engineering** (B.Eng., Universidade Positivo).
- 📍 Based in **Curitiba, Brazil**. Brazilian and Italian citizen, so I can work in the EU without a visa.
- 🌍 **Open to remote and EU roles.**

---

## 🚀 Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/Brunnobach/impostos-brasil">impostos-brasil</a></h3>
      <p>Open-source RAG app for Brazilian tax law. It answers questions about the consumption tax reform (EC 132/2023 and LC 214/2025) and about current federal, state and municipal tax rates, always citing the legal basis.</p>
      <ul>
        <li>Legislation split by legal provision (article, paragraph, item), not fixed-size windows</li>
        <li>Hybrid search: PostgreSQL full-text search in Portuguese + pgvector, merged with Reciprocal Rank Fusion</li>
        <li><b>1,352 official tax rates</b> indexed: federal taxes, all 27 states and 25 of the 27 state capitals, each with its legal basis and source</li>
        <li>If the current year's official value isn't published, the previous year's value is used and a note on the row explains why</li>
        <li>Runs <b>100% locally</b> with Ollama (<code>qwen2.5:3b</code> for answers, <code>bge-m3</code> for embeddings)</li>
      </ul>
      <p align="center"><img src="https://img.shields.io/badge/Python-1F2937?style=flat-square" alt="Python"> <img src="https://img.shields.io/badge/FastAPI-1F2937?style=flat-square" alt="FastAPI"> <img src="https://img.shields.io/badge/PostgreSQL-1F2937?style=flat-square" alt="PostgreSQL"> <img src="https://img.shields.io/badge/pgvector-1F2937?style=flat-square" alt="pgvector"> <img src="https://img.shields.io/badge/Ollama-1F2937?style=flat-square" alt="Ollama"> <img src="https://img.shields.io/badge/Docker-1F2937?style=flat-square" alt="Docker"></p>
      <p align="center">
        <a href="https://github.com/Brunnobach/impostos-brasil"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code"></a>
        <a href="https://impostos-brasil.duckdns.org"><img src="https://img.shields.io/badge/Live_site-1F6FEB?style=for-the-badge" alt="Live site"></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/Brunnobach/rag-technical-assistant">rag-technical-assistant</a></h3>
      <p>A RAG service for technical PDFs. Upload a PDF and ask questions; the answer is assembled from the retrieved passages, with document and page citations.</p>
      <ul>
        <li>PDF upload, text extraction and overlapping chunking, with document, chunk and page metadata</li>
        <li>Dense embeddings with sentence-transformers, stored in ChromaDB</li>
        <li><code>/query</code> returns the cited passages plus ranked sources</li>
        <li>No free-form generation by default; a local model can rewrite the answer as an option</li>
        <li>No cloud LLM key required; tested with pytest and checked by GitHub Actions CI</li>
      </ul>
      <p align="center"><img src="https://img.shields.io/badge/Python-1F2937?style=flat-square" alt="Python"> <img src="https://img.shields.io/badge/FastAPI-1F2937?style=flat-square" alt="FastAPI"> <img src="https://img.shields.io/badge/sentence-transformers-1F2937?style=flat-square" alt="sentence-transformers"> <img src="https://img.shields.io/badge/ChromaDB-1F2937?style=flat-square" alt="ChromaDB"> <img src="https://img.shields.io/badge/Docker-1F2937?style=flat-square" alt="Docker"> <img src="https://img.shields.io/badge/pytest-1F2937?style=flat-square" alt="pytest"> <img src="https://img.shields.io/badge/GitHub%20Actions-1F2937?style=flat-square" alt="GitHub Actions"></p>
      <p align="center">
        <a href="https://github.com/Brunnobach/rag-technical-assistant"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code"></a>
        <a href="https://brunnobach.github.io/rag-technical-assistant/"><img src="https://img.shields.io/badge/Demo-1F6FEB?style=for-the-badge" alt="Demo"></a>
      </p>
    </td>
  </tr>
</table>

---

## 🛠️ Tech stack

<div align="center">

<img src="https://go-skill-icons.vercel.app/api/icons?i=python,fastapi,postgresql,docker,ollama,pytest,githubactions,git,linux&perline=9" alt="Python, FastAPI, PostgreSQL, Docker, Ollama, pytest, GitHub Actions, Git, Linux">

</div>

---

## 📊 GitHub stats

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Brunnobach&theme=github_dark">
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Brunnobach&theme=github">
  <img alt="Brunnobach GitHub profile details and contributions in the last year" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Brunnobach&theme=github" width="100%">
</picture>

</div>

---

## 🌱 Currently

- 🔭 Building and growing [Impostos Brasil](https://github.com/Brunnobach/impostos-brasil)
- 📚 Studying for **ISTQB Certified Tester Foundation Level (CTFL)**
- ☁️ Studying for **AWS Certified Solutions Architect - Associate**

---

## 🗣️ Languages

<div align="center">

🇧🇷 Portuguese (native) · 🇬🇧 English (fluent) · 🇩🇪 German (basic, A1-A2) · 🇳🇴 Norwegian (basic, A1-A2)

</div>

---

<div align="center">

<h3 align="center">📬 Let's connect</h3>

<p align="center">I'm open to software engineering roles, remote or in the EU.</p>

<p align="center">
<a href="https://www.linkedin.com/in/brunno-bachmann-865429173"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:brunnobachmann@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge" alt="Email"></a>
</p>

</div>
