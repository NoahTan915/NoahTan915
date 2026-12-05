<!-- 1. 상단 3D 웨이브 그라데이션 배너 -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,45:1f6feb,100:00f2fe&height=200&section=header&text=Noah%20Tan&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Full-Stack%20%26%20AI%20Systems%20Engineer&descAlignY=60&descSize=18" width="100%" />

  <!-- 2. 실시간 동적 타이핑 타이틀 -->
  <a href="https://github.com/NoahTan915">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=3000&pause=1000&color=58A6FF&center=true&vCenter=true&width=780&lines=Building+Production+Multi-Agent+Systems+(LangGraph);Architecting+Verifiable+RAG+Pipelines+(FastAPI+%2B+FAISS);Shipping+End-to-End+AI+Web+Apps+(Next.js+%2B+TypeScript);Remote-First+%26+Async-Friendly+Engineering" alt="Typing SVG" />
  </a>

  <br/>

  <!-- 3. 핵심 기술 스택 아이콘 -->
  <p>
    <img src="https://skillicons.dev/icons?i=py,fastapi,ts,nextjs,react,tailwind,docker,git,github,linux&perline=10&theme=dark" alt="Tech Stack" />
  </p>

  <!-- 4. 연락처 & 상태 배지 -->
  <p>
    <a href="mailto:noahtan915@gmail.com">
      <img src="https://img.shields.io/badge/Get_In_Touch-noahtan915%40gmail.com-1f6feb?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
    <a href="https://github.com/NoahTan915">
      <img src="https://img.shields.io/badge/GitHub-NoahTan915-21262d?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
    </a>
    <img src="https://img.shields.io/badge/Work_Style-Remote_First_%26_Async-10B981?style=for-the-badge" alt="Remote First" />
  </p>
</div>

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
