# [Kubernetes and Helm: A Primer](https://www.amazon.com/dp/B0HQ5QPP5L?maas=maas_adg_BA012AF2E1EB1A9F334FC83A8C25D756_afap_abs&ref_=aa_maas&tag=maas) — Companion Repository

**Build your own lightweight Kubernetes & Helm homelab—no expensive cloud bills required.** This repository provides all Kubernetes manifests, Helm charts, and lab resources for the **560-page hands-on guide pm eBook**, ***[Kubernetes and Helm: A Primer](https://www.amazon.com/dp/B0HQ5QPP5L?maas=maas_adg_BA012AF2E1EB1A9F334FC83A8C25D756_afap_abs&ref_=aa_maas&tag=maas)***, showing you how to spin up a reproducible K3s cluster on your own machine and experiment with real microservice applications—including **NGINX, WordPress, Nextcloud, MongoDB, and Redis**—step by step.

<p align="center">
  <a href="[https://www.amazon.com/dp/B0HQ5QPP5L](https://www.amazon.com/dp/B0HQ5QPP5L?maas=maas_adg_BA012AF2E1EB1A9F334FC83A8C25D756_afap_abs&ref_=aa_maas&tag=maas)" target="_blank">
    <img src=".github/assets/Module-1.jpeg" alt="Kubernetes and Helm: A Primer — Homelab & Microservices Guide" width="100%">
  </a>
</p>

[![Kindle Edition](https://img.shields.io/badge/Amazon-Kindle_Edition-FF9900?style=for-the-badge&logo=amazon&logoColor=white)](https://www.amazon.com/dp/B0HQ5QPP5L?maas=maas_adg_BA012AF2E1EB1A9F334FC83A8C25D756_afap_abs&ref_=aa_maas&tag=maas)
[![Paperback](https://img.shields.io/badge/Paperback_(7x10)-426_Pages_Available-blue?style=for-the-badge&logo=amazon&logoColor=white)](https://www.amazon.com/dp/B0HVP6S931/?maas=maas_adg_8A6C8E29EEB339BB24217644D2D0B739_afap_abs&ref_=aa_maas&tag=maas)
[![K3s](https://img.shields.io/badge/Kubernetes-K3s_v1.34+-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://k3s.io/)
[![Helm](https://img.shields.io/badge/Helm-v3+-0F1689?style=for-the-badge&logo=helm&logoColor=white)](https://helm.sh/)


## 1. 📖 About the Book
***[Kubernetes and Helm: A Primer](https://www.amazon.com/dp/B0HQ5QPP5L?maas=maas_adg_BA012AF2E1EB1A9F334FC83A8C25D756_afap_abs&ref_=aa_maas&tag=maas)*** is a practical, 426-page hands-on guide designed for developers, students, and engineers who want to build their own **Kubernetes & Helm homelab** and experiment with **microservice applications** without expensive cloud cluster bills.

Using a lightweight, reproducible lab environment (**Windows 11 WSL2 / Linux + single-node K3s**), this book walks you step-by-step from setting up your cluster to deploying, connecting, and testing real-world microservice stacks with Helm.

### What You Will Build & Experiment With
- **Lightweight K3s Homelab Setup:** Provision a reproducible K3s cluster on Windows 11 WSL2 or a single Linux VM—so you can test, break, and rebuild safely at zero cloud cost.
- **Core Kubernetes Workloads:** Master Pods, Deployments, ReplicaSets, Services, ConfigMaps, Secrets, and Ingress routing.
- **Persistent Storage:** Configure `local-path` StorageClasses, PersistentVolumes (PV), and PersistentVolumeClaims (PVC) for stateful services.
- **Real Microservice Stacks with Helm:** Deploy, upgrade, roll back, and customize multi-tier applications—including **NGINX, WordPress, Nextcloud, MongoDB, and Redis**—using Helm repositories and OCI registries.
- **Custom Helm Chart Development:** Author your own parameterized templates (`Chart.yaml`, `values.yaml`, `_helpers.tpl`) to package and manage your own microservice workloads.

<p align="center">
  <strong>Kubernetes and Helm: A Primer</strong> (Kindle Edition &amp; 426-Page 7" × 10" Print Paperback)<br>
  <a href="https://www.amazon.com/dp/B0HVP6S931/?maas=maas_adg_8A6C8E29EEB339BB24217644D2D0B739_afap_abs&ref_=aa_maas&tag=maas">
    <img src=".github/assets/3d.jpg" alt="Kubernetes and Helm: A Primer — Homelab & Microservices Guide" width="100%">
  </a>
</p>

👉 **Get the Book:**
- **Amazon.com (US) — Kindle Edition (560 Pages) (Free on Kindle Unlimited):** [https://www.amazon.com/dp/B0HQ5QPP5L](https://www.amazon.com/dp/B0HQ5QPP5L?maas=maas_adg_BA012AF2E1EB1A9F334FC83A8C25D756_afap_abs&ref_=aa_maas&tag=maas)
- **Amazon.com (US) — 7" × 10" Print Paperback (426 Pages):** [https://www.amazon.com/dp/B0HVP6S931](https://www.amazon.com/dp/B0HVP6S931/?maas=maas_adg_8A6C8E29EEB339BB24217644D2D0B739_afap_abs&ref_=aa_maas&tag=maas)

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
