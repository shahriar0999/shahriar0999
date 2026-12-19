<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/mobile.svg" />
    <img src="./assets/inference.svg" width="100%" alt="Shahriar Kabir — LLM Inference Engineering &amp; MLOps. Continuous batching illustration showing request C joining as A finishes while B keeps decoding." />
  </picture>
</p>

<p align="center">
  <a href="https://github.com/shahriar0999?tab=repositories">Repositories</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/shahriar-kabir-3673a2184/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://twitter.com/shahriar37">X</a> &nbsp;·&nbsp;
  <a href="mailto:shahriarskf41@gmail.com">Email</a>
</p>

I came to machine learning from accounting. I build prediction APIs in Python and automate model deployments on AWS. My current focus is **LLM inference** and how to serve multiple users on a single GPU.

## Technical stack

| Area | Tools I use |
| :--- | :--- |
| <img src="./assets/code.svg" width="22" height="22" alt="" align="absmiddle" />&nbsp; **Languages & ML** | Python · SQL · PyTorch · scikit-learn |
| <img src="./assets/server.svg" width="22" height="22" alt="" align="absmiddle" />&nbsp; **Inference & APIs** | Unsloth · FastAPI · Flask · Streamlit |
| <img src="./assets/pipeline.svg" width="22" height="22" alt="" align="absmiddle" />&nbsp; **MLOps & CI/CD** | DVC · MLflow · GitHub Actions · Jenkins |
| <img src="./assets/cloud.svg" width="22" height="22" alt="" align="absmiddle" />&nbsp; **Infrastructure** | Linux · Docker · AWS (EC2, S3, ECR, CodeDeploy) |
| <img src="./assets/monitor.svg" width="22" height="22" alt="" align="absmiddle" />&nbsp; **Monitoring** | Prometheus · Grafana |

## One GPU, three users

> **When three people send prompts at once, how long does each wait for the first token?**

I’ve run **Qwen** on an **RTX 3090 (24 GB)** using **Unsloth**. My next experiment is to serve Qwen with **vLLM** and compare the same three prompts sent in sequence and in parallel.

<details>
<summary><strong>How I plan to benchmark it</strong></summary>

I’ll warm up the server and repeat both tests with the same model, quantization settings and output length.

| Question | Measurement |
| :--- | :--- |
| How soon does each reply start? | Time to first token (TTFT) per request |
| How smoothly does each reply stream? | Inter-token latency |
| How much text does the server generate overall? | Total output tokens per second |

Then I’ll make one prompt longer, track KV cache usage and check whether the other two replies slow down.

</details>

## Selected projects

### [Dhaka housing prediction API](https://github.com/shahriar0999/Dhaka-RealEstate-Prediction-End-to-End)

I built a [FastAPI service](https://github.com/shahriar0999/Dhaka-RealEstate-Prediction-End-to-End/blob/main/main.py) that loads two models from Amazon S3. Users enter property details in Streamlit to estimate the sale price or rent of a home in Dhaka.

### [Sentiment classification on AWS](https://github.com/shahriar0999/mlops-small-project)

My [DVC pipeline](https://github.com/shahriar0999/mlops-small-project/blob/master/dvc.yaml) processes text, trains a sentiment classifier and registers the model after evaluation. GitHub Actions runs tests, builds a Docker image for the Flask API and triggers deployment to EC2 through AWS CodeDeploy.

## Currently exploring

- **C++ and CUDA** — Profiling GPU kernels to see how memory access affects runtime.
- **KV cache and quantization** — Estimating how much context fits in 24 GB as more users join.
- **Continuous batching and chunked prefill** — Studying how a server can process a long prompt while other replies keep streaming.

---

**GitHub activity** · [Housing API commits](https://github.com/shahriar0999/Dhaka-RealEstate-Prediction-End-to-End/commits/main/) · [MLOps pipeline commits](https://github.com/shahriar0999/mlops-small-project/commits/master/)
