<div align="center">
  <h1>Noah Tan</h1>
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

### 🧠 End-to-End AI System Architecture

> *"Beyond simple LLM API wrappers — I engineer deterministic state graphs, tenant-isolated agent protocols, and source-grounded RAG pipelines."*

```mermaid
flowchart TD
    subgraph UI ["🖥️ Full-Stack AI Interface (Next.js / TypeScript)"]
        direction LR
        A1["Chat & Copilot UI"] <--> A2["SSE Token Streaming"] <--> A3["Inline Source Citations"]
    end

    subgraph Engine ["🤖 Agent & RAG Engine (Python / FastAPI)"]
        direction LR
        B1["FastAPI Gateway"] <--> B2["LangGraph Stateful Agents"] <--> B3["Multi-Tenant Isolation"]
    end

    subgraph Data ["📚 Vector & Knowledge Layer"]
        direction LR
        C1["PDF / TXT Ingestion"] --> C2["OpenAI Embeddings"] --> C3["FAISS Vector Index"]
    end

    UI <==>|"Real-Time Streaming"| Engine
    Engine <==>|"Semantic Retrieval"| Data
    Data -.->|"Grounded Context"| A3
