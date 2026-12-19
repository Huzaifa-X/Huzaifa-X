<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/hero-dark.svg" />
  <img src="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/hero-light.svg" alt="Huzaifa Tahir. I engineer AI agents that hold up in production. 3+ years in production AI, 5 companies, 50+ shipped projects, 90% payroll time cut." width="100%" />
</picture>

<p>
  <a href="https://huzaifatahir.com/HUZAIFA_Tahir.pdf">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/btn-cv-dark.svg" />
      <img src="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/btn-cv-light.svg" alt="Download CV" height="46" />
    </picture>
  </a>
  <a href="https://calendly.com/huzaifatahir7524/new-meeting">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/btn-intro-dark.svg" />
      <img src="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/btn-intro-light.svg" alt="Book a 20-min intro" height="46" />
    </picture>
  </a>
  &nbsp;&nbsp;<a href="https://huzaifatahir.com/work"><b>View projects →</b></a>
</p>

<sub><a href="https://huzaifatahir.com">WEBSITE</a> &nbsp;/&nbsp; <a href="https://www.linkedin.com/in/huzaifa-tahir-ai/">LINKEDIN</a> &nbsp;/&nbsp; <a href="https://medium.com/@huzaifat-x">MEDIUM</a> &nbsp;/&nbsp; <a href="https://x.com/huzaifat_x">X</a> &nbsp;/&nbsp; <a href="https://www.youtube.com/@HuzaifaDoodles">YOUTUBE</a> &nbsp;/&nbsp; <a href="mailto:huzaifatahir7524@gmail.com">EMAIL</a></sub>

<br/>

## About

I'm an AI engineer from Lahore. For a little over three years I've been doing one thing over and over: taking an LLM idea that works in a notebook and making it hold up in front of real users.

Most of my work lives in the unglamorous middle of an AI product. Retrieval that actually finds the right paragraph out of ten million documents. Agents that call the right tool and stop when they're done. Evaluation that catches a bad answer before a client does. And the FastAPI backend underneath that keeps all of it running.

I'm currently Lead AI Engineer at SyntaxBrain, and I've shipped 50+ projects for clients in the UK, Switzerland and the US.

<br/>

## Voice agents

These days I spend most of my time on phone agents. A phone call forgives nothing: the agent has to hear the caller, work out what they want, call real tools to get it done and talk back before a pause starts to feel like a dropped line. Anything involving money or safety gets a guardrail and a spoken confirmation first.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/voice-flow-dark.svg" />
  <img src="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/voice-flow-light.svg" alt="How a call flows: caller, Twilio, speech-to-text, LLM with tools and guardrails, text-to-speech, and the answer goes back to the caller." width="100%" />
</picture>

<br/>

## Selected work

Production systems I designed and built. Each project lights up the layer of the agent stack it lives in. Client work is private, so details stay at a high level.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/voice-agent-card-dark.svg" />
    <img src="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/voice-agent-card-light.svg" alt="01 Phone and email AI agent" width="49%" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/legal-rag-card-dark.svg" />
    <img src="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/legal-rag-card-light.svg" alt="02 Legal RAG for a UK law firm" width="49%" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/sales-agent-card-dark.svg" />
    <img src="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/sales-agent-card-light.svg" alt="03 Deep research sales agent" width="49%" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/payroll-card-dark.svg" />
    <img src="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/payroll-card-light.svg" alt="04 Payroll automation" width="49%" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/bmaster-card-dark.svg" />
    <img src="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/bmaster-card-light.svg" alt="05 B-Master, Switzerland" width="49%" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/cowinai-card-dark.svg" />
    <img src="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/cowinai-card-light.svg" alt="06 Cowinai" width="49%" />
  </picture>
</p>

<details>
<summary><b>01 — Phone & email AI agent</b>, how it works</summary>
<br>

The client handled requests that arrived as messages through a correctional messaging service: buy a book, look something up, get a recipe. Staff did all of it by hand. I automated the message channel first, then added a phone line on top.

