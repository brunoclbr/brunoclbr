# Bruno Copa

**Deep Learning Engineer · Founder, [Mirai Engineering](https://mirai-engineering.com/)**

Chilean. I moved to Germany alone, learned the language, and studied mechanical engineering at RWTH Aachen. I then led ML work at Airbus on fuel-cell R&D, and left in 2025 to build Mirai Engineering. No co-founder, no team. I build AI that works where data is incomplete and infrastructure is imperfect.

> I believe the best driver for building exceptional things is the inner voice that tells you to do something bigger than yourself.

---

## What I'm building

Every project below follows one pattern: a real problem, a simple idea, and something shipped.

### Noesis: cheaper LLM inference by optimization, not guesswork
**Problem.** The space of available models is enormous, and agentic workflows make a model choice at every step. Most teams overpay by sending everything to one big model, or by asking another AI to pick.
**Solution.** Treat model selection as a mathematical optimization problem and pick the cheapest model that holds quality for each call.
`vLLM` · `Qwen` · `GKE` · `Terraform` · `Bayesian optimization`
→ [noesis.mirai-engineering.com](https://noesis.mirai-engineering.com/v1)

### Nutrition Mate: a calorie tracker that never leaves your phone
**Problem.** Food tracking means typing into slow forms, and sending your diet to someone else's cloud.
**Solution.** A fine-tuned 0.5B-parameter model (Qwen2, LoRA on MLX) runs on-device in iOS and turns plain-language meals into structured nutrition data. It's live on the App Store with paying subscribers.
`MLX` · `LoRA` · `llama.rn` · `React Native`
→ [Nutrition Mate on the App Store](https://apps.apple.com/de/app/nutrition-mate/id6758606688?l=en-GB)

### Mirai DoE Engine: fewer experiments, same answers
**Problem.** In materials and fuel-cell R&D, one sample can take about 130 hours to produce. A 72-candidate search is roughly 8,700 bench-hours.
**Solution.** A Bayesian-optimization engine that picks the next experiment to run, narrowing 72 candidates to 5.
`BoTorch` · `MLflow` · `FastAPI`
→ [github.com/mirai-engineering/DoE](https://github.com/mirai-engineering/DoE)

### CAI (CryptoPredictiveAI): real-time ML end to end
**Problem.** Most ML demos stop at a notebook. Production means streaming data, features, monitoring and low latency.
**Solution.** A complete pipeline: streaming ingestion, feature engineering, local-LLM sentiment, experiment tracking and a low-latency Rust API on Kubernetes.
`Kafka` · `RisingWave` · `MLflow` · `Optuna` · `Ollama` · `Rust (Axum)` · `k8s`
→ [github.com/mirai-engineering/CAI-CryptoPredictiveAI](https://github.com/mirai-engineering/CAI-CryptoPredictiveAI)

### Applai: job applications without the grind
**Problem.** Searching, tailoring and tracking applications is a full-time job on top of your job.
**Solution.** An agentic app that finds roles, tailors applications and tracks every one in a single place.
`Next.js` · `LangGraph` · `MongoDB` · `Qdrant`
→ [applai.mirai-engineering.com](https://applai.mirai-engineering.com/)

### Metadosis: built in 21 hours
**Problem.** Turning raw video and voice into structured, queryable knowledge is slow and manual.
**Solution.** A voice and vision pipeline that gates video frames with a VLM and projects the result from Postgres into a Neo4j graph.
`ElevenLabs` · `Postgres` · `Neo4j` · `VLM`
→ [metadosis.lovable.app](https://metadosis.lovable.app/)

---

## Earlier work

At Airbus I led a $1M machine-learning collaboration with MIT on fuel-cell optimization. The work was published in [Combustion and Flame (2021)](https://www.sciencedirect.com/journal/combustion-and-flame).

## Toolbox

`Python` `TypeScript` `Rust` `PyTorch` `ONNX Runtime` `MLX` `vLLM` `FastAPI` `React` `Kafka` `PostgreSQL` `Neo4j` `Qdrant` `MLflow` `Docker` `Kubernetes` `Terraform` `GCP`

## Always learning

Right now it's Stoicism and philosophy. The people I admire most, from ancient Greece to the early scientists, were deep in maths, astronomy and philosophy all at once. I'm trying to stay a forever student.

**Languages:** Spanish (native), English, German, Portuguese

---

📬 [mirai-engineering.com](https://mirai-engineering.com/) · [github.com/mirai-engineering](https://github.com/mirai-engineering) · [LinkedIn](https://www.linkedin.com/in/)
