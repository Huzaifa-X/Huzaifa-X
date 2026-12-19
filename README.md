<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Huzaifa%20Tahir&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=AI%20Engineer%20%E2%80%A2%20Voice%20Agents%20%E2%80%A2%20RAG%20%E2%80%A2%20Multi-Agent%20Systems&descSize=18&descAlignY=56" alt="Huzaifa Tahir — AI Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://huzaifatahir.com">
    <img src="https://readme-typing-svg.demolab.com/?lines=I+build+voice+agents+that+answer+real+phone+calls;RAG+over+10M%2B+legal+documents%2C+in+production;Multi-agent+systems+with+LangGraph+%26+CrewAI;MCP+servers+that+plug+LLMs+into+real+systems;Lahore+%C2%B7+open+to+on-site%2C+hybrid+%26+remote&font=Fira+Code&weight=500&size=21&duration=3200&pause=900&color=36BCF7&center=true&vCenter=true&width=640&height=48" alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://huzaifatahir.com"><img src="https://img.shields.io/badge/Portfolio-huzaifatahir.com-0f2027?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/huzaifa-tahir-ai/"><img src="https://img.shields.io/badge/LinkedIn-huzaifa--tahir--ai-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://medium.com/@huzaifatahir7524"><img src="https://img.shields.io/badge/Medium-articles-12100E?style=flat-square&logo=medium&logoColor=white" alt="Medium" /></a>
  <a href="https://twitter.com/huzaifatahir751"><img src="https://img.shields.io/badge/X-follow-000000?style=flat-square&logo=x&logoColor=white" alt="X / Twitter" /></a>
  <a href="mailto:huzaifatahir7524@gmail.com"><img src="https://img.shields.io/badge/Email-say%20hi-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=Huzaifa-X&label=Profile%20views&color=2c5364&style=flat-square" alt="Profile views" />
</p>

---

## 👋 Hey, I'm Huzaifa

I'm an AI engineer from Lahore, and for a little over three years I've been doing one thing over and over: taking an LLM idea that works in a notebook and making it hold up in front of real users.

Most of my work lives in the unglamorous middle of an AI product. Retrieval that actually finds the right paragraph out of ten million documents. Agents that call the right tool and stop when they're done. Evaluation that catches a bad answer before a client does. And the FastAPI backend underneath that keeps all of it running.

Lately I've been spending most of my time on **voice**: phone agents that pick up a call, figure out what the caller wants, use real tools to get it done, and talk back naturally, with guardrails around anything risky. It's the hardest kind of AI product I've worked on, because a phone call forgives nothing. A two-second pause feels like a dropped line.

<table>
<tr>
<td width="50%" valign="top">

**Right now**

- 🧑‍💼 Lead AI Engineer at **SyntaxBrain**
- 🚢 50+ projects shipped for clients in the **UK, Switzerland and the US**
- 🎙️ Going deep on voice AI: STT, TTS, telephony and turn-taking
- 🧑‍🏫 Mentoring junior engineers on agents and evaluation

</td>
<td width="50%" valign="top">

**Ask me about**

- Making RAG accurate at scale: hybrid search, re-ranking, evals
- LangGraph vs CrewAI, and when to use neither
- Writing MCP servers that agents actually use well
- Cutting LLM cost with routing, without hurting quality

</td>
</tr>
</table>

---

## 🛠️ Things I've built

Real client work, so names are kept general where I need to. Click any project to see how it works.

| Project | What it does | Result |
|---|---|---|
| 📞 **Phone & email AI agent** | Callers ask, search and order through a voice agent on a Twilio number | Live phone ordering with tool calls and guardrails |
| ⚖️ **Legal RAG at scale** | Cited answers over a UK law firm's archive | **10M+** documents, 15+ lawyers |
| 🔎 **Deep Research Sales Agent** | Researches B2B prospects, qualifies them, drafts outreach | **Top-ranked** client deliverable |
| 💸 **Payroll automation** | Generates, validates and sends payslips with human review | **90%** less processing time, 800+ employees |
| 🇨🇭 **B-Master** | The AI agent layer of a Swiss all-in-one AI platform | ~**35%** efficiency gain |
| ⚡ **Cowinai** | Real-time conversation copilot on live audio | Answers while the conversation is still happening |
| 🔌 **Custom MCP servers** | Internal systems exposed as tools for OpenAI agents | Reusable tool layer across projects |
| 🧾 **Utility-bill extraction** | Document AI with confidence scoring | **65%** fewer processing errors |

<details>
<summary><b>📞 Phone & email AI agent (Twilio + Deepgram Voice Agent + FastAPI)</b></summary>
<br>

The client handled requests that arrived as messages through a correctional messaging service: buy a book, look something up, get a recipe. Staff did it all by hand. I automated the message channel first and then added a phone line on top.

