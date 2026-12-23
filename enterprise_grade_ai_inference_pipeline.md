
This is a comprehensive, step-by-step implementation guide for deploying **NVIDIA Nemotron** models using **NVIDIA Dynamo** (for distributed/agentic inference orchestration) and **NVIDIA NIM** (NVIDIA Inference Microservices), all running on a Kubernetes cluster managed by the **NVIDIA GPU Operator**.

As of late 2026, this stack represents the gold standard for enterprise-grade, distributed AI inference, specifically optimized for complex reasoning, agentic workflows, and high-throughput synthetic data generation.

---

# 📑 Table of Contents
1. [Architecture Overview](#1-architecture-overview)
2. [Prerequisites](#2-prerequisites)
3. [Phase 1: Kubernetes & GPU Operator Setup](#3-phase-1-kubernetes--gpu-operator-setup)
4. [Phase 2: NVIDIA NIM & NGC Configuration](#4-phase-2-nvidia-nim--ngc-configuration)
5. [Phase 3: Deploying NVIDIA Dynamo](#5-phase-3-deploying-nvidia-dynamo)
6. [Phase 4: Deploying Nemotron via NIM & Dynamo](#6-phase-4-deploying-nemotron-via-nim--dynamo)
7. [Phase 5: Monitoring & Observability](#7-phase-5-monitoring--observability)
8. [References & Next Steps](#8-references--next-steps)

---

## 1. Architecture Overview

*   **NVIDIA GPU Operator:** Automates the management of all NVIDIA software prerequisites in the Kubernetes cluster (drivers, container runtime, device plugin, DCGM exporter).
*   **NVIDIA NIM:** Containerized microservices that package models with optimized runtimes (TensorRT-LLM, vLLM) for one-click deployment.
*   **NVIDIA Dynamo:** An open-source distributed inference framework. It sits *above* NIM workers to handle complex agentic workflows, disaggregated prefill/decode serving, and dynamic KV-cache routing across multi-node clusters.
*   **Nemotron:** NVIDIA’s flagship family of open models (e.g., Nemotron-70B, Nemotron-4-340B) optimized for reasoning, tool-calling, and synthetic data generation.

---

## 2. Prerequisites

### Hardware
*   **Nodes:** Minimum 2x NVIDIA H100, H200, or L40S GPUs (for multi-node Dynamo distributed inference). For a single-node setup, 4x A100/H100 (80GB) is recommended for Nemotron-70B.
*   **Networking:** InfiniBand or RoCE (RDMA) is highly recommended for multi-node Tensor Parallelism (TP) and KV-cache transfers.

### Software
*   **Kubernetes:** v1.28 or newer.
*   **Helm:** v3.10+.
*   **kubectl:** Configured to access your cluster.
*   **NVIDIA AI Enterprise (NVAIE) License:** Required for production use of NIM and Dynamo.
*   **NGC API Key:** Required to pull NIM containers from the NVIDIA GPU Cloud (NGC) registry.

---

## 3. Phase 1: Kubernetes & GPU Operator Setup

The GPU Operator ensures all nodes in your Kubernetes cluster have the necessary NVIDIA drivers and container toolkit installed.

### Step 1: Add the NVIDIA Helm Repository
```bash
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
helm repo update
```

### Step 2: Install the GPU Operator
If your nodes already have NVIDIA drivers installed (e.g., via DGX OS or Ubuntu NVIDIA repos), use the `driver.enabled=false` flag. Otherwise, let the Operator install them.

```bash
# Example: Letting the Operator install the drivers automatically
helm install gpu-operator nvidia/gpu-operator \
    --namespace gpu-operator --create-namespace \
    --set driver.enabled=true \
    --set toolkit.enabled=true \
    --set mig.strategy=mixed # Enable MIG if using A100/H100 MIG profiles
```

### Step 3: Verify GPU Availability
Wait for the operator pods to become `Ready`, then verify the GPUs are exposed to Kubernetes:
```bash
kubectl get nodes -o json | jq '.items[].status.allocatable'
# You should see "nvidia.com/gpu": "<number>"
```

---

## 4. Phase 2: NVIDIA NIM & NGC Configuration

To deploy NIM containers, you must authenticate Kubernetes with the NGC registry (`nvcr.io`).

### Step 1: Create the NGC Image Pull Secret
Replace `<YOUR_NGC_API_KEY>` with your actual NGC API key.

```bash
kubectl create namespace nim-system

kubectl create secret docker-registry ngc-secret \
    --docker-server=nvcr.io \
    --docker-username='$oauthtoken' \
    --docker-password=<YOUR_NGC_API_KEY> \
    --namespace=nim-system
```

### Step 2: Add the NIM Helm Repository
```bash
helm repo add nvidia-nim https://helm.ngc.nvidia.com/nim/nvidia
helm repo update
```

---

## 5. Phase 3: Deploying NVIDIA Dynamo

**Dynamo** is deployed as a control plane that manages a fleet of NIM workers. It enables disaggregated serving (separating prefill and decode phases onto different GPU pools) and dynamic KV-cache routing for agentic AI.

### Step 1: Install Dynamo via Helm
```bash
helm repo add nvidia-dynamo https://helm.ngc.nvidia.com/nvidia/dynamo
helm repo update

helm install dynamo nvidia-dynamo/dynamo \
    --namespace dynamo-system --create-namespace \
    --set controller.replicas=2 \
    --set etcd.enabled=true
```

### Step 2: Configure Dynamo Routing Policies
Create a ConfigMap to define how Dynamo routes requests. For Nemotron, we want to optimize for long-context reasoning and tool-calling.

```yaml
# dynamo-routing-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: dynamo-routing-policy
  namespace: nim-system
data:
  policy.json: |
    {
      "routing_strategy": "kv_cache_aware",
      "disaggregation": {
        "enabled": true,
        "prefill_pool": "nemotron-prefill-workers",
        "decode_pool": "nemotron-decode-workers"
      },
      "kv_cache_transfer": {
        "protocol": "rdma",
        "compression": "lz4"
      }
    }
```
Apply the ConfigMap:
```bash
kubectl apply -f dynamo-routing-config.yaml -n nim-system
```

---

## 6. Phase 4: Deploying Nemotron via NIM & Dynamo

We will deploy the **Nemotron-70B-Instruct** model. Because it is a 70B parameter model, we will use Tensor Parallelism (TP) and integrate it with Dynamo for distributed inference.

### Step 1: Create the NIM Deployment Manifest
Create a file named `nemotron-nim-deployment.yaml`. This defines the NIM workers that Dynamo will orchestrate.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nemotron-70b-nim
  namespace: nim-system
  labels:
    app: nemotron-nim
    dynamo.nvidia.com/role: worker
spec:
  replicas: 2 # 2 Nodes for distributed TP
  selector:
    matchLabels:
      app: nemotron-nim
  template:
    metadata:
      labels:
        app: nemotron-nim
        dynamo.nvidia.com/role: worker
    spec:
      imagePullSecrets:
        - name: ngc-secret
      containers:
        - name: nim-container
          # Nemotron 70B NIM Image
          image: nvcr.io/nim/nvidia/nemotron-70b-instruct:24.12
          ports:
            - containerPort: 8000
              name: http
          env:
            - name: NIM_MANIFEST_PROFILE
              value: "92475e85-8e3e-42dc-a25f-1f985c24a9fc" # Nemotron 70B profile
            - name: NGC_API_KEY
              valueFrom:
                secretKeyRef:
                  name: ngc-secret
                  key: password
            - name: NIM_TENSOR_PARALLEL_SIZE
              value: "4" # Assuming 4 GPUs per node
            - name: NIM_ENABLE_RDMA
              value: "true"
            - name: DYNAMO_WORKER_ID
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
          resources:
            limits:
              nvidia.com/gpu: 4
            requests:
              nvidia.com/gpu: 4
          volumeMounts:
            - name: shm
              mountPath: /dev/shm
      volumes:
        - name: shm
          emptyDir:
            medium: Memory
            sizeLimit: 16Gi # Crucial for TensorRT-LLM inter-process communication
```

Apply the deployment:
```bash
kubectl apply -f nemotron-nim-deployment.yaml
```

### Step 2: Expose via Dynamo Ingress
Instead of a standard Kubernetes Service, we expose the endpoint through the Dynamo Gateway, which handles the KV-cache routing and load balancing.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nemotron-dynamo-ingress
  namespace: nim-system
  annotations:
    dynamo.nvidia.com/routing-policy: "dynamo-routing-policy"
spec:
  ingressClassName: nginx-dynamo
  rules:
    - host: nemotron.your-domain.com
      http:
        paths:
          - path: /v1
            pathType: Prefix
            backend:
              service:
                name: dynamo-gateway
                port:
                  number: 80
```

### Step 3: Test the Nemotron Endpoint
Once the pods are `Running` and Dynamo has registered the workers, test the OpenAI-compatible API:

```bash
curl -X POST "https://nemotron.your-domain.com/v1/chat/completions" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "nemotron-70b-instruct",
    "messages": [
      {"role": "system", "content": "You are an expert AI assistant using Nemotron."},
      {"role": "user", "content": "Generate a synthetic dataset schema for a retail banking churn prediction model."}
    ],
    "max_tokens": 1024,
    "temperature": 0.7
  }'
```

---

## 7. Phase 5: Monitoring & Observability

The GPU Operator automatically deploys the **DCGM Exporter**, which exposes GPU metrics to Prometheus.

### Step 1: Enable Prometheus & Grafana
If you don't have a monitoring stack, deploy the `kube-prometheus-stack`:
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kube-prometheus prometheus-community/kube-prometheus-stack \
    --namespace monitoring --create-namespace
```

### Step 2: Verify DCGM Metrics
The GPU Operator creates a `ServiceMonitor` for DCGM automatically. You can verify GPU utilization, memory usage, and Tensor Core activity in Grafana.

*   **Key Metrics to Watch for Dynamo/NIM:**
    *   `DCGM_FI_DEV_GPU_UTIL`: Overall GPU compute utilization.
    *   `DCGM_FI_DEV_FB_USED`: Framebuffer (VRAM) memory usage.
    *   `nim_inference_latency_ms`: End-to-end latency (exposed by NIM).
    *   `dynamo_kv_cache_hit_ratio`: Efficiency of Dynamo's KV-cache routing (crucial for agentic workflows).

---

## 8. References & Next Steps

### Official Documentation
*   **NVIDIA GPU Operator:** [docs.nvidia.com/datacenter/cloud-native/gpu-operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/)
*   **NVIDIA NIM:** [docs.nvidia.com/nim/large-language-models](https://docs.nvidia.com/nim/large-language-models/latest/)
*   **NVIDIA Dynamo:** [github.com/ai-foundry/dynamo](https://github.com/ai-foundry/dynamo) (Open Source Repo)
*   **Nemotron Models:** [catalog.ngc.nvidia.com/orgs/nvidia/teams/nemotron](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/nemotron)

### Best Practices for 2026
1.  **Disaggregated Serving:** Always use Dynamo's disaggregated prefill/decode for Nemotron models when handling long-context inputs (e.g., RAG, large document analysis). It drastically reduces Time-To-First-Token (TTFT).
2.  **MIG (Multi-Instance GPU):** If you are running smaller Nemotron variants (like Nemotron-4 15B) alongside other models, partition your H100s using MIG to isolate workloads and guarantee QoS.
3.  **Agentic Tool Calling:** Nemotron is heavily optimized for tool-calling. Use Dynamo's session-affinity routing to ensure that multi-step agentic chains keep their KV-cache warm on the same GPU node, reducing inter-node RDMA traffic.
