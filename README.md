# Yoch Melka

### Software Architect & AI Systems Engineer

I design and build reliable, intelligent, and highly optimized software products, from production-grade AI/RAG pipelines, domain-tuned rerankers and MCP agent tooling to custom search engines, IoT telemetry and low-level systems.

Over the past 15+ years, I have architected, deployed, and maintained full-stack systems across industries like healthcare, green energy, beauty tech, and industrial IoT. My focus is on writing memory-efficient, low-latency code and scaling infrastructure that lasts.

---

## 🛠️ Tech Stack & Capabilities

*   **AI & LLM Systems:** LLM Pipelines & Evaluatable RAG, Fine-tuned Rerankers, Vector Search, MCP Servers & Specialized harnesses.
*   **ML & Search:** Custom Full-Text Search, Classical ML, Computer Vision.
*   **Architectures & Systems:** Distributed Systems, Event-Driven Architecture, Microservices, IoT Telemetry, Embedded Interfaces.
*   **Databases & Messaging:** MySQL, PostgreSQL (PostGIS, TimescaleDB), MongoDB, Redis, MQTT, Modbus.
*   **Languages:** Python, Node.js / TypeScript, C / C++, SQL.
*   **DevOps & Infrastructure:** AWS (EC2, CloudWatch, SSM), Docker, PM2, GitHub Actions, Linux Administration.

---

## 🌟 Featured Open-Source Projects

### AI, LLM & Agents

#### 🧠 [camembert-pharmacy-reranker-distil](https://huggingface.co/ymelka/camembert-pharmacy-reranker-distil)
A lightweight French reranker for pharmacy search. It reorders candidate drugs from the public French drug database (BDPM) so that the right specialty comes first: right generic, dosage, form and population.
*   **Focus:** Domain fine-tuning that outperforms its base model while largely preserving general French reranking. Small enough (~68M parameters) to run on CPU.
*   *Tech:* DistilCamemBERT, Cross-Encoder Fine-tuning, Hugging Face.

