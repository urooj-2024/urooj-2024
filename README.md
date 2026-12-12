<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b0f17,50:1e3a5f,100:5eead4&height=200&section=header&text=Urooj%20Sohail&fontSize=56&fontColor=e6ebf5&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20Document%20AI%20%C2%B7%20OCR%20%C2%B7%20RAG%20%C2%B7%20LLM%20Serving&descSize=18&descAlignY=58&animation=fadeIn" width="100%" />

<p align="center">
  <a href="https://urooj-2024.github.io">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=5EEAD4&center=true&vCenter=true&width=650&lines=Building+production+Document+AI+pipelines;Serving+vision-language+models+with+vLLM;RAG+chatbots+over+large+document+sets;OCR+%E2%86%92+Classification+%E2%86%92+Structured+Data;Huawei+Cloud+Certified+%E2%80%94+HCCDA-AI" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/urooj-sohail-7ab089317/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://urooj-2024.github.io"><img src="https://img.shields.io/badge/Portfolio-0b0f17?style=for-the-badge&logo=googlechrome&logoColor=5eead4" /></a>
  <img src="https://komarev.com/ghpvc/?username=urooj-2024&style=for-the-badge&color=5eead4&label=PROFILE+VIEWS" />
</p>

---

## 🧠 About Me

<img align="right" width="300" src="https://raw.githubusercontent.com/urooj-2024/urooj-2024/main/assets/ai-orb.svg" alt="" />

I'm an **AI Engineer at [Bilytica](https://bilytica.com)** who builds AI systems that run in production, not just in notebooks.

- 📄 **Document AI pipelines** that turn scanned PDFs into clean, classified data at the scale of **hundreds of thousands of pages**
- ⚡ **vision-language OCR models served with vLLM**, in **Docker on GPU servers**
- 🤖 **RAG chatbots** that answer questions from large document collections
- 🧩 **rule-based and ML classifiers**, regression-tested against real database snapshots
- 🌍 **Urdu/Arabic right-to-left OCR**, with RTL-correct PDF and Word export
- 🏅 **Huawei Cloud Certified Developer Associate – AI (HCCDA-AI)**
- 🌱 Currently going deeper into **LLM agents and MLOps**

<br clear="right" />

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,fastapi,opencv,docker,postgres,linux,git,github,githubactions,flutter,dart&perline=12" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/vLLM-30A2FF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/LLMs-412991?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/RAG-6E40C9?style=for-the-badge" />
  <img src="https://img.shields.io/badge/AI%20Agents-FF6F00?style=for-the-badge" />
  <img src="https://img.shields.io/badge/OCR%20%2F%20Document%20AI-0F9D58?style=for-the-badge" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/NVIDIA%20CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/REST%20APIs-02569B?style=for-the-badge" />
  <img src="https://img.shields.io/badge/SQL-003B57?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Huawei%20Cloud-C7000B?style=for-the-badge&logo=huawei&logoColor=white" />
</p>

---

## 🚀 Featured Work

<table>
<tr>
<td width="50%" valign="top">

### 🏛️ Large-Scale Document AI Pipeline
<sub>**Production · private client work**</sub>

