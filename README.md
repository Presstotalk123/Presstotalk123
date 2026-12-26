<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Ponmurugu Thanga Tharun. Full-stack and AI engineering, NTU Singapore, ex-AMD." width="100%">
</picture>
</p>

Hi, I'm Tharun, a final-year Computer Science student at NTU in Singapore. I like building AI systems that people actually use. The biggest one so far is Akela, where I'm the lead developer and architect. Students at NTU use it to learn databases.

**[Visit Akela](https://ntuakela.net)** · **[Akela's code](https://github.com/Presstotalk123/FYP-Project-Version-1)** · **[LinkedIn](https://www.linkedin.com/in/thanga-tharun-ponmurugu/)**

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img src="assets/stack-light.svg" alt="Tools I use: Python, TypeScript, React, Next.js, FastAPI, PostgreSQL, MongoDB, Azure, OpenAI API, LangChain, PyTorch, Apache Solr, Docker and GitHub Actions" width="100%">
</picture>
</p>

## Akela

<sub>🟢 <b>Deployed at the College of Computing and Data Science, NTU</b></sub>

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img src="assets/stats-light.svg" alt="38,140 SQL queries run, 16 ms median query time, 3,590 diagrams graded, 120 peak concurrent users" width="100%">
</picture>
</p>

Akela is my final-year project, a platform where students learn databases by doing. They draw ER diagrams, write SQL and take timed assessments, and they get marked straight away. If they're stuck, an AI tutor gives them hints based on what they already know. I've also built labs for graph databases (Cypher), but those haven't been released to students yet.

I'm the **lead developer and architect** on the team. I came up with the idea, did the research, designed the architecture, built the core platform and the SQL tutoring agents, and deployed it all on Azure. I'm also the one who keeps it running.

### Architecture

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img src="assets/architecture-light.svg" alt="Next.js client on Azure Static Web Apps calls FastAPI on Azure App Service, which runs the query engine, tutoring agents, learning analytics and assessments over isolated sandboxes, PostgreSQL and Azure OpenAI." width="100%">
</picture>
</p>

### How the agents work

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agents-dark.svg">
  <img src="assets/agents-light.svg" alt="SQL tutoring: a sandbox, learner profiler and scaffolding step run as plain code and feed the LLM tutor, which also gets a reasoning level from the SOLO classifier. Diagram grading: observe, normalize, grade, score." width="100%">
</picture>
</p>

The SQL tutor is called Bagheera. Before each reply, I rebuild its system prompt with the question, the student's query, how much help they need on that concept, and how well they explained themselves in their last message.

Two background agents work that out. The **learner profiling agent** keeps a mastery score for every concept, similar to knowledge tracing. Get three right in a row and the tutor gives you less help; get two wrong and it steps back in. The **SOLO classifier** uses an LLM to judge how deep a student's reasoning is, and I ignore its answer when its confidence is below 0.6.

I didn't want the tutor making things up, so where I can, I check what the LLM says by running it. When a student asks why their query is wrong, the LLM suggests up to three sets of test rows. Akela tries them in a sandbox and only shows one that really breaks the query. The tutor also isn't supposed to give away answers, and when I audited 730 of its replies, only 2 contained a full solution.

ER diagrams go through a **LangGraph** `StateGraph` with four steps and structured outputs. Diagrams drawn in the app are parsed directly in code, and the vision model is only used for uploaded images.

The hardest part was the Azure OpenAI rate limit. Marking one diagram takes around 50,000 tokens and we had about 500,000 a minute, so a whole class submitting together would have gone straight past it. I added a semaphore that lets ten through at a time, and all 3,590 submissions got marked.

`Azure OpenAI` `LangGraph` `LangChain` `FastAPI` `PostgreSQL` `SQLAlchemy` `Next.js` `TypeScript` `GitHub Actions`

## Agentic course assistant

<sub>🟢 <b>Deployed at the College of Computing and Data Science, NTU</b></sub>

I built this during my internship at the college's labs. It's a RAG chatbot that answers students' questions about their course.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/assistant-dark.svg">
  <img src="assets/assistant-light.svg" alt="Query router, retriever, generator and feedback agent." width="100%">
</picture>
</p>

An LLM first works out what kind of question it is (schedule, syllabus, FAQ or project) and routes it to the right documents. Those can be PDF, Word, Excel or CSV files, embedded with `text-embedding-ada-002` and found with vector search. The retrieved context goes into the prompt along with the chat history, so the answers stay grounded in the course material. LangGraph handles questions that need more than one step.

It also collects feedback without feeling like a survey. When a topic is winding down, it asks a question that fits the conversation, turns the student's reply into a rating, and saves it in MongoDB.

`LangChain` `LangGraph` `Azure OpenAI` `Embeddings` `MongoDB` · **[Code excerpt](https://github.com/Presstotalk123/ChatBot-NTU-CCDS---Internship-Demo)**

## AI coding tools search engine

Everyone has an opinion on Cursor, Copilot, Claude Code and Windsurf. A teammate and I built a search engine over 887 labelled Reddit posts and comments so you can see what people are saying about them. I worked on the search API and the ranking.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/search-dark.svg">
  <img src="assets/search-light.svg" alt="BM25 sparse retrieval and HNSW dense retrieval run in parallel, are fused with Reciprocal Rank Fusion, reranked by aspect and recency, then diversified with MMR." width="100%">
</picture>
</p>

It uses hybrid retrieval, the same idea behind a lot of RAG systems. BM25 is good at exact names like "Copilot", while embeddings from `all-MiniLM-L6-v2` find posts that say the same thing in different words. Both run in parallel and get merged with Reciprocal Rank Fusion. Apache Solr stores the keyword index and the HNSW vectors together, so I didn't need a separate vector database.

Reddit threads repeat themselves a lot, so I added MMR to push near-duplicates down. Results also move up if they match the aspect you're asking about, like cost or code quality, and newer posts win close ties. You can filter by tool, sentiment, aspect and date, or chart how opinion has changed over time.

`Apache Solr` `HNSW` `sentence-transformers` `Flask` `Docker` `Chart.js` · **[Code](https://github.com/Presstotalk123/AI-Code-Search)**

## When GNNs lose to a plain MLP

Graph neural networks (GNNs) assume that connected nodes are similar, which is called homophily. I wanted to know what happens when they're not (heterophily), so I compared 11 methods on 5 datasets with 10 seeds each, which came to 550 runs.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/gnn-dark.svg">
  <img src="assets/gnn-light.svg" alt="GCN minus MLP test accuracy in points: Roman-empire -19.9, Texas -26.0, Wisconsin -31.6, Squirrel +10.7, Cora +11.5" width="100%">
</picture>
</p>

It turns out the graph can make things worse. On the three datasets with the lowest homophily, a plain MLP that never looks at the graph beat a GCN by 20 to 32 points. Adding attention (GAT) didn't help either.

What did help was the design of the model. H2GCN is from 2020, but it beat three newer graph transformers on Roman-empire and Texas. In my ablations, its three main components were worth 30 points together on Texas and made almost no difference on Cora. GPR-GNN also learned negative weights on these graphs, so it was contrasting nodes with their neighbours instead of averaging them.

One result looked too good. GCN had a 10.7-point lead on Squirrel, but the dataset has duplicate nodes, and the lead disappeared when I reran it on a cleaned version (p = 0.20).

I wrote H2GCN, GPR-GNN, ACM-GCN, SGFormer, DIFFormer and Polynormer from scratch in PyTorch, along with a custom autograd function to speed up the sparse matrix multiplication.

`PyTorch` `PyTorch Geometric` `Graph transformers` `Ablation studies` · **[Findings](https://github.com/Presstotalk123/Data-Analytics-and-Mining-Project/blob/main/gnn_heterophily/FINDINGS.md)** · **[Code](https://github.com/Presstotalk123/Data-Analytics-and-Mining-Project)**
