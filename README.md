# Hi, I'm Ehtasham 👋

**Software engineer in my final year of BS Computer Science at FAST NUCES, Pakistan (graduating 2027).**
I build backend and full-stack systems, deploy them myself, and measure whether they actually work.

🟢 **Open to graduate roles:** Software Engineer · DevOps Engineer · AI Engineer (Pakistan or remote)

<p>
  <a href="https://ehtasham-arif.vercel.app"><img src="https://img.shields.io/badge/Portfolio-2340A8?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/ehtasham-arif01/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://medium.com/@ehtashamarif"><img src="https://img.shields.io/badge/Medium-111111?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
  <a href="mailto:p230567@pwr.nu.edu.pk"><img src="https://img.shields.io/badge/Email-B8923A?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email"></a>
</p>

---

## 🚀 Selected work

### 🎥 [Argus Vision](https://argusvision.me): search camera footage by asking a question
*Final-year project, team of three · Python, FastAPI, React, TypeScript, PostgreSQL + pgvector, YOLO, Azure*

Ask "who entered the lab after 10 pm?" and get a timeline with a video clip behind every answer, or a clear reason when there is none.

- More than 25 API endpoints and over 400 automated tests
- Exact-filter queries answer in **29 ms (p50)** on an 8 GB machine with no GPU
- One Git tag builds four images and deploys to Azure, with **no cloud password stored in CI** and automatic rollback
- Server built with Terraform and Ansible, monitored with Prometheus, Grafana and Loki

The code is private during the degree. The design is written up here: [deployment](https://medium.com/@ehtashamarif/my-ci-pipeline-cant-ssh-into-production-it-deploys-anyway-3ac499c10184) · [monitoring](https://medium.com/@ehtashamarif/i-had-1-gb-of-ram-to-monitor-an-ai-system-heres-what-i-left-out-33b8fa272be4). The server sleeps at night, so search may be offline.

### 🔐 [CryptoSwarm](https://github.com/Ehtasham-Arif01/cryptoswarm-attack-lab): a fault-tolerant distributed compute platform
*With Taha Rizwan · Python, Rust, FastAPI, Redis, WebSockets, Kubernetes, KEDA*

Splits attacks on deliberately weakened cryptography across a swarm of workers, then shows the defence that stops each one.

- Scales from 0 to 8 workers within 30 seconds on Kubernetes, and back to 0
- Work from crashed workers is detected and requeued automatically
- The Rust worker is about **40x faster** than the Python one on DES key search
- CI runs tests, security scans and every attack end to end

### 📉 [Release Strategies Lab](https://github.com/Ehtasham-Arif01/k8s-release-strategies-lab): I broke production on purpose
*Kubernetes, Argo Rollouts, Prometheus, k6, Go*

Shipped a broken release through three strategies under constant load and counted every request it reached: **2,097 with rolling, 70 with canary, 0 with blue-green**. [Read the article](https://medium.com/@ehtashamarif/i-broke-production-on-purpose-rolling-vs-blue-green-vs-canary-deployments-measured-under-load-3445d242617f).

<a href="https://github.com/Ehtasham-Arif01/k8s-release-strategies-lab"><img src="https://raw.githubusercontent.com/Ehtasham-Arif01/k8s-release-strategies-lab/main/results/charts/hero_broken_release.png" alt="Traffic served by a broken release under rolling, blue-green and canary deployments" width="100%"></a>

### 📦 More projects

| Project | What it is | Built with |
|---|---|---|
| [Chest X-ray ViT](https://github.com/Ehtasham-Arif01/chest-xray-vit-attention) | Vision Transformer for 14 diseases, 0.766 mean AUC. Tests whether radiologists' annotations can guide its attention ([preprint](https://doi.org/10.5281/zenodo.19809678)) | PyTorch, timm |
| [Deepfake Image Detector](https://github.com/Ehtasham-Arif01/Deepfake-image-Detector) | Web app combining a neural network with image forensics | FastAPI, React, PyTorch |
| [PixelSpark](https://github.com/Ehtasham-Arif01/PixelSpark) | Android photo editor with on-device AI, fully offline | Flutter, C++17, TFLite |
| [Ansible Fleet Lab](https://github.com/Ehtasham-Arif01/ansible-fleet-lab) | Turns blank Ubuntu servers into a load-balanced app | Ansible, Docker, nginx |
| [OS Simulator](https://github.com/Ehtasham-Arif01/OS-Scheduling-and-Deadlock-Detection-Simulator) | Visualises CPU scheduling and deadlock detection | Python |

## 🛠️ Tools I use

**Languages**

<img src="https://skillicons.dev/icons?i=py,ts,js,cpp,java,rust,go,bash&theme=light" alt="Languages icons">

Python, TypeScript, JavaScript, C++, SQL, Bash, plus Java, Rust and Go in smaller projects

**Backend and web**

<img src="https://skillicons.dev/icons?i=fastapi,react,nextjs,tailwind,nodejs,flask,postgres,mysql,mongodb,redis&theme=light" alt="Backend and web icons">

FastAPI, React, Next.js, Node.js, Flask, PostgreSQL, MySQL, MongoDB, Redis, WebSockets

**DevOps and cloud**

<img src="https://skillicons.dev/icons?i=docker,kubernetes,githubactions,terraform,ansible,azure,prometheus,grafana,nginx,cloudflare,linux,git&theme=light" alt="DevOps and cloud icons">

Docker, Kubernetes, GitHub Actions, Terraform, Ansible, Azure, Prometheus, Grafana, Loki, Argo Rollouts, k6

**AI**

<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv&theme=light" alt="AI icons">

PyTorch, TensorFlow, Vision Transformers, YOLO, CLIP, Hugging Face, pgvector, RAG, LangChain, LangGraph

📚 **Learning next:** AWS, Jenkins, Helm, Spring Boot, LoRA fine-tuning, MLflow

## 🎓 Background

- **AI/ML Intern, Xandec** (Jun to Aug 2026): body measurement from a photo and virtual try-on, packaged as GPU services ([preprint](https://doi.org/10.5281/zenodo.23229466))
- **Teaching Assistant, FAST NUCES** (2026 to present): currently Object-Oriented Programming
- **Dean's List 2025** · Finalist, Trilliet AI Hackathon 2025

## ✍️ Writing and research

- [I Broke Production on Purpose](https://medium.com/@ehtashamarif/i-broke-production-on-purpose-rolling-vs-blue-green-vs-canary-deployments-measured-under-load-3445d242617f): three release strategies, measured under load
- [My CI Pipeline Can't SSH Into Production](https://medium.com/@ehtashamarif/my-ci-pipeline-cant-ssh-into-production-it-deploys-anyway-3ac499c10184): one Git tag, no stored cloud password
- [I Had 1 GB of RAM to Monitor an AI System](https://medium.com/@ehtashamarif/i-had-1-gb-of-ram-to-monitor-an-ai-system-heres-what-i-left-out-33b8fa272be4): what I kept and what I left out
- Preprints (not peer reviewed): [body measurement and virtual try-on](https://doi.org/10.5281/zenodo.23229466) · [attention in chest X-ray models](https://doi.org/10.5281/zenodo.19809678)