End-to-end system that OCRs scanned public-sector records and classifies every page automatically.
- **Hundreds of thousands** of pages processed
- Surya OCR on **vLLM** · **Docker** · **GPU**
- Results in **PostgreSQL**
- **133-rule** classifier ([case study](https://urooj-2024.github.io/classifier.html))

`Python` `vLLM` `Docker` `CUDA` `PostgreSQL`

</td>
<td width="50%" valign="top">

### 🤖 AI Document Chatbot (RAG)
<sub>**Private client work**</sub>

Retrieval-augmented Q&A over large document collections: backend APIs, document retrieval and a web frontend, so users get grounded answers from their own documents.

`Python` `RAG` `LLMs` `Vector search` `REST APIs`

### 📚 Urdu & Arabic Book OCR
<sub>**Private**</sub>

Right-to-left OCR with correctly formatted **RTL PDF and Word** export.

`OCR` `RTL text` `PDF/DOCX`

</td>
</tr>
</table>

### 🧠 Case study: From LLM to Rule Book
<sub>**Production · private client work** · [Read the full case study →](https://urooj-2024.github.io/classifier.html)</sub>

Version 1 asked an LLM (DeepSeek) to classify **every page**. I rebuilt it as a **133-rule Python classifier** in 13 rule families, and kept the LLM only for reading the employee's name, **once per file**.

```mermaid
flowchart LR
  subgraph V1["❌ Before: LLM on every page"]
    A1[Page 1] --> L1[DeepSeek call]
    A2[Page 2] --> L2[DeepSeek call]
    A3[Page N] --> L3[DeepSeek call]
  end
  subgraph V2["✅ Now: Rule Book + 1 LLM call"]
    F[File OCR] --> N[Employee name<br/>1 DeepSeek call]
    F --> R[Rule Book<br/>133 rules]
    R --> C[Continuation +<br/>fallback]
    C --> DB[(SQL Server)]
    N --> DB
  end
```

| | v1 · LLM per page | v2 · Rule Book |
|---|---|---|
| LLM calls | one per page | **one per file** |
| Same input, same output | ❌ | ✅ |
| Why did a page get this label? | unclear | ✅ the rule ID is saved |
| Testing | hard | ✅ local text → DB dry run → pilot |

> Client code is private. Happy to talk about the architecture.

### 🌐 Open-source projects

<p align="center">
  <a href="https://github.com/urooj-2024/Cosmochic"><img src="https://github-readme-stats.vercel.app/api/pin/?username=urooj-2024&repo=Cosmochic&theme=tokyonight&hide_border=true" /></a>
  <a href="https://github.com/urooj-2024/DocMangSys"><img src="https://github-readme-stats.vercel.app/api/pin/?username=urooj-2024&repo=DocMangSys&theme=tokyonight&hide_border=true" /></a>
  <a href="https://github.com/urooj-2024/POWER-BI"><img src="https://github-readme-stats.vercel.app/api/pin/?username=urooj-2024&repo=POWER-BI&theme=tokyonight&hide_border=true" /></a>
  <a href="https://github.com/urooj-2024/ChessGame"><img src="https://github-readme-stats.vercel.app/api/pin/?username=urooj-2024&repo=ChessGame&theme=tokyonight&hide_border=true" /></a>
</p>

---

## 💼 Experience

**AI Engineer · Bilytica** &nbsp;·&nbsp; *2025 – Present* &nbsp;·&nbsp; Pakistan
- Built and run a production OCR + document classification pipeline over hundreds of thousands of scanned pages.
- Deployed vision-language OCR models with vLLM in Docker on GPU infrastructure.
- Replaced per-page LLM (DeepSeek) classification with a 133-rule Python classifier: one LLM call per file instead of one per page, and every label traceable to its rule.
- Built a RAG-based document chatbot (retrieval backend, APIs and web frontend).
- Delivered multilingual (Urdu/Arabic) OCR with RTL-aware PDF and Word export.

## 🎓 Education

**COMSATS University Islamabad**

---

## 🏅 Certifications

| | Certification | Issuer | Status |
|---|---|---|---|
| <img src="https://img.shields.io/badge/HUAWEI-C7000B?style=flat-square&logo=huawei&logoColor=white" /> | **HCCDA-AI** · Huawei Cloud Certified Developer Associate – AI | Huawei Cloud | ✅ Valid until Nov 2028 |
| 🎤 | Professional Speaker: Read People, Win Without a Fight | Lectera | ✅ Completed Jul 2023 |
| 📘 | Single National Curriculum: English (online training) | School Education Department, Govt. of the Punjab (QAED, powered by PITB) | ✅ Completed |

---

## 📈 GitHub Activity

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=urooj-2024&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=urooj-2024&layout=compact&theme=tokyonight&hide_border=true" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=urooj-2024&theme=tokyonight&hide_border=true" />
</p>
<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=urooj-2024&theme=tokyo-night&hide_border=true&area=true" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/urooj-2024/urooj-2024/output/github-snake-dark.svg" />
    <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/urooj-2024/urooj-2024/output/github-snake.svg" />
  </picture>
</p>

---

<p align="center">💬 Open to AI Engineering roles and collaborations in Document AI, LLMs and production ML.</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5eead4,50:1e3a5f,100:0b0f17&height=120&section=footer" width="100%" />