- **Email side:** a Playwright worker on a remote server reads new messages. An LLM agent with a prompt module per request type works out what the person wants and prepares the answer. Staff review everything on an admin dashboard.
- **Voice side:** a Twilio number streams the call to Deepgram's Voice Agent API, which handles speech-to-text, the LLM and text-to-speech in one real-time loop. When the caller needs real data, the agent calls tools that I wrote as FastAPI endpoints.
- **Safety:** nothing gets bought until the agent reads back the item and price and the caller clearly says "buy now". A guardrail layer refuses harmful requests and flags them for staff.

```mermaid
flowchart LR
    A[📞 Caller] --> B[Twilio number]
    B -- call audio --> C[Deepgram Voice Agent<br/>STT → LLM → TTS]
    C -- function call --> D[FastAPI tools]
    D --> E[Playwright + data]
    D --> F[(Admin dashboard)]
    C -- spoken answer --> A
    G[🛡️ Guardrails] -.-> C
```

</details>

<details>
<summary><b>⚖️ Legal RAG over 10M+ documents</b></summary>
<br>

A UK firm with 15+ lawyers needed answers they could trust from a huge archive. Plain keyword search missed relevant cases, and a plain LLM made things up. I led and project-managed the build:

- **Hybrid retrieval:** BM25 for exact legal terms and case numbers, vectors for meaning, across ChromaDB and Pinecone
- **Re-ranking** so the best passages reach the model
- **Llama 3.1 fine-tuning** for legal tone and the firm's answer format
- **Every answer cites its sources**, and quality is tracked with RAGAS and a regression set of real questions

</details>

<details>
<summary><b>🔎 Deep Research Sales Intelligence Agent</b></summary>
<br>

A CrewAI team of agents behind a FastAPI backend. One agent browses the web with Playwright to research a prospect, another checks it against the ideal customer profile, and a third writes the outreach brief. Sales reps get a ready-to-use brief instead of spending hours on research. It ranked top among the client's deliverables.

</details>

<details>
<summary><b>💸 Payroll automation</b></summary>
<br>

An AI workflow that generates salary slips, validates them against payroll rules and notifies employees, for 800+ people across three facilities. Money is involved, so the AI never has the last word: a review dashboard lets HR approve everything, and every rule change goes through an audit trail. Monthly processing time dropped by about 90%.

</details>

<details>
<summary><b>🇨🇭 B-Master — Swiss all-in-one AI platform</b></summary>
<br>

<a href="https://bmaster.ai">bmaster.ai</a> lets a business describe what it needs in plain language and get a working, hosted website or app, with payments, invoicing, CRM, bookings and SEO built in. I worked on the AI layer: multi-agent workflows with CrewAI, LangChain and LangGraph, **LLM-as-a-judge** scoring before anything ships, and **OpenAI guardrails** on inputs and outputs.

</details>

<details>
<summary><b>⚡ Cowinai — real-time conversation copilot</b></summary>
<br>

Live audio streams over a WebSocket into Deepgram's streaming speech-to-text. When a question ends, the transcript goes to a Groq-hosted LLM, and the answer streams back token by token. This project taught me that in real-time AI, latency *is* the product.

</details>

---

## 🧰 Tech I reach for

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,fastapi,django,pytorch,tensorflow,sklearn,opencv&perline=8" alt="Core languages and ML" /><br/>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,redis,sqlite,dynamodb,aws,docker,githubactions&perline=8" alt="Data and cloud" /><br/>
  <img src="https://skillicons.dev/icons?i=react,nextjs,git,github,linux,postman,md&perline=8" alt="Frontend and tooling" />
</p>

<p align="center">
  <b>Agents & LLMs</b><br/>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/CrewAI-FF5A50?style=flat-square" alt="CrewAI" />
  <img src="https://img.shields.io/badge/LlamaIndex-0A66C2?style=flat-square" alt="LlamaIndex" />
  <img src="https://img.shields.io/badge/MCP%20Servers-412991?style=flat-square" alt="MCP" />
  <img src="https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square" alt="LangSmith" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI" />
  <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude" />
  <img src="https://img.shields.io/badge/Groq-F55036?style=flat-square" alt="Groq" />
  <img src="https://img.shields.io/badge/Llama%203-0866FF?style=flat-square&logo=meta&logoColor=white" alt="Llama 3" />
  <img src="https://img.shields.io/badge/DeepSeek-4D6BFE?style=flat-square" alt="DeepSeek" />
  <img src="https://img.shields.io/badge/Qwen%202.5-615CED?style=flat-square" alt="Qwen" />
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" />
</p>

<p align="center">
  <b>Voice</b><br/>
  <img src="https://img.shields.io/badge/Twilio-F22F46?style=flat-square&logo=twilio&logoColor=white" alt="Twilio" />
  <img src="https://img.shields.io/badge/Deepgram-13EF93?style=flat-square&logoColor=black" alt="Deepgram" />
  <img src="https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white" alt="Whisper" />
</p>

<p align="center">
  <b>Retrieval & data</b><br/>
  <img src="https://img.shields.io/badge/Pinecone-000000?style=flat-square" alt="Pinecone" />
  <img src="https://img.shields.io/badge/ChromaDB-FF6B35?style=flat-square" alt="ChromaDB" />
  <img src="https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white" alt="FAISS" />
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white" alt="Snowflake" />
  <img src="https://img.shields.io/badge/RAGAS-evals-6E56CF?style=flat-square" alt="RAGAS" />
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
</p>

