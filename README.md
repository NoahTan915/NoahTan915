<div align="center">
 # <h1>Hi there 👋 I'm Noah Tan <h1>
  <p><b>Full-Stack & AI Developer</b> • Building Production Multi-Agent Systems & Verifiable RAG Applications</p>
  
  <p>
    <img src="https://skillicons.dev/icons?i=py,fastapi,ts,nextjs,react,tailwind,docker,git&theme=dark" alt="Tech Stack" />
  </p>

  <p>
    <a href="mailto:noahtan915@gmail.com">
      <img src="https://img.shields.io/badge/Get_In_Touch-noahtan915%40gmail.com-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white" />
    </a>
  </p>
</div>

---

### 🧩 Core Engineering Domains

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🤖 Stateful AI Agents</h4>
      Designing deterministic multi-agent graphs using <b>LangGraph</b>, standardized agent protocols, and isolated multi-tenant architectures.
    </td>
    <td width="50%" valign="top">
      <h4>📚 Verifiable RAG Systems</h4>
      Engineering end-to-end retrieval pipelines with <b>FAISS</b>, semantic chunking, and inline source-citation UIs in <b>Next.js</b>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>⚡ High-Speed AI Backends</h4>
      Building asynchronous inference APIs with <b>FastAPI</b>, streaming token delivery (SSE), and containerized <b>Docker</b> deployments.
    </td>
    <td width="50%" valign="top">
      <h4>🌍 Remote-First Execution</h4>
      Async-friendly engineering workflow focused on clean documentation, modular codebases, and rapid product iteration.
    </td>
  </tr>
</table>

---

### 📂 Featured Repositories

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/NoahTan915/fastapi-langgraph-agent-protocol"><b>fastapi-langgraph-agent-protocol</b></a><br/>
      <sub><code>Python</code> • <code>FastAPI</code> • <code>LangGraph</code></sub><br/><br/>
      Standardized agent communication protocol over FastAPI for structured, interoperable multi-agent workflows.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/NoahTan915/fullstack-langgraph-office-copilot"><b>fullstack-langgraph-office-copilot</b></a><br/>
      <sub><code>TypeScript</code> • <code>LangGraph</code> • <code>Full-Stack</code></sub><br/><br/>
      End-to-end workplace productivity copilot pairing a reactive frontend with stateful LangGraph automation.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/NoahTan915/multitenant-langgraph-sales-agent"><b>multitenant-langgraph-sales-agent</b></a><br/>
      <sub><code>Python</code> • <code>LangGraph</code> • <code>Multi-Tenancy</code></sub><br/><br/>
      Autonomous enterprise sales agent featuring tenant isolation, stateful memory, and lead qualification pipelines.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/NoahTan915/nextjs-rag-source-chat-ui"><b>nextjs-rag-source-chat-ui</b></a><br/>
      <sub><code>TypeScript</code> • <code>Next.js</code> • <code>RAG UI</code></sub><br/><br/>
      Streaming conversational interface built with Next.js featuring inline citation tracking and source highlighting.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/NoahTan915/rag-api-server"><b>rag-api-server</b></a><br/>
      <sub><code>Python</code> • <code>FastAPI</code> • <code>Vector Search</code></sub><br/><br/>
      Dedicated backend service engineered for efficient document ingestion, embedding generation, and low-latency retrieval.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/gyres/rag-chatbot"><b>gyres/rag-chatbot</b></a><br/>
      <sub><code>Python</code> • <code>Docker</code> • <code>LangChain</code> • <code>FAISS</code></sub><br/><br/>
      Dockerized RAG chatbot answering questions from uploaded PDF/TXT documents using OpenAI embeddings and FAISS.
    </td>
  </tr>
</table>

---

### 🧠 End-to-End AI System Architecture

> *"Beyond simple LLM API wrappers — I engineer deterministic state graphs, tenant-isolated agent protocols, and source-grounded RAG pipelines."*

```mermaid
flowchart LR
    subgraph Frontend ["🖥️ Full-Stack AI Interface"]
        UI["Next.js / TypeScript"]
        SSE["Real-Time Token Streaming (SSE)"]
        CIT["Inline Source Citations"]
    end

    subgraph Orchestration ["🤖 Agent & RAG Engine (Python)"]
        API["FastAPI Gateway"]
        LG["LangGraph Stateful Agents"]
        MT["Multi-Tenant Isolation"]
    end

    subgraph Knowledge ["📚 Vector & Data Layer"]
        EMB["OpenAI Embeddings"]
        VEC["FAISS Vector Index"]
        DOC["PDF / TXT Ingestion"]
    end

    UI <-->|Streaming| API
    API <--> LG
    LG <--> MT
    LG <--> VEC
    DOC --> EMB --> VEC
    VEC -.->|Grounded Context| CIT