- **Email:** a Playwright worker on a remote server reads new messages. An LLM agent with a prompt module per request type works out what the person wants and prepares the answer, and staff review everything on an admin dashboard.
- **Voice:** a Twilio number streams the call to Deepgram's Voice Agent API, which runs speech-to-text, the LLM and text-to-speech in one real-time loop. When the caller needs real data, the agent calls tools I wrote as FastAPI endpoints.
- **Safety:** nothing is bought until the agent reads back the item and price and the caller says "buy now". A guardrail layer refuses harmful requests and flags them for staff.

</details>

<details>
<summary><b>02 — Legal RAG for a UK law firm</b>, how it works</summary>
<br>

Lawyers needed answers they could trust from a huge archive. Keyword search missed relevant cases, and a plain LLM made things up. I led and project-managed the build: hybrid retrieval (BM25 for exact legal terms and case numbers, vectors for meaning) across ChromaDB and Pinecone, re-ranking so the best passages reach the model, and Llama 3.1 fine-tuning for legal tone and format. Every answer cites its sources, and quality is tracked with RAGAS and a regression set of real questions.

</details>

<details>
<summary><b>03 — Deep Research Sales Agent</b>, how it works</summary>
<br>

A CrewAI team behind a FastAPI backend. One agent browses with Playwright to research a prospect, another checks it against the ideal customer profile, and a third writes the outreach brief. Reps get a ready-to-use brief instead of spending hours on research.

</details>

<details>
<summary><b>04 — Payroll automation</b>, how it works</summary>
<br>

Generates salary slips, validates them against payroll rules and notifies employees, for 800+ people across three facilities. Money is involved, so the AI never has the last word: HR approves everything on a review dashboard, and every rule change has an audit trail.

</details>

<details>
<summary><b>05 — B-Master</b>, how it works</summary>
<br>

<a href="https://bmaster.ai">bmaster.ai</a> lets a Swiss business describe what it needs in plain language and get a working, hosted website or app, with payments, invoicing, CRM, bookings and SEO built in. I worked on the AI layer: multi-agent workflows with CrewAI, LangChain and LangGraph, LLM-as-a-judge scoring before anything ships, and OpenAI guardrails on inputs and outputs.

</details>

<details>
<summary><b>06 — Cowinai</b>, how it works</summary>
<br>

Live audio streams into Deepgram's streaming speech-to-text. When a question ends, the transcript goes to a Groq-hosted LLM and the answer streams back token by token. It taught me that in real-time AI, latency *is* the product.

</details>

<br/>

## The stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/stack-dark.svg" />
  <img src="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/stack-light.svg" alt="My stack by layer. Voice: Twilio, Deepgram, Whisper. Agents: LangGraph, CrewAI, LangChain. Tools: MCP servers, FastAPI, Playwright. Retrieval: Pinecone, pgvector, ChromaDB, FAISS. Models: OpenAI, Claude, Llama 3.1, Groq, Qwen. Evals: RAGAS, LLM-as-a-judge, LangSmith, MLflow. Backend and cloud: Python, FastAPI, Django, PostgreSQL, Redis, AWS, Docker." width="100%" />
</picture>

<br/>

## All projects

| No. | Project | Stack | Result |
|:--|:--|:--|--:|
| 01 | **Phone & email AI agent**<br/><sub>Voice ordering and requests on a Twilio line, with guardrails</sub> | <sub>TWILIO · DEEPGRAM · FASTAPI · PLAYWRIGHT</sub> | **Live calls** |
| 02 | **Legal RAG for a UK law firm**<br/><sub>Cited answers for 15+ lawyers, built at SyntaxBrain</sub> | <sub>LLAMA 3.1 · RAG · FINE-TUNING</sub> | **10M+**<br/><sub>DOCUMENTS</sub> |
| 03 | **Deep Research Sales Agent**<br/><sub>Researches, qualifies and briefs B2B prospects</sub> | <sub>CREWAI · FASTAPI · PLAYWRIGHT</sub> | **Top-ranked**<br/><sub>DELIVERABLE</sub> |
| 04 | **Payroll automation**<br/><sub>Payslips for 800+ employees with human review</sub> | <sub>LANGCHAIN · PYTHON · POSTGRESQL · REACT</sub> | **90%**<br/><sub>LESS MONTHLY TIME</sub> |
| 05 | **B-Master**<br/><sub>AI agent layer of a Swiss all-in-one platform</sub> | <sub>LANGGRAPH · CREWAI · LANGCHAIN</sub> | **~35%**<br/><sub>EFFICIENCY</sub> |
| 06 | **Cowinai**<br/><sub>Real-time conversation copilot</sub> | <sub>DEEPGRAM · GROQ</sub> | **Real-time** |
| 07 | **MCP servers for OpenAI**<br/><sub>Internal systems exposed as reusable agent tools</sub> | <sub>MCP · OPENAI</sub> | **Reusable**<br/><sub>TOOL LAYER</sub> |
| 08 | **Utility-bill extraction**<br/><sub>Document AI with confidence scoring</sub> | <sub>UPSTAGE.AI · GPT-4</sub> | **65%**<br/><sub>FEWER ERRORS</sub> |
| 09 | **Tax-strategy agents**<br/><sub>Financial modelling with a SQL agent and web search</sub> | <sub>LANGCHAIN · OPENAI · TAVILY</sub> | **Days → hours** |
| 10 | **YourStudyBuddy**<br/><sub>RAG chatbot for a US high-school academy</sub> | <sub>DJANGO · RAG · AWS EC2</sub> | **In production** |