#### 🗣️ [tiny-voca-french](https://huggingface.co/ymelka/tiny-voca-french)
A 2.5M-parameter French text-to-speech model with five voices, built on the [tiny-voca](https://github.com/n4ze3m/tiny-voca) architecture with many refinements (lightweight ConvNeXt decoder, spectral harmonic vocoder predicting amplitude and phase) and trained from scratch. It runs about 265x faster than real time on a single CPU thread (Apple Silicon), and fully in the browser with no server: [try the demo](https://huggingface.co/spaces/ymelka/tiny-voca-french).
*   **Focus:** A French pronunciation layer over eSpeak NG (liaisons, elisions, words it gets wrong), and a pure JavaScript engine running a 6 MB quantized model.
*   *Tech:* PyTorch, ONNX Runtime, GGUF, JavaScript, WebAssembly.

#### 🧩 [cursor-cloud-mcp](https://github.com/yoch/cursor-cloud-mcp)
A local stdio MCP server to launch, follow up, supervise and track the cost of a fleet of Cursor Cloud Agents from Claude Code, Codex CLI or OpenCode. 21 tools, published on PyPI; write and delete operations are disabled by default.
*   *Tech:* Python, MCP, REST API.

### MQTT & IoT

#### 🚀 [mqttium](https://github.com/yoch/mqttium)
A dependency-free, async-native MQTT 3.1.1 and 5.0 client for Python, with explicit backpressure and durable (SQLite-backed) sessions. Fully typed, with CI, coverage and [documentation](https://mqttium.readthedocs.io).
*   *Tech:* Python, asyncio, MQTT 5, TLS / WebSocket.

#### 📊 [mqtt-python-client-bench](https://github.com/yoch/mqtt-python-client-bench)
A comparative end-to-end benchmark of popular Python MQTT clients (paho, awscrt, gmqtt, mqttium, aiomqtt, amqtt, zmqtt) against a local Mosquitto broker. Every count is confirmed by a party that shares no code with the client. [Live report](https://yoch.github.io/mqtt-python-client-bench/).
*   *Tech:* Python, Mosquitto, CPU/memory/latency measurement.

#### 🔌 [modpoll2mqtt](https://github.com/yoch/modpoll2mqtt)
A Modbus-to-MQTT gateway for reliable telemetry ingestion in production environments (fork of modpoll). [Documentation](https://yoch.github.io/modpoll2mqtt).
*   **Focus:** Zero-leak memory profile, connection resilience, and rapid payload parsing.
*   *Tech:* Python, Modbus Protocol, MQTT.

### Search, Data & ML

#### 🔍 [frozenminisearch](https://github.com/yoch/frozenminisearch)
A lightweight, immutable full-text search index for Node.js and browsers, with a MiniSearch-compatible API and typically around 95% less index RAM than MiniSearch. [Live demo](https://yoch.github.io/frozenminisearch/demo/).
*   **Focus:** Ultra-low RAM footprint, zero-dependency, binary snapshot support, and heavy performance benchmarking.
*   *Tech:* TypeScript, Algorithmic Tries, Levenshtein Distance, Benchmarking Suites.

#### 💊 [fr.gouv.medicaments.rest](https://github.com/yoch/fr.gouv.medicaments.rest)
A REST API over the public French drug databases (human drugs from BDPM, veterinary drugs from ANMV), refreshed daily and designed to be called by LLM agents as well as by applications.
*   **LLM-ready:** Compact Markdown / summary output that fits agent context windows, typo-tolerant prefix and fuzzy search.
*   *Tech:* Node.js, Data Normalization, API Design.

#### 🗺️ [sparse-som](https://github.com/yoch/sparse-som)
Fast Self-Organizing Maps (Kohonen maps) for sparse, high-dimensional data such as text, with online and parallel batch algorithms, command-line tools and a Python package. Described in a [published paper](https://doi.org/10.5220/0006499500540063).
*   **Focus:** Time complexity that depends on non-zero values only, much faster than the classical algorithm on very sparse datasets.
*   *Tech:* C++, OpenMP, Python bindings, LIBSVM format.

### Optimization & Solvers

#### 🧬 [libga](https://github.com/yoch/libga)
A header-only C++17 genetic and memetic algorithm engine, specialized in several fields at once: one common core, with dedicated operators and local search for each problem family.
*   **Combinatorial:** Routing (TSP, CVRP, VRPTW), flow-shop scheduling, graph coloring, MAX-SAT, quadratic assignment.
*   **Black-box:** Continuous, constrained and multi-objective optimization, with surrogate models (Bayesian optimization) for expensive evaluations.
*   **Focus:** Strong problem-specific operators (EAX and Lin-Kernighan for TSP, SWAP\* and route exchange for vehicle routing, TabuCol for graph coloring), allocation-free hot loops, and reproducible runs from a fixed seed and work budget.
*   *Tech:* C++17, Memetic Algorithms, Gaussian Processes, Python bindings.

### Other Libraries

*   **[pykuwahara](https://github.com/yoch/pykuwahara):** Kuwahara filter for Python (NumPy + OpenCV), for edge-preserving smoothing and painterly effects.
*   **[ahocora](https://github.com/yoch/ahocora):** Fast Aho-Corasick multi-pattern string matching for Python, with a C/SIMD backend and a pure-Python fallback.
*   **[svmloader](https://github.com/yoch/svmloader):** Fast Cython loader for libsvm / svmlight sparse data files.

---

## ⚙️ Production Systems & Case Studies (Selected Work)

I serve as a Software Architect and Lead Developer for complex business platforms, managing products from conception to high-load production.

### ⚡ Industrial IoT & Energy Management Platform
Architected the backend and telemetry ingestion pipelines for a real-time energy monitoring dashboard used in commercial buildings and hospitality networks.
*   **Achievements:** Scaled timeseries ingestion (MQTT, Modbus, Zigbee) into PostgreSQL/TimescaleDB. Integrated native utility APIs (Enedis/GRDF).
*   **Tech Stack:** Python, SQLAlchemy, Celery, TimescaleDB, MQTT.

### 🩺 Healthcare & Clinical AI Assistants
Designed and deployed production-grade RAG systems and structured document extraction pipelines for the pharmaceutical and medical sectors.
*   **Achievements:** Built a conversational RAG assistant using a dual-model pipeline. Engineered document processing APIs for pharmacy automation, handling multi-format data ingestion, medical transcription, and structured data extraction from clinical PDF forms.
*   **Tech Stack:** Node.js, Python, Qdrant Vector DB, LLM APIs, PDF Parsing Engines.

### 🧴 High-Load Computer Vision & Dermacosmetics API
Engineered the core API and cloud infrastructure for a computer vision platform analyzing skin and hair conditions from mobile-uploaded photos.
*   **Achievements:** Built scalable, asynchronous image processing pipelines on AWS. Developed robust operational monitoring (SSM, CloudWatch alerts) to guarantee 99.9% availability.
*   **Tech Stack:** Python, PyTorch/OpenCV integrations, AWS SSM/CloudWatch, Docker.

---

## 📈 Technical Background & Philosophy

My approach to engineering is rooted in a strong scientific foundation (Master's degree in Computer Science and early research work in Classical ML/SOMs).

I believe that:
1.  **Performance is a feature:** A 10x reduction in memory or CPU usage translates directly to infrastructure savings and a better user experience.
2.  **Telemetry is mandatory:** A system is only as reliable as its monitoring. If it is not monitored, it is broken.
3.  **Simplicity scales:** Prefer boring, robust technologies (Postgres, Redis, clean Unix/Linux pipelines) over complex distributed state unless strictly necessary.
4.  **Evaluate on your own data:** Generic benchmarks don't predict production behaviour. Models, retrieval and prompts are evaluated and optimized on real data from the target domain before they ship.

---

## 📬 Connect with Me

*   **LinkedIn:** [linkedin.com/in/joshua-melka](https://linkedin.com/in/joshua-melka)
