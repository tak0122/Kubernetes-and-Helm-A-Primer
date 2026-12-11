# [Kubernetes and Helm: A Primer](https://www.amazon.com/dp/B0HQ5QPP5L) (Amazon Kindle Book) — Companion Repository

Official companion repository containing Kubernetes manifests, configuration files, and step-by-step lab resources for ***[Kubernetes and Helm: A Primer](https://www.amazon.com/dp/B0HQ5QPP5L)***.

<p align="center">
  <a href="https://www.amazon.com/dp/B0HQ5QPP5L" target="_blank">
    <img src=".github/assets/Module-1.png" alt="Kubernetes and Helm: A Primer" width="100%">
  </a>
</p>

[![Kindle Edition](https://img.shields.io/badge/Amazon-Kindle_Edition-FF9900?style=for-the-badge&logo=amazon&logoColor=white)](https://www.amazon.com/dp/B0HQ5QPP5L)
[![Paperback](https://img.shields.io/badge/Paperback_(7x10)-Coming_Soon-blue?style=for-the-badge)](#about-the-book)
[![K3s](https://img.shields.io/badge/Kubernetes-K3s_v1.34+-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://k3s.io/)
[![Helm](https://img.shields.io/badge/Helm-v3+-0F1689?style=for-the-badge&logo=helm&logoColor=white)](https://helm.sh/)


## 1. 📖 About the Book
***[Kubernetes and Helm: A Primer](https://www.amazon.com/dp/B0HQ5QPP5L)*** is a hands-on, end-to-end guide designed for developers, students, and engineers who want to master container orchestration without expensive cloud cluster bills.

Using a lightweight, reproducible local lab environment (**Windows 11 WSL2 / Linux + single-node K3s**), this book walks you step-by-step from core Kubernetes primitives to packaging and deploying real-world multi-tier applications with Helm.

### What You Will Build & Learn
* **Lightweight Local Cluster Setup:** Provision a reproducible K3s environment on WSL2 or a single Linux VM.
* **Core Kubernetes Workloads:** Master Pods, Deployments, ReplicaSets, Services, ConfigMaps, Secrets, and Ingress.
* **Persistent Storage:** Configure `local-path` StorageClasses, PersistentVolumes (PV), and PersistentVolumeClaims (PVC).
* **Helm Package Management:** Install, upgrade, roll back, and customize third-party applications using Helm repositories and OCI registries.
* **Custom Helm Chart Development:** Author your own parameterized templates (`Chart.yaml`, `values.yaml`, `_helpers.tpl`) and deploy complete application stacks.

<p align="center">
  Book "Kubernetes and Helm: A Primer"<br>
  <a href="https://www.amazon.com/dp/B0HQ5QPP5L">
    <img src="https://m.media-amazon.com/images/W/BW_MEDIAX_AVIF_MEASUREMENT_1306696-T4/images/I/81KfWG2hexL._SL1500_.jpg" alt="Kubernetes and Helm: A Primer" width="300">
  </a>
</p>

👉 **Get the Book:**
* **Amazon.com (US):** [Kindle Edition](https://www.amazon.com/dp/B0HQ5QPP5L)
* **Amazon.com (US):** [7×10" Paperback](https://www.amazon.com/dp/B0HVP6S931)

## 2. 🏗️ Lab Architecture Overview

All hands-on exercises in the book run inside a self-contained single-node cluster architecture:

```mermaid
flowchart LR
    Host["Host Machine (Windows 11 WSL2 / Ubuntu Linux)"]
    subgraph K3s["Single-Node K3s Cluster"]
        Ingress["Traefik Ingress Controller"]
        Svc["Kubernetes Services (ClusterIP / NodePort)"]
        Workloads["Pods & Deployments (Web, App, DB, Cache)"]
        Storage["local-path Provisioner (PV / PVC)"]
    end
    Helm["Helm CLI (Charts & values.yaml)"]

    Host --> Helm
    Helm -->|Deploy / Upgrade| K3s
    Host -->|HTTP / Port-Forward| Ingress
    Ingress --> Svc --> Workloads --> Storage
```
## ⚙️ Prerequisites & Tested Environment
To run the examples in this repository smoothly, ensure your local environment meets the following baseline:

 - OS: Windows 11 with WSL2 (Ubuntu 24.04 LTS) or native Ubuntu Linux (x86_64 / arm64)
 - Memory / CPU: 8 GB RAM minimum (16 GB recommended), 2+ vCPUs
 - Kubernetes: K3s v1.34+ (or compatible lightweight Kubernetes distribution)
 - CLI Tools: kubectl, helm (v3.14+), curl, git

## 3. Repository Structure
This repository contains the configuration files and deployment manifests accompanying the book **[Kubernetes and Helm: A Primer] on Amazon**. Below is an overview of the directory structure and root files:

```text
.
├── conf/         # Kubernetes YAML manifests and Helm values.yaml organized by chapter
├── ERRATA.md     # List of known corrections, updates, and clarifications for the book
├── LICENSE       # Licensing terms for the contents of this repository
├── NOTICE        # Third-party copyright notices and attributions
└── README.md     # This file
```

## 4. Found an Error?
If you notice a typo or a broken command, please submit an issue on this repository or check **[ERRATA.md](ERRATA.md)** for the latest updates.

​Purchasers of this eBook can update to the latest version anytime under "**Manage Your Content and Devices**" on Amazon.


## 5. License
This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## 6. Third-Party Attributions & Licenses
This repository contains modified configuration files (values.yaml) based on open-source projects:
- **Bitnami Helm Charts (`values.yaml`)**
  - **Original Copyright**: Copyright Broadcom, Inc. All Rights Reserved.
  - **License**: [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
  - **Modifications**: Customized parameters and configuration defaults specifically tuned for the examples in *Kubernetes and Helm: A Primer*.
