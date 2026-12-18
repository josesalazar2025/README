<h1 align="center">José Salazar</h1>

<p align="center">
  <b>AI Solutions Specialist · Veterinarian · Founder</b><br/>
  <sub>Building LLM systems that have to be right, not just sound right.</sub>
</p>

<div align="center">
  <a href="https://www.linkedin.com/in/jose-salazar-dev/" target="_blank"><img src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=&color=0077B5&logoColor=white&labelColor=&style=for-the-badge" height="25" alt="LinkedIn" /></a>
  <a href="https://x.com/faunologo" target="_blank"><img src="https://img.shields.io/static/v1?message=Twitter&logo=x&label=&color=000000&logoColor=white&labelColor=&style=for-the-badge" height="25" alt="X / Twitter" /></a>
  <a href="https://blackmistcode-josesalazar-portfolio.static.hf.space/" target="_blank"><img src="https://img.shields.io/static/v1?message=Portfolio&logo=huggingface&label=&color=FFD21E&logoColor=black&labelColor=&style=for-the-badge" height="25" alt="Portfolio" /></a>
</div>

<br/>

## About

I spent more than a decade in veterinary medicine before I wrote production code. I was head of anesthesia and an internist in referral hospitals, co-founded and ran a 24h teaching clinic, taught anatomy at university, and wrote the surgery and anesthesia SOPs for a hospital's ISO certification. The first version of those SOPs was rejected for being too heavy. The second one, designed with the people who had to use it, got adopted. That lesson stuck with me: a system only works if it fits how people actually work.

I then founded **EquipaMed**, a company that distributes diagnostic equipment to veterinary clinics in Ecuador and trains vets to get real value out of it. Running it taught me to understand the client's problem before proposing anything.

Today I bring that to AI. I build LLM systems end to end, including RAG pipelines, agentic workflows and, above all, **evaluation pipelines** that check whether an output holds up against ground truth. In healthcare, "sounds plausible" isn't good enough.

- **Joining SITA in January 2027** as an AI Solutions Specialist
- **1st place, CIFO La Violeta Hackathon 2026**, as team lead on PolySignal
- **AWS Certified AI Practitioner**
- Currently studying Andrew Ng's ML Specialization and Chip Huyen's *AI Engineering* to strengthen my classical ML and evals foundations

Barcelona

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
    <td colspan="2" valign="top">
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
