<div align="center">
  <img src="assets/banner.svg" alt="Awesome ML & AI Model Serving Banner" width="100%"/>
</div>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-ML-AI-Model-Serving/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-ML-AI-Model-Serving?style=flat-square" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-ML-AI-Model-Serving

## 🧠 Top ML & AI Model Serving Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on High-Throughput AI/ML Inference Engines, GPU Autoscaling, Kubernetes Model Serving, KV-Cache Routing & Edge Runtimes*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **ML & AI Model Serving**. These systems deploy, scale, and accelerate machine learning, computer vision, multimodal, and generative AI models in production—leveraging dynamic batching, PagedAttention, FP8/INT4 quantization, disaggregated prefill/decode, serverless GPU scale-to-zero, and multi-model Triton/Kubernetes inference planes.

**Examples** include Palantir Model Serving, Baseten, Modal, Replicate, BentoML, Anyscale, Together AI, Fireworks AI, Amazon SageMaker, and Google Cloud Vertex AI (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for high-throughput AI/LLM inference engines (vLLM, SGLang, TensorRT-LLM, llama.cpp), Kubernetes ML/AI serving planes (KServe, Ray Serve, BentoML, Triton Inference Server, Seldon Core), distributed KV-cache routers (llm-d, NVIDIA Dynamo, AIBrix), and cross-platform runtimes (ONNX Runtime, Ollama, LocalAI) — ideal for AI infrastructure engineers, MLOps architects, and developers building self-hosted inference platforms.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [☕ Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The broader AI inference market (spanning chips, cloud infrastructure, and serving platforms) is estimated at **$117B–$132.7B in 2026** (up from ~$103B–$113B in 2025), while the dedicated inference-serving software and managed PaaS niche is scaling rapidly from **~$5.7B+** at **24%–40%+ CAGR**.
- **Market Structure:** The sector exhibits a **dual structure**—**highly concentrated** at the hardware and hyperscale cloud layer (dominated by NVIDIA GPUs and AWS/GCP/Azure), yet **horizontally fragmented and hyper-competitive** at the software, routing, and model-serving platform layer where open-source engines and specialized inference startups compete fiercely.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon SageMaker Inference](https://aws.amazon.com/sagemaker/)** | Enterprise model hosting service supporting real-time endpoints, multi-model inference components, serverless scale-to-zero, and AWS Trainium/Inferentia chips. | **$0.04/hr** (`ml.t3.medium` CPU) / **$1.00+/hr** (GPU) | **2-month Free Tier**: 125 hrs/mo (`m4.xlarge`/`m5.xlarge` real-time) + 150,000 sec/mo (serverless inference) | **~$2.3T+ Market Cap** (Amazon; AWS >$100B+ ARR) |
| **[Google Cloud Vertex AI Prediction](https://cloud.google.com/vertex-ai)** | Managed ML and AI serving infrastructure offering autoscaling GPU/TPU endpoints, Model Garden one-click deployments, and integrated drift monitoring. | **$0.29/hr** (~$210/mo min custom node) / **<$0.001/1K tokens** (API) | **$300 free trial credits** (90 days) + **2M tokens/mo** free tier on select Gemini APIs (50 RPM cap) | **~$2.2T+ Market Cap** (Alphabet; Google Cloud >$40B+ ARR) |
| **[Palantir Model Serving (Foundry / AIP)](https://palantir.com)** | Enterprise AI and ML model deployment platform binding production inference endpoints directly to organizational ontologies, lineage graphs, and fine-grained security controls. | **$150,000+/yr** (est. enterprise Foundry/AIP contract) | **Time-limited guided pilot / bootcamp** (typically 5–30 days via sales engagement; no self-serve free tier) | **~$460B Market Cap** ($4.48B FY2025 revenue) |
| **[Baseten](https://baseten.co)** | High-performance AI inference cloud featuring Truss packaging, sub-second GPU cold starts, multi-cloud routing, and TensorRT-LLM acceleration. | **$0.00015/sec** (~$0.54/hr on T4 GPU) + per-token Model APIs | **Introductory trial credits** on new workspaces (models deactivate once trial credits are exhausted) | **$30B Valuation** ($200M–$600M+ ARR) |
| **[Fireworks AI](https://fireworks.ai)** | Low-latency generative AI inference platform optimizing multimodal and language models with proprietary FireAttention kernels and structured outputs. | **$0.10/1M tokens** (serverless) / **$0.50+/hr** (on-demand GPU) | **Introductory signup credits** (typically $1–$5 promotional credit to test serverless endpoints) | **$17.5B Valuation** (>$1B ARR) |
| **[Modal](https://modal.com)** | Serverless cloud compute platform allowing Python engineers to deploy auto-scaling GPU inference containers, custom AI endpoints, and batch jobs in seconds. | **$0.000164/sec** (~$0.59/hr on T4 GPU) | **Free Forever Starter Plan**: **$30/mo** compute credits, max **10 GPU concurrency**, 100 containers, 3 seats | **$15.8B Valuation** (>$1B ARR) |
| **[Together AI](https://together.ai)** | Dedicated AI inference and fine-tuning cloud delivering ultra-fast serverless and dedicated endpoints for open-weight models with custom Speculative Decoding kernels. | **$0.10/1M tokens** (serverless; **$15 min** initial deposit) | **No free tier or trial** (requires **$15 minimum** prepaid credit deposit to start) | **$8.3B Valuation** (~$1B ARR) |
| **[Anyscale](https://anyscale.com)** | Managed Ray and Ray Serve platform built by the creators of Ray for distributed AI inference, multi-model composition, and multi-node GPU autoscaling. | **$0.50+/hr** (per-instance GPU/CPU compute) | **$100 promotional signup credits** for testing Ray clusters and LLM serving templates | **~$1.6B Acquisition** (acquired by Nscale; ~$100M+ est. revenue) |
| **[Replicate](https://replicate.com)** | Cloud API platform for running and scaling thousands of open-source vision, audio, video, and language models via Cog containers with pay-per-second billing. | **$0.000225/sec** (~$0.81/hr on T4 GPU) | **Limited free playground runs** on curated models in web UI (API calls require funded balance; 600 RPM cap) | **$350M Prior Valuation** (acquired by Cloudflare; ~$5M+ prior ARR) |
| **[BentoML (BentoCloud)](https://bentoml.com)** | Managed AI inference platform enabling teams to package, deploy, and autoscale multi-model ML, multimodal, and LLM pipelines across any cloud. | **$0.50+/hr** (Cluster Units / infrastructure capacity) | **Free Developer Sandbox** for prototyping Bentos and light vLLM/model deployment testing | **~$10M Funding** (~$1M–$1.6M est. revenue) |

## 🛠️ Open-Source GitHub Projects

- **[Ollama (`ollama/ollama`)](https://github.com/ollama/ollama)** [![GitHub_Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)  
  Developer-friendly open-source local and server AI runtime wrapping `llama.cpp` with `Modelfile` packaging, automatic GPU memory management, and REST APIs.

- **[llama.cpp (`ggml-org/llama.cpp`)](https://github.com/ggml-org/llama.cpp)** [![GitHub_Stars](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=social&color=white)](https://github.com/ggml-org/llama.cpp/stargazers)  
  Lightweight C/C++ AI inference engine enabling high-speed CPU, Apple Metal, CUDA, Vulkan, and ROCm serving with GGUF quantization and an OpenAI-compatible HTTP server.

- **[vLLM (`vllm-project/vllm`)](https://github.com/vllm-project/vllm)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers)  
  Industry-standard open-source high-throughput LLM and multimodal inference engine powered by PagedAttention, continuous batching, speculative decoding, and OpenAI-compatible APIs.

- **[LiteLLM (`BerriAI/litellm`)](https://github.com/BerriAI/litellm)** [![GitHub_Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers)  
  Open-source AI gateway unifying 100+ self-hosted vLLM/Ollama and cloud model endpoints behind one OpenAI-compatible API with spend tracking and load balancing.

- **[LocalAI (`mudler/LocalAI`)](https://github.com/mudler/LocalAI)** [![GitHub_Stars](https://img.shields.io/github/stars/mudler/LocalAI?style=social&color=white)](https://github.com/mudler/LocalAI/stargazers)  
  Self-hosted, community-driven drop-in OpenAI API replacement supporting LLMs, image generation, TTS, embeddings, and audio transcription on consumer GPUs and CPUs.

- **[Ray Serve (`ray-project/ray`)](https://github.com/ray-project/ray)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Scalable, framework-agnostic Python model serving library built on Ray for composing multi-model AI pipelines, fractional GPU sharing, and distributed autoscaling.

- **[SGLang (`sgl-project/sglang`)](https://github.com/sgl-project/sglang)** [![GitHub_Stars](https://img.shields.io/github/stars/sgl-project/sglang?style=social&color=white)](https://github.com/sgl-project/sglang/stargazers)  
  Fast serving framework for large language and vision-language models featuring RadixAttention automatic KV-cache reuse, zero-overhead CPU scheduling, and structured outputs.

- **[NVIDIA TensorRT-LLM (`NVIDIA/TensorRT-LLM`)](https://github.com/NVIDIA/TensorRT-LLM)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/TensorRT-LLM?style=social&color=white)](https://github.com/NVIDIA/TensorRT-LLM/stargazers)  
  Open-source library compiling and optimizing AI models with custom CUDA kernels, FP8/INT4 quantization, and in-flight batching for maximum NVIDIA GPU throughput.

- **[OpenVINO (`openvinotoolkit/openvino`)](https://github.com/openvinotoolkit/openvino)** [![GitHub_Stars](https://img.shields.io/github/stars/openvinotoolkit/openvino?style=social&color=white)](https://github.com/openvinotoolkit/openvino/stargazers)  
  Toolkit for optimizing and deploying deep learning and generative AI models across Intel CPUs, integrated GPUs, and NPUs.

- **[OpenLLM (`bentoml/OpenLLM`)](https://github.com/bentoml/OpenLLM)** [![GitHub_Stars](https://img.shields.io/github/stars/bentoml/OpenLLM?style=social&color=white)](https://github.com/bentoml/OpenLLM/stargazers)  
  Open-source platform for operating and serving open-source LLMs in production with built-in OpenAI-compatible APIs, chat UI, and cloud/Kubernetes deployment.

- **[NVIDIA Triton Inference Server (`triton-inference-server/server`)](https://github.com/triton-inference-server/server)** [![GitHub_Stars](https://img.shields.io/github/stars/triton-inference-server/server?style=social&color=white)](https://github.com/triton-inference-server/server/stargazers)  
  Production-grade open-source inference serving software supporting TensorRT, PyTorch, ONNX, vLLM, and Python backends with dynamic batching and concurrent model execution.

- **[Hugging Face Text Generation Inference (`huggingface/text-generation-inference`)](https://github.com/huggingface/text-generation-inference)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/text-generation-inference?style=social&color=white)](https://github.com/huggingface/text-generation-inference/stargazers)  
  Low-latency Rust/Python LLM serving toolkit with tensor parallelism, FlashAttention, continuous batching, and Prometheus metrics.

- **[Cog (`replicate/cog`)](https://github.com/replicate/cog)** [![GitHub_Stars](https://img.shields.io/github/stars/replicate/cog?style=social&color=white)](https://github.com/replicate/cog/stargazers)  
  Open-source tool packaging machine learning models into standard, production-ready Docker containers with automatic CUDA/cuDNN resolution and HTTP/OpenAPI servers.

- **[BentoML (`bentoml/BentoML`)](https://github.com/bentoml/BentoML)** [![GitHub_Stars](https://img.shields.io/github/stars/bentoml/BentoML?style=social&color=white)](https://github.com/bentoml/BentoML/stargazers)  
  Apache-2.0 Python framework for packaging ML/AI models into standardized OCI containers (`Bentos`) with adaptive batching and multi-GPU worker orchestration.

- **[NVIDIA Dynamo (`ai-dynamo/dynamo`)](https://github.com/ai-dynamo/dynamo)** [![GitHub_Stars](https://img.shields.io/github/stars/ai-dynamo/dynamo?style=social&color=white)](https://github.com/ai-dynamo/dynamo/stargazers)  
  Open-source distributed datacenter inference framework orchestrating disaggregated prefill/decode workers, GPU resource planners, and KV-cache transfer across nodes.

- **[LMDeploy (`InternLM/lmdeploy`)](https://github.com/InternLM/lmdeploy)** [![GitHub_Stars](https://img.shields.io/github/stars/InternLM/lmdeploy?style=social&color=white)](https://github.com/InternLM/lmdeploy/stargazers)  
  High-efficiency AI model compression, KV-cache quantization, and TurboMind C++ inference serving toolkit.

- **[KServe (`kserve/kserve`)](https://github.com/kserve/kserve)** [![GitHub_Stars](https://img.shields.io/github/stars/kserve/kserve?style=social&color=white)](https://github.com/kserve/kserve/stargazers)  
  CNCF standard Kubernetes model inference platform providing serverless scale-to-zero, canary rollouts, Hugging Face/vLLM runtimes, and disaggregated serving.

- **[llm-d (`llm-d/llm-d`)](https://github.com/llm-d/llm-d)** [![GitHub_Stars](https://img.shields.io/github/stars/llm-d/llm-d?style=social&color=white)](https://github.com/llm-d/llm-d/stargazers)  
  Kubernetes-native distributed AI inference stack combining vLLM with KV-cache-aware routing, disaggregated prefill/decode, and Gateway API Inference Extension.

- **[AIBrix (`vllm-project/aibrix`)](https://github.com/vllm-project/aibrix)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/aibrix?style=social&color=white)](https://github.com/vllm-project/aibrix/stargazers)  
  Open-source Kubernetes control plane and building blocks for enterprise vLLM deployments including distributed KV caches, LoRA dynamic loading, and GPU autoscaling.

- **[Seldon Core (`SeldonIO/seldon-core`)](https://github.com/SeldonIO/seldon-core)** [![GitHub_Stars](https://img.shields.io/github/stars/SeldonIO/seldon-core?style=social&color=white)](https://github.com/SeldonIO/seldon-core/stargazers)  
  Open-source MLOps framework deploying, scaling, and monitoring thousands of ML models on Kubernetes with advanced inference graphs, A/B testing, and Kafka pipelines.

- **[TorchServe (`pytorch/serve`)](https://github.com/pytorch/serve)** [![GitHub_Stars](https://img.shields.io/github/stars/pytorch/serve?style=social&color=white)](https://github.com/pytorch/serve/stargazers)  
  Flexible PyTorch model serving framework with multi-model management, metrics, and gRPC/REST endpoints.

- **[LitServe (`Lightning-AI/LitServe`)](https://github.com/Lightning-AI/LitServe)** [![GitHub_Stars](https://img.shields.io/github/stars/Lightning-AI/LitServe?style=social&color=white)](https://github.com/Lightning-AI/LitServe/stargazers)  
  High-throughput FastAPI-based AI model serving engine by Lightning AI featuring built-in batching, streaming, multi-GPU scaling, and 2x+ speedups over raw FastAPI.

- **[MLServer (`SeldonIO/MLServer`)](https://github.com/SeldonIO/MLServer)** [![GitHub_Stars](https://img.shields.io/github/stars/SeldonIO/MLServer?style=social&color=white)](https://github.com/SeldonIO/MLServer/stargazers)  
  Python-based, V2-inference-protocol-compatible model server designed to serve scikit-learn, XGBoost, LightGBM, and custom ML models in production.

- **[ONNX Runtime (`microsoft/onnxruntime`)](https://github.com/microsoft/onnxruntime)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/onnxruntime?style=social&color=white)](https://github.com/microsoft/onnxruntime/stargazers)  
  Cross-platform, high-performance open-source inference engine accelerating ML and deep learning models across CPU, CUDA, TensorRT, DirectML, ROCm, and CoreML.

- **[ai-panel (`ai-dashboad/ai-panel`)](https://github.com/ai-dashboad/ai-panel)** [![GitHub_Stars](https://img.shields.io/github/stars/ai-dashboad/ai-panel?style=social&color=white)](https://github.com/ai-dashboad/ai-panel/stargazers)  
  MIT-licensed, self-hosted AI API gateway and token relay in Go (Kratos) and React, with OpenAI and Anthropic compatibility, upstream key-pool failover, rate limits, and prepaid usage billing.

**Frameworks for building custom systems**: Combine **vLLM / SGLang** or **NVIDIA Triton Inference Server** (for core inference) with **KServe / Ray Serve / AIBrix** (for Kubernetes autoscaling & KV-cache routing), **BentoML / Cog** (for container packaging), and **LiteLLM + Prometheus** for a complete, production-grade self-hosted AI serving platform.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-ML-AI-Model-Serving&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-ML-AI-Model-Serving&type=date&legend=top-left)

## ☕ Support

Thank you for exploring **Awesome-ML-AI-Model-Serving**! If you found this curated list helpful, please consider **starring** ⭐, **forking** 🍴, and **sharing** 📢 the repository with your network.

You can also support my open-source work by buying me a coffee via my [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007).

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