<br/>

## Open source

- **[Arabic Speech Recognition](https://github.com/Huzaifa7524/Arabic-Speech-Recognition)** — fine-tuned OpenAI Whisper on a curated Arabic speech dataset with Hugging Face Transformers and PyTorch, benchmarked on held-out audio.
- **[EDA LangChain Agent](https://github.com/Huzaifa7524/EDA-LangChain-Agent)** — ask a dataset questions in plain English and get summaries, correlation heatmaps and ML-ready insights back.
- **[AI Study Plan & Book Summarizer](https://github.com/Huzaifa7524/AI-Powered-Study-Plan)** — turns whole books into structured summaries and study plans; chunked ChromaDB retrieval works around the context limit.

<br/>

## Writing

- [Model Context Protocol (MCP) Complete Guide: Build, Connect, and Deploy Tool Servers](https://huzaifatahir.com) <sub>· 2026</sub>
- [RAG Complete Guide: Architecture, Implementation and Best Practices](https://huzaifatahir.com) <sub>· 2026</sub>
- [LLM: Large Language Models — A Comprehensive Guide](https://ai.plainenglish.io/llm-large-language-models-a-comprehensive-guide-b1c03bccf4ef) <sub>· AI in Plain English</sub>
- [Understanding Seq2Seq Models](https://ai.plainenglish.io/understanding-seq2seq-models-revolutionizing-language-processing-19028bde8f55) <sub>· AI in Plain English</sub>
- [Introducing PaLM](https://ai.plainenglish.io/unleashing-the-potential-of-language-introducing-the-pathways-language-model-palm-72c847e5e4d7) · [Demystifying PCA](https://ai.plainenglish.io/demystifying-principal-component-analysis-pca-a-comprehensive-guide-7a6efabf89bb) · [NLP Tokenization and Text Normalization](https://medium.com/@huzaifatahir7524/decoding-the-magic-nlp-tokenization-and-text-normalization-91c9b5a2089e)

What I keep thinking about: why multi-agent systems fail and how to test for each kind of failure, evaluating RAG beyond "did it retrieve something relevant", and when a cheap open model beats an expensive one once you count cost and latency.

<br/>

## Contact

Open to full-time AI Engineer roles, on-site, hybrid or remote, and ready to relocate. Also available for consulting. If you're building with agents, RAG or voice, I'd like to hear about it.

<p>
  <a href="https://calendly.com/huzaifatahir7524/new-meeting">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/btn-intro-dark.svg" />
      <img src="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/main/assets/btn-intro-light.svg" alt="Book a 20-min intro" height="46" />
    </picture>
  </a>
  &nbsp;&nbsp;or email <a href="mailto:huzaifatahir7524@gmail.com">huzaifatahir7524@gmail.com</a>
</p>

<sub>HUZAIFA TAHIR &nbsp;/&nbsp; LAHORE, PK &nbsp;/&nbsp; <a href="https://huzaifatahir.com">HUZAIFATAHIR.COM</a></sub>
