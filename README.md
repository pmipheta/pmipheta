# Hello, I'm Princesapat! 👋

Welcome to my GitHub. I'm a Computer Engineering student at King Mongkut's Institute of Technology Ladkrabang (KMITL) in Bangkok, Thailand.

I like building systems end-to-end — from the model and its evaluation to the API, tests, container and the evidence that it works. My projects sit where **machine learning, LLM serving and cloud infrastructure** meet.

## About me

- 🎓 B.Eng. Computer Engineering, KMITL (2024 – present)
- 🧠 Interested in machine learning, LLM serving, Kubernetes and cloud
- 🔬 I care about measured results: tests, benchmarks, error analysis and honest limitations
- 🗣️ Thai and English

## Skills

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

## Projects

### [LLM Inference Gateway](https://github.com/pmipheta/llm-inference-gateway)
**Summary :** an OpenAI-compatible gateway that serves Qwen2.5-14B locally on an AMD Radeon GPU.

It supports SSE streaming, optional tiered routing, exact caching, admission control and hybrid RAG with citation checks, plus verified math/code tools and an evaluation harness. Built in Python with llama.cpp and Vulkan; CI runs the 1,265-test suite. [Project site](https://pmipheta.github.io/llm-inference-gateway/)

### [AskData Local](https://github.com/pmipheta/askdata-local)
**Summary :** a private AI data analyst — ask a question about a spreadsheet and get the exact SQL, a result table, a chart and an explanation.

Upload CSV, TSV, JSON, JSONL or XLSX. The model's SQL is untrusted: sqlglot checks it and SQLite runs read-only with an authorizer, timeouts and row caps. A Grounded Auto router chooses SQL / docs / code / clarify, with Docker-sandboxed code execution and citation-checked hybrid RAG. 182 tests and CI.

### [Atlas Kubernetes Platform](https://github.com/pmipheta/atlas-k8s-platform)
**Summary :** a cost-controlled cloud platform on AWS, built to learn and prove real platform operations.

Terraform builds the VPC, EKS, RDS and IAM; Helm and Argo CD deploy the app; Kyverno, default-deny NetworkPolicies, Pod Identity and a restricted runtime DB role harden it. Verified HPA scaling, Multi-AZ failover, HTTPS ingress and kube-prometheus-stack alerting — with a [persistent VPS demo](https://atlas.srv1971066.hstgr.cloud/ui).

### [Kubernetes Cluster Dashboard](https://github.com/pmipheta/k8s-dashboard)
**Summary :** a dashboard that runs inside Kubernetes and shows live cluster state through the Kubernetes API.

FastAPI + Jinja2, using its own ServiceAccount and least-privilege RBAC: read-only get/list/watch across the cluster, plus one scoped write action to restart a Deployment in demo-app. Probes, non-root/read-only root filesystem, 54 tests and CI.

### [Fraud Lens](https://github.com/pmipheta/fraud-lens)
**Summary :** cost-aware, calibrated credit-card fraud detection — from leakage-safe model selection to a monitored FastAPI service.

On 284,807 transactions (0.17% fraud) it compares 11 models on a chronological split, fits Platt calibration on validation only and picks a cost-based threshold. The chosen model reaches 0.779 test PR-AUC and cuts modeled cost by 57.7%; the repo includes drift analysis, a model card and a [live demo](https://fraud-lens-api.onrender.com/demo).

### [Infra Map](https://github.com/pmipheta/infra-map)
**Summary :** a live map of Docker infrastructure — discovers containers, infers their dependencies and streams health updates.

Uses a read-only Docker socket proxy, WebSocket updates and an interactive React Flow graph with CPU/memory, blast radius, logs, drift detection and snapshot history. Includes Prometheus, Grafana and alerting.

More projects: [shorten.url](https://github.com/pmipheta/shorten_url) · [go-http-from-scratch](https://github.com/pmipheta/go-http-from-scratch) · [house-price-prediction](https://github.com/pmipheta/house-price-prediction)

## Contact

- GitHub: [@pmipheta](https://github.com/pmipheta)
- Email: [princemiphetattamongkhon@gmail.com](mailto:princemiphetattamongkhon@gmail.com)
