## Saad Shabbir

AI/ML Engineer in Lahore, Pakistan. About 2.5 years building production LLM systems: voice agents, agentic workflows and retrieval, plus computer vision.

Currently at **Sprouto Group**, shipping production voice agents on GCP.

### What I build

- **Voice agents**: real-time speech pipelines (STT, LLM, TTS) running in production
- **Agent evaluation**: golden datasets, LLM judges and CI gates that catch when an agent gets worse
- **Agentic systems**: multi-agent workflows with LangGraph, traced with LangSmith
- **Retrieval**: hybrid search and RAG with Qdrant and pgvector, served on async FastAPI
- **Computer vision**: detection and tracking with PyTorch, YOLOv8 and OpenCV, including on a simulated drone

### Featured projects

| Project | What it does | Stack |
|---|---|---|
| [AgentGuard](https://github.com/Stag51/agentguard) | Evaluation and CI gate for LLM agents: replays golden cases, scores them with exact checks and an audited LLM judge, and fails the pull request on a regression. Caught 11 of 12 seeded regressions with 0 of 4 harmless changes blocked | Python, OpenTelemetry, Postgres, FastAPI, GitHub Actions, Gemini |
| [AeroScout X450](https://github.com/Stag51/AeroScout-X450) | Quadcopter designed in SolidWorks and flown in PX4 + Gazebo simulation, tracking a person with YOLOv8. Single-camera distance estimate at 3.1% error on a held-out flight | ROS 2, PX4, YOLOv8, Gazebo, SolidWorks |
| [AEIS Executive Researcher](https://github.com/Stag51/aies-backend) | Multi-agent research system: a Researcher, Critic and Writer loop that turns a question into a cited report, streamed to a web UI ([frontend](https://github.com/Stag51/aies-frontend)) | LangGraph, FastAPI, Groq, Gemini, Tavily, Next.js |
| [NeRF from scratch](https://github.com/Stag51/nerf) | Neural Radiance Fields in PyTorch with hierarchical volume sampling and CUDA acceleration | PyTorch, CUDA |
| STAG Voice Receptionist *(in progress)* | Self-hosted phone receptionist that answers calls, handles questions and books appointments with no paid AI APIs | Twilio, Whisper, Ollama, Piper, pgvector, FastAPI |

### Work highlights

- Product search for an e-commerce client: five-layer hybrid retrieval over 10K+ SKUs at p95 under 300 ms, 100+ concurrent sessions on async FastAPI
- 2D floor plan to 3D model pipeline with 94% accuracy
- Real-time person tracking with YOLOv8 at about 19 ms per frame
- Model improvements of up to 18% accuracy at AI Data House

### Stack

Python, FastAPI, LangGraph, LangChain, LangSmith, OpenTelemetry, Qdrant, pgvector, PostgreSQL, PyTorch, YOLOv8, OpenCV, ROS 2, Whisper, Ollama, Docker, GitHub Actions, GCP

### Contact

[LinkedIn](https://linkedin.com/in/saad51) · [Portfolio](https://saadshabbir.vercel.app) · dev.saad.shabbir@gmail.com