---

## 🚀 Open-source projects

<table>
<tr>
<td width="50%" valign="top">

### 🎙️ [Arabic Speech Recognition](https://github.com/Huzaifa7524/Arabic-Speech-Recognition)
Fine-tuned OpenAI Whisper on a curated Arabic speech dataset with Hugging Face Transformers and PyTorch, then benchmarked it on held-out audio.

`Whisper` `Hugging Face` `PyTorch`

</td>
<td width="50%" valign="top">

### 🔎 [EDA LangChain Agent](https://github.com/Huzaifa7524/EDA-LangChain-Agent)
Ask your dataset questions in plain English and get statistical summaries, correlation heatmaps and ML-ready insights back.

`LangChain` `OpenAI` `Streamlit` `SQL`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📚 [AI Study Plan & Book Summarizer](https://github.com/Huzaifa7524/AI-Powered-Study-Plan)
Turns whole books into structured summaries and personal study plans. Chunked ChromaDB retrieval gets around the model's context limit.

`LangChain` `ChromaDB` `GPT-4` `Groq`

</td>
<td width="50%" valign="top">

### 🎓 [YourStudyBuddy](https://yourstudybuddy.com)
A production RAG chatbot for a US high-school academy, with PDF uploads, automatic question generation and staff–student messaging. Runs on AWS EC2.

`Django` `RAG` `OpenAI` `AWS EC2`

</td>
</tr>
</table>

---

## ✍️ Writing

I write to understand things properly. If I can't explain it simply, I don't know it well enough yet.

| | Article |
|---|---|
| 🧩 | [Model Context Protocol (MCP) Complete Guide: Build, Connect, and Deploy Tool Servers](https://huzaifatahir.com) |
| 🗂️ | [RAG Complete Guide: Architecture, Implementation and Best Practices](https://huzaifatahir.com) |
| 🧠 | [LLM: Large Language Models — A Comprehensive Guide](https://ai.plainenglish.io/llm-large-language-models-a-comprehensive-guide-b1c03bccf4ef) |
| 🔁 | [Understanding Seq2Seq Models: Revolutionizing Language Processing](https://ai.plainenglish.io/understanding-seq2seq-models-revolutionizing-language-processing-19028bde8f55) |
| 🌴 | [Unleashing the Potential of Language: Introducing PaLM](https://ai.plainenglish.io/unleashing-the-potential-of-language-introducing-the-pathways-language-model-palm-72c847e5e4d7) |
| 📉 | [Demystifying Principal Component Analysis (PCA)](https://ai.plainenglish.io/demystifying-principal-component-analysis-pca-a-comprehensive-guide-7a6efabf89bb) |
| ✂️ | [Decoding the Magic: NLP Tokenization and Text Normalization](https://medium.com/@huzaifatahir7524/decoding-the-magic-nlp-tokenization-and-text-normalization-91c9b5a2089e) |

**Questions I keep coming back to**

- Why do multi-agent systems fail, and can those failures be sorted into types we can test for?
- How do you evaluate RAG beyond "did it retrieve something relevant"?
- When does a cheap open-source model beat an expensive one once you count cost and latency?
- What makes a tool easy or hard for an agent to use over MCP?

Always happy to collaborate on research or guest posts.

---

## 📊 GitHub stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Huzaifa-X&show_icons=true&hide_rank=true&theme=tokyonight&hide_border=true&bg_color=0f2027&title_color=36BCF7&icon_color=36BCF7&text_color=e6edf3" alt="GitHub stats" />
  <img height="170" src="https://streak-stats.demolab.com/?user=Huzaifa-X&theme=tokyonight&hide_border=true&background=0f2027&ring=36BCF7&fire=36BCF7&currStreakLabel=36BCF7" alt="GitHub streak" />
</p>
<!-- Snake animation: appears once the snake.yml workflow has run at least once -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/output/github-snake.svg" />
    <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/Huzaifa-X/Huzaifa-X/output/github-snake.svg" />
  </picture>
</p>

---

## 🤝 Let's talk

If you're building something with agents, RAG or voice AI and want a second pair of eyes, or you're hiring, I'd genuinely like to hear about it. The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/huzaifa-tahir-ai/) or [email](mailto:huzaifatahir7524@gmail.com). You can also [book a quick intro call](https://huzaifatahir.com) through my site.

<p align="center">
  <a href="https://www.linkedin.com/in/huzaifa-tahir-ai/"><img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn" /></a>
  <a href="mailto:huzaifatahir7524@gmail.com"><img src="https://img.shields.io/badge/Email%20me-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email me" /></a>
  <a href="https://www.buymeacoffee.com/huzaifatahp"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a coffee" /></a>
</p>

<p align="center"><i>If something here helped you, a ⭐ on the repo helps other people find it too.</i></p>

<!-- Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer&animation=twinkling" alt="" width="100%" />
