<h1 align="center">José Salazar</h1>

<p align="center">
  <b>Full Stack Developer · AI Solutions & Automation Architect</b><br/>
  <sub>Building LLM systems that have to be right, not just sound right.</sub>
</p>

<div align="center">
  <a href="https://www.linkedin.com/in/jose-salazar-dev/" target="_blank"><img src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=&color=0077B5&logoColor=white&labelColor=&style=for-the-badge" height="25" alt="LinkedIn" /></a>
  <a href="https://x.com/faunologo" target="_blank"><img src="https://img.shields.io/static/v1?message=Twitter&logo=x&label=&color=000000&logoColor=white&labelColor=&style=for-the-badge" height="25" alt="X / Twitter" /></a>
  <a href="https://blackmistcode-josesalazar-portfolio.static.hf.space/" target="_blank"><img src="https://img.shields.io/static/v1?message=Portfolio&logo=huggingface&label=&color=FFD21E&logoColor=black&labelColor=&style=for-the-badge" height="25" alt="Portfolio" /></a>
</div>

<br/>

## About

Full stack developer and AI solutions architect. I design and build web apps, AI systems and automations end to end, from FastAPI and React to RAG, agentic workflows and **evaluation pipelines** that check whether outputs actually hold up. Before tech, I spent a decade as a veterinarian and founded **EquipaMed**, a diagnostic equipment distributor, so I start from the business problem.

- **1st place, CIFO La Violeta Hackathon 2026** (team lead, PolySignal)
- **AWS Certified AI Practitioner**
- Based in Barcelona

<br/>

## Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <b>Morphos</b><br/>
      <sub>Open source · In development</sub><br/><br/>
      AI-assisted interpretation of veterinary lab work (hematology, biochemistry, urinalysis, blood gas, cytology), in Spanish. Grounded with RAG over the scientific literature, using hybrid search and reranking, with HL7 capture straight from lab analyzers.<br/><br/>
      <b>Evals first:</b> a three-layer eval pipeline (deterministic checks, Ragas, LLM-as-judge) runs against 43 vet-validated cases in GitHub Actions CI. It caught real bugs, such as a species filter that was failing silently on the production index.<br/><br/>
      <a href="https://blackmistcode-morphos.hf.space/">Try Morphos</a> · <a href="https://github.com/josesalazar2025/morphos-v2">Repo</a>
      <br/><br/>
      <img src="https://img.shields.io/badge/MedGemma-4285F4?style=flat&logo=google&logoColor=white" />
      <img src="https://img.shields.io/badge/LlamaIndex-000000?style=flat" />
      <img src="https://img.shields.io/badge/LanceDB-CF3CFF?style=flat" />
      <img src="https://img.shields.io/badge/Ragas-1F2937?style=flat" />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" />
      <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black" />
    </td>
    <td width="50%" valign="top">
      <b>PolySignal</b><br/>
      <sub>1st place · CIFO La Violeta Hackathon 2026 · Team lead</sub><br/><br/>
      A real-time Polymarket simulation dashboard. It runs Finnhub financial news through ModernFinBERT sentiment, Qwen market predictions and Kelly Criterion position sizing. It works with any LLM provider or with local inference, and is deployed with Docker on Hugging Face Spaces.<br/><br/>
      <a href="https://blackmistcode-polysignal-hackaton.hf.space/">Try PolySignal</a> · <a href="https://github.com/josesalazar2025/proyecto-hackaton">Repo</a>
      <br/><br/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" />
      <img src="https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white" />
      <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" />
      <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black" />
    </td>
  </tr>
  <tr><td colspan="2"><br/></td></tr>
  <tr>
    <td width="50%" valign="top">
      <b>HipnoVet</b><br/>
      <sub>Desktop & iOS · Beta testing</sub><br/><br/>
      An anesthesiology platform for veterinary specialists, built from years of running anesthesia in referral hospitals. It covers real-time vital signs monitoring, drug management, OCR and voice input for hands-free charting, and AI assistance. MVC/OOP architecture.<br/><br/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" />
      <img src="https://img.shields.io/badge/Swift-F05138?style=flat&logo=swift&logoColor=white" />
      <img src="https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white" />
    </td>
    <td width="50%" valign="top">
      <b>HipnoVet Simulator</b><br/>
      <sub>iOS · In development</sub><br/><br/>
      A gamified anesthesia training simulator for vet students and practitioners. Clinical scenarios with branching decisions help bridge the gap between textbook theory and operating-room judgment.<br/><br/>
      <img src="https://img.shields.io/badge/Swift-F05138?style=flat&logo=swift&logoColor=white" />
      <img src="https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white" />
    </td>
  </tr>
  <tr><td colspan="2"><br/></td></tr>
  <tr>
    <td width="50%" valign="top">
      <b>Nexo Austral CRM</b><br/>
      <sub>Client project · Full stack · In development</sub><br/><br/>
      A custom CRM for a Barcelona wine distributor's field sales team. It covers visit tracking with voice notes and geolocated check-in, orders with digital delivery signatures, Verifactu-ready invoicing and coverage maps across Barcelona's 73 barrios. AI features include voice-to-structured visits, pre-visit briefings and a weekly lead-capture agent, and every AI-drafted message requires human approval.<br/><br/>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" />
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" />
      <img src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB" />
      <img src="https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white" />
      <img src="https://img.shields.io/badge/Claude-D97706?style=flat&logo=anthropic&logoColor=white" />
    </td>
    <td width="50%" valign="top">
      <b>VIO Mapper</b><br/>
      <sub>Technical case study</sub><br/><br/>
      A matching algorithm that maps national vehicle-register records to TecDoc kTypes, built for a technical assessment and published with its approach documented.<br/><br/>
      <a href="https://github.com/josesalazar2025/tecalliance-vio-mapper-submission">Repo</a>
      <br/><br/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" />
      <img src="https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white" />
    </td>
  </tr>
</table>

<br/>

## Tech Stack

**AI & LLM:** RAG (hybrid search, reranking), agentic workflows, evals (Ragas, LLM-as-judge), LlamaIndex, LanceDB, Hugging Face, Claude Code, AWS AI services

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="40" alt="Python" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" height="40" alt="JavaScript" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/swift/swift-original.svg" height="40" alt="Swift" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/php/php-original.svg" height="40" alt="PHP" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" height="40" alt="FastAPI" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" height="40" alt="React" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" height="40" alt="Node.js" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="40" alt="PostgreSQL" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sqlite/sqlite-original.svg" height="40" alt="SQLite" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" height="40" alt="pandas" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" height="40" alt="NumPy" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="40" alt="Docker" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" height="40" alt="AWS" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/githubactions/githubactions-original.svg" height="40" alt="GitHub Actions" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="40" alt="Git" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/xcode/xcode-original.svg" height="40" alt="Xcode" />
</div>

<br/>

## Activity

<div align="center">
  <img src="https://streak-stats.demolab.com?user=josesalazar2025&locale=en&mode=daily&theme=dark&hide_border=false&border_radius=5" height="180" alt="GitHub streak" />
</div>
