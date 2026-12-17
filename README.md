![Jenny Lee - Forward Deployed AI Scientist](https://raw.githubusercontent.com/jennylee0218/jennylee0218/main/banner.svg)

### Forward Deployed AI Scientist at Boston Consulting Group (BCG) | M.S. Applied Data Science, University of Chicago

[![LinkedIn](https://img.shields.io/badge/LinkedIn-jennylee0218-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jennylee0218/)
![BCG](https://img.shields.io/badge/Forward%20Deployed%20AI%20Scientist-BCG-147B58?style=for-the-badge)
![UChicago](https://img.shields.io/badge/M.S.%20Applied%20Data%20Science-University%20of%20Chicago-800000?style=for-the-badge)
![Location](https://img.shields.io/badge/Chicago%2C%20IL-424242?style=for-the-badge&logo=googlemaps&logoColor=white)
![Open to conversations](https://img.shields.io/badge/Open%20to%20conversations-2EA043?style=for-the-badge)

**I'm a Forward Deployed AI Scientist at BCG**. Before that, I spent two summers in quantitative finance, at **Jane Street** (institutional sales & trading) and **D.E. Shaw** (fundamental research). I finished an **M.S. in Applied Data Science at UChicago** (December 2026) on top of B.A.s in **Mathematics** and **Economics**, and I TA-ed AI/ML classes for MBA students at Chicago Booth.

---

## Selected work

**[VandalReach](https://github.com/jennylee0218/vandalreach)** (Scalable AI Pipelines final project): how many readers see Wikipedia vandalism before it's fixed? Three months of English Wikipedia (16 million edits, 4.6 billion page-hour rows) through Spark batch and streaming jobs, MongoDB Atlas, DuckDB, and Claude over MCP. Sorting the review queue by revert risk × page traffic instead of by time puts 10× as much reader exposure in front of patrollers for the same work. The risk model beats Wikimedia's own (AUC 0.893).

**[ShopVoice](https://github.com/hjjhkr/shopvoice)** (Multimodal Agents final project): an agentic voice shopping assistant built with LangGraph, MCP, Whisper and Claude. I built its retrieval benchmark and ablation: 65 queries over 25,000 products comparing dense, BM25 and hybrid search. The hybrid search the agent uses reached named-item Hit@1 0.94 and nDCG@10 0.951.

**Ontology-Guided Distilled Small Language Model for United Airlines Customer Feedback** (team, M.S. capstone): turns free-text customer comments into a structured ontology and builds downstream applications. A local teacher LLM (Qwen2.5-7B) labels about 20,000 sentences against a five-facet ontology, and a 22M-parameter MiniLM student learns from those labels. On a 500-sentence human gold set, the student keeps 87% of the teacher's macro-F1 while running about 5,000× faster, labeling the whole corpus in about 22 seconds instead of 31 hours.

**[Hybrid Recommendation System for Beauty E-Commerce](https://github.com/jennylee0218/ML_Recommendation_System_Project)**: a 5-slot recommender that combines SVD collaborative filtering, TF-IDF content similarity, and business rules for replenishment, cross-sell, and new-product discovery, built to cope with a sparse long-tail catalog.

**[Face-to-BMI](https://github.com/sachinpatel9/face-to-bmi)** (team, Advanced Computer Vision): an ArcFace ResNet-100 + VGGFace2 ensemble that predicts BMI from a face photo and beats the published Kocabey et al. baseline on every metric (r 0.715).

### Data systems at scale

Hands-on work from coursework at UChicago.

**[Hadoop MapReduce: combiners, joins and data skew](https://github.com/jennylee0218/hadoop-mapreduce-joins)**: word count and reduce-side, map-side and salted joins as Hadoop Streaming jobs on Dataproc. A combiner cut the shuffle 53,437×. Salting fixed a 2.3× reducer imbalance but made the job 72 % slower, because at this scale the job was overhead-bound.

**[Spark: query plans, ML pipeline and LSH](https://github.com/jennylee0218/spark-ml-lsh)**: a skewed join made 3.8× faster by reading its physical plans, a Spark ML fraud pipeline, and MinHashLSH matching 99 % of exact top-10 search in a fifth of the time.

**[Serverless scaling on Cloud Run](https://github.com/jennylee0218/serverless-scaling-cloud-run)**: a service and a function load-tested across scaling settings and cross-checked against Cloud Monitoring. The 5 s p95 latency turned out to be client connect stalls; the server's p95 was 50 ms.

**[MongoDB document modeling](https://github.com/jennylee0218/mongodb-document-modeling)**: a 250k-order shop redesigned around its access patterns. An ESR index took a query from scanning all 250,000 documents to reading only the 15,570 it returns, with no in-memory sort. Also covers Atlas Search, a `$jsonSchema` contract, and SQL vs MQL.

**[Neo4j graph analytics](https://github.com/jennylee0218/neo4j-graph-analytics)**: the same shop as a referral graph, with Cypher traversals, friend-based recommendations, PageRank and shortestPath. Includes catching an AI agent that quietly redefined "revenue".

---

## How I work

| Applied AI | Quantitative foundations |
| --- | --- |
| RAG and GraphRAG systems, from retrieval design to a client-ready demo | Honors-track math: analysis in Rⁿ, abstract algebra, abstract linear algebra |
| Fine-tuning and compression: distillation, QLoRA, vector quantization | Bayesian machine learning and time-series forecasting |
| LLM apps with guardrails: SQL validation, access control | Econometrics and hypothesis testing on real client data |
| Benchmarking models for latency, not just accuracy | Fundamental research and bottoms-up company models |
| Shipping deployable artifacts: CLI/API, model cards, evaluation frameworks | Explaining results to traders, analysts, and executives |
| Ontology design: facets, consistency rules, competency questions, SKOS | Human gold sets: inter-annotator agreement (Cohen's κ), adjudication |
| Reproducible pipelines: one command runs every ready step, pausing for human review | Unsupervised topic discovery: embeddings, k-means, Ward clustering |

---

## Domains

![Consulting](https://img.shields.io/badge/AI%20Consulting-1B3A5C?style=for-the-badge)
![Quant Finance](https://img.shields.io/badge/Quantitative%20Finance-1B3A5C?style=for-the-badge)
![Sales & Trading](https://img.shields.io/badge/Sales%20%26%20Trading-1B3A5C?style=for-the-badge)
![Investment Research](https://img.shields.io/badge/Investment%20Research-1B3A5C?style=for-the-badge)
![Airline Customer Experience](https://img.shields.io/badge/Airline%20Customer%20Experience-1B3A5C?style=for-the-badge)
![E-Commerce](https://img.shields.io/badge/E--Commerce-1B3A5C?style=for-the-badge)
![ESG](https://img.shields.io/badge/Sustainable%20Investing-1B3A5C?style=for-the-badge)

---

## Stack

**Languages & Data**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

**Machine Learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=for-the-badge)

**NLP & LLMs**

![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=for-the-badge&logo=spacy&logoColor=white)
![RAG](https://img.shields.io/badge/RAG%20%2F%20GraphRAG-412991?style=for-the-badge)
![QLoRA](https://img.shields.io/badge/QLoRA%20%26%20Distillation-7B4FCB?style=for-the-badge)
![Open-weights LLMs](https://img.shields.io/badge/Open--weights%20LLMs-5E3AA8?style=for-the-badge)
![Ontologies & SKOS](https://img.shields.io/badge/Ontologies%20%26%20SKOS-8A5CD1?style=for-the-badge)

**Data Engineering & Cloud**

![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Hadoop](https://img.shields.io/badge/Hadoop-66CCFF?style=for-the-badge&logo=apachehadoop&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Amazon SageMaker](https://img.shields.io/badge/Amazon%20SageMaker-232F3E?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

---

## Teaching & leadership

**Graduate Teaching Assistant, Chicago Booth** (January 2026 – present): mentoring MBA students on AI/ML topics in BUSN 43100: AI Essentials and BUSN 32120: Data Analysis in Python and SQL.

---

## Education

**M.S., Applied Data Science, University of Chicago** (December 2026) · **B.A., Mathematics & B.A., Economics, University of Chicago** (June 2025)

Dean's List · UChicago Advanced Scholar · Financial Markets Program Fellow (Chicago Booth MBA) · 2025 UGD Winter Game Jam, 1st place

NLP · LLMs and Agentic AI · Bayesian Machine Learning · Time Series Forecasting · Data Engineering · Honors Discrete Math · Honors Calculus · Abstract Algebra · Analysis in Rⁿ · Abstract Linear Algebra · Econometrics

---

## Track record

**Boston Consulting Group (BCG)** · **Jane Street** · **D.E. Shaw & Co.** · University of Chicago Booth School of Business

Speaks English and Mandarin. Off the clock: street dance, classical music, basketball, volleyball, and math memes.
