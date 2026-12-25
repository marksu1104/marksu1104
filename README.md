<h1 align="center">蘇慬 · Mark Su</h1>

<p align="center">
慬，音同勤（ㄑㄧㄣˊ，qín），有著勇氣、勇敢的意思。<sup><a href="https://dict.revised.moe.edu.tw/dictView.jsp?ID=6538&amp;la=0&amp;powerMode=0">↗</a></sup>
<br><br>
<i>「立慬者非學鬥爭也，慬立而生不讓。」——《淮南子．說山》</i>
<br><br>
意味著學會勇敢不是為了爭搶，但是勇敢卻是伴隨著不謙讓而生。
<br><br>
那麼如何成為真正勇敢的人，是很重要的課題。<br>
而我認為，在面對力所能及的事物之時，能毫無畏懼地踏出第一步，<br>
就已經是難能可貴的了。
</p>

## Projects

### [PathBSR](https://github.com/marksu1104/PathBSR)
**Sparse Knowledge Graph Completion · Master's Thesis**

A training-free and interpretable approach to sparse KGC. Uses **BM25 structural proxy retrieval**, relation-path rules, and graph structure to predict missing links; evaluated on **six public datasets**.

`Python` `Knowledge Graph Completion` `BM25` `Graph Reasoning`

---

### [PageCiteRAG](https://github.com/marksu1104/PageCiteRAG)
**Bilingual Document QA & Agent**

Ask questions about a paper on your own computer. Every answer quotes the source text, checked word for word, with its page number. Combines **BM25 and dense retrieval** with reranking, a **LangChain evidence agent** for multi-step questions, and an **MCP server**. On 300 fresh questions, a free local 9B model scored 77% correct versus 79% for GPT-4o-mini reading the whole document, with fewer wrong answers (5.7% versus 9.3%).

`Python` `RAG` `LangChain` `MCP` `Ollama` `BM25` `Dense Retrieval` `Citations`

---

### [VolleyFlow](https://github.com/marksu1104/volleyflow)
**LINE-based Volleyball Team Management**

Developed and deployed for a real volleyball team. Automates **sign-ups, leave, waitlist promotion, and fee settlement**, with a FastAPI/PostgreSQL backend, LINE integration, and a web frontend.

`Python` `FastAPI` `PostgreSQL` `LINE LIFF` `LINE Messaging API`

---

### [ur3e_vla](https://github.com/marksu1104/ur3e_vla)
**Robot Simulation & VLA Integration**

Isaac Lab grasping simulations, demonstration collection, and **OpenVLA fine-tuning** for UR3e. Ongoing integration includes a Unity-facing remote experiment interface for simulation streaming, grasp tasks, and real/sim arm-state synchronization.

`Python` `Isaac Lab` `Isaac Sim` `OpenVLA` `ROS 2` `FastAPI`

---

### [Cart Scheduling Optimization](https://github.com/marksu1104/cart-scheduling-optimization)
**Wafer Cart Pickup & Delivery · TSMC Smart Manufacturing Workshop**

Schedules wafer lots onto carts so each lot is delivered before its Q-time runs out. A route-based **genetic algorithm + tabu search** matches the proven optimum on the workshop data, and beat **OR-Tools** routing in 191 of 200 runs at the same running time on cases of 40 to 160 lots. An exact **column generation** method proves the optimum for 80 lots with 4 per cart in about a minute. For larger carts, where exact methods cannot run, a **route pool search** guided by linear programming beat the GA in 14 of 16 runs on new data.

`Python` `Genetic Algorithm` `Tabu Search` `Column Generation` `OR-Tools` `HiGHS` `Vehicle Routing`

---

<details>
<summary><b>Other projects</b></summary>
<br>

- **[Predictive Maintenance / RUL](https://github.com/marksu1104/bilstm_rul)** — 1st place in the course Kaggle competition
  - Aircraft engine remaining useful life from sensor time series
  - Sensor cleanup, EWMA smoothing, sensor ratios, cumulative deviation, BiLSTM + Attention, K-fold by engine

- **[Job Shop Scheduling & Simulation](https://github.com/marksu1104/simulation-for-job-shop)** — simulation course project
  - DMU benchmark instances: dispatching rules (FIFO, LIFO, remaining time) simulated in FlexSim
  - CP-SAT model in OR-Tools and a genetic algorithm; OR-Tools came within 3.3% of the best known makespan

- **[PDD Defect Classifier](https://github.com/marksu1104/PDD-defect-classifier)** — QA internship tool
  - Reads printing-defect inspection (PDD) PDF reports and flags real defects versus false alarms
  - Random forest defect-type classifier (99 of 110 test samples correct), Tkinter desktop app

- **[facebook-crawler](https://github.com/marksu1104/facebook-crawler)**
  - Tracks new posts in a Facebook group, matches custom keywords, and sends Telegram notifications
  - FastAPI, Selenium, and a plain HTML/CSS/JavaScript control page

</details>

## Education

- **National Tsing Hua University (NTHU)** — M.S., Industrial Engineering and Engineering Management
  - TSMC–NTHU Intelligent Manufacturing Program · Algorithms & Combinatorial Optimization Lab
- **National Yang Ming Chiao Tung University (NYCU)** — B.S., Industrial Engineering and Management
  - Interdisciplinary Program in Artificial Intelligence (Management Track)

## Experience

- **TSMC Smart Manufacturing Workshop (2025)** — [Cart scheduling optimization](https://github.com/marksu1104/cart-scheduling-optimization).
- **E.SUN AI Open Challenge (2024)** — Chinese financial-document retrieval; later extended into [PageCiteRAG](https://github.com/marksu1104/PageCiteRAG).
- **Swanson Plastics (USI Group) (2023)** — Quality Assurance Intern; built the [PDD defect classifier](https://github.com/marksu1104/PDD-defect-classifier).
- **National Smart Manufacturing Big Data Competition (2023)** — Final Top 20; wafer image classification.

## Technical Skills

<p>
  <img src="https://skillicons.dev/icons?i=python,cpp,r,matlab,cs,php,html,pytorch,fastapi,postgres,mysql,git,ros&perline=15" />
</p>

**Programming Languages**  
`Python` · `C/C++` · `R` · `SQL` · `MATLAB` · `PHP` · `C#` · `Kotlin` · `VBA`

**ML & DL**  
`Machine Learning` · `Deep Learning` · `KGC` · `PyTorch` · `scikit-learn`

**LLM & Agents**  
`RAG` · `LangChain` · `LlamaIndex` · `MCP` · `Ollama`

**Backend & Data**  
`FastAPI` · `PostgreSQL` · `MySQL` · `SQLite` · `ChromaDB`

**Robotics**  
`Isaac Lab` · `Isaac Sim` · `ROS 2` · `MoveIt Servo` · `OpenVLA`

**Optimization**  
`OR-Tools` · `SCIP` · `CPLEX` · `Metaheuristics (GA, Tabu Search)`

**Development**  
`Git` · `GitHub Actions` · `pytest` · `Playwright`

---

<p align="center">
  <a href="https://www.youtube.com/@MarkSuSuSu">Volleyball</a> when I'm away from the keyboard.
</p>
