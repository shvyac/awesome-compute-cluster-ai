# Awesome Compute Cluster AI

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

English | [日本語](README.ja.md)

A curated list of open-source tools for **running compute clusters with AI**: MCP servers, agent skills and LLM inference on clusters, plus the schedulers (Slurm, Kubernetes, Ray), GPU monitoring and containers they depend on.

For general HPC tools, see [awesome-hpc](https://github.com/shvyac/awesome-hpc). Badges show GitHub stars and last commit.

## Contents

- [MCP Servers for Clusters](#mcp-servers-for-clusters)
- [Agent Skills and AI Operators](#agent-skills-and-ai-operators)
- [LLM Inference and AI Training on Clusters](#llm-inference-and-ai-training-on-clusters)
- [Schedulers and Orchestration](#schedulers-and-orchestration)
- [Job Submission and Terminal UIs](#job-submission-and-terminal-uis)
- [Web Portals and Dashboards](#web-portals-and-dashboards)
- [GPU and Cluster Monitoring](#gpu-and-cluster-monitoring)
- [Containers and GPU Runtime](#containers-and-gpu-runtime)
- [Deployment and Administration](#deployment-and-administration)
- [Suggested Starting Points](#suggested-starting-points)
- [Using AI Agents Safely](#using-ai-agents-safely)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

## MCP Servers for Clusters

Let an AI assistant submit, watch and cancel jobs, or read cluster state. Most Slurm servers here are young, small projects: start with a test account and read-only use.

- [Charlie-Z-work/slurm-mcp-server](https://github.com/Charlie-Z-work/slurm-mcp-server) ![GitHub stars](https://img.shields.io/github/stars/Charlie-Z-work/slurm-mcp-server?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Charlie-Z-work/slurm-mcp-server?style=flat&label=commit) - Single-file, zero-dependency MCP server for Slurm with job watching and desktop notifications.
- [WenzhuoXu/slurm-mcp](https://github.com/WenzhuoXu/slurm-mcp) ![GitHub stars](https://img.shields.io/github/stars/WenzhuoXu/slurm-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/WenzhuoXu/slurm-mcp?style=flat&label=commit) - Drives Slurm clusters over SSH from a Claude Code session: submit, monitor, balance across partitions, collect results.
- [xpluspro/Awaitless](https://github.com/xpluspro/Awaitless) ![GitHub stars](https://img.shields.io/github/stars/xpluspro/Awaitless?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/xpluspro/Awaitless?style=flat&label=commit) - Durable MCP tasks on machines you already own: local, SSH and Slurm.
- [gbrlpzz/eth-euler-hpc-mcp](https://github.com/gbrlpzz/eth-euler-hpc-mcp) ![GitHub stars](https://img.shields.io/github/stars/gbrlpzz/eth-euler-hpc-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/gbrlpzz/eth-euler-hpc-mcp?style=flat&label=commit) - MCP server, CLI and agent skill for ETH Zürich's Euler cluster, with enforced resource limits; a useful model for site-specific guardrails.
- [The66user/dft-autopilot-mcp](https://github.com/The66user/dft-autopilot-mcp) ![GitHub stars](https://img.shields.io/github/stars/The66user/dft-autopilot-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/The66user/dft-autopilot-mcp?style=flat&label=commit) - Runs DFT chemistry jobs (Quantum ESPRESSO, VASP, Gaussian) on your own cluster through MCP.
- [containers/kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server) ![GitHub stars](https://img.shields.io/github/stars/containers/kubernetes-mcp-server?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/containers/kubernetes-mcp-server?style=flat&label=commit) - MCP server for Kubernetes and OpenShift.
- [Flux159/mcp-server-kubernetes](https://github.com/Flux159/mcp-server-kubernetes) ![GitHub stars](https://img.shields.io/github/stars/Flux159/mcp-server-kubernetes?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Flux159/mcp-server-kubernetes?style=flat&label=commit) - MCP server for Kubernetes management commands.
- [grafana/mcp-grafana](https://github.com/grafana/mcp-grafana) ![GitHub stars](https://img.shields.io/github/stars/grafana/mcp-grafana?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/grafana/mcp-grafana?style=flat&label=commit) - MCP server for Grafana, maintained by Grafana Labs.
- [pab1it0/prometheus-mcp-server](https://github.com/pab1it0/prometheus-mcp-server) ![GitHub stars](https://img.shields.io/github/stars/pab1it0/prometheus-mcp-server?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/pab1it0/prometheus-mcp-server?style=flat&label=commit) - Lets agents query and analyze Prometheus metrics.

## Agent Skills and AI Operators

Skills and agents that know cluster workflows, plus AI helpers that diagnose cluster problems.

- [SciMate-AI/HPC-Skills](https://github.com/SciMate-AI/HPC-Skills) ![GitHub stars](https://img.shields.io/github/stars/SciMate-AI/HPC-Skills?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/SciMate-AI/HPC-Skills?style=flat&label=commit) - Portable agent skills for HPC and CAE workflows: OpenFOAM, LS-DYNA, CalculiX, MPI, GPU, Spack and cluster orchestration.
- [RIKEN-RCCS/HPC-Agentic-SDK](https://github.com/RIKEN-RCCS/HPC-Agentic-SDK) ![GitHub stars](https://img.shields.io/github/stars/RIKEN-RCCS/HPC-Agentic-SDK?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/RIKEN-RCCS/HPC-Agentic-SDK?style=flat&label=commit) - Skills and MCP servers from RIKEN R-CCS for developing, benchmarking and tuning HPC code, with packs for its own machines and Fugaku.
- [HeshamFS/materials-simulation-skills](https://github.com/HeshamFS/materials-simulation-skills) ![GitHub stars](https://img.shields.io/github/stars/HeshamFS/materials-simulation-skills?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/HeshamFS/materials-simulation-skills?style=flat&label=commit) - Agent skills for computational materials science: solvers, meshing, convergence, V&V and HPC workflows.
- [bioteam/claude-science-hpc-integrations](https://github.com/bioteam/claude-science-hpc-integrations) ![GitHub stars](https://img.shields.io/github/stars/bioteam/claude-science-hpc-integrations?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/bioteam/claude-science-hpc-integrations?style=flat&label=commit) - Claude skills and how-tos for scientific and HPC integrations (Slurm, AWS ParallelCluster, GROMACS and more).
- [Lyken17/slurm-doc-markdown](https://github.com/Lyken17/slurm-doc-markdown) ![GitHub stars](https://img.shields.io/github/stars/Lyken17/slurm-doc-markdown?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Lyken17/slurm-doc-markdown?style=flat&label=commit) - Slurm documentation converted to Markdown for use by skills, MCP servers and LLMs.
- [k8sgpt-ai/k8sgpt](https://github.com/k8sgpt-ai/k8sgpt) ![GitHub stars](https://img.shields.io/github/stars/k8sgpt-ai/k8sgpt?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/k8sgpt-ai/k8sgpt?style=flat&label=commit) - AI-assisted diagnosis of Kubernetes cluster problems.
- [kagent-dev/kagent](https://github.com/kagent-dev/kagent) ![GitHub stars](https://img.shields.io/github/stars/kagent-dev/kagent?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/kagent-dev/kagent?style=flat&label=commit) - Cloud-native framework for running AI agents on Kubernetes (CNCF).
- [andylizf/open-daytona](https://github.com/andylizf/open-daytona) ![GitHub stars](https://img.shields.io/github/stars/andylizf/open-daytona?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/andylizf/open-daytona?style=flat&label=commit) - Self-hosted, rootless sandboxes for agent reinforcement learning on Slurm; very new (Nov 2026).

## LLM Inference and AI Training on Clusters

Tools for running models on shared GPU nodes.

- [vllm-project/vllm](https://github.com/vllm-project/vllm) ![GitHub stars](https://img.shields.io/github/stars/vllm-project/vllm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/vllm-project/vllm?style=flat&label=commit) - High-throughput, memory-efficient LLM inference and serving engine.
- [VectorInstitute/vector-inference](https://github.com/VectorInstitute/vector-inference) ![GitHub stars](https://img.shields.io/github/stars/VectorInstitute/vector-inference?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/VectorInstitute/vector-inference?style=flat&label=commit) - Runs LLM inference servers on Slurm clusters.
- [NVIDIA/srt-slurm](https://github.com/NVIDIA/srt-slurm) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/srt-slurm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/srt-slurm?style=flat&label=commit) - srtctl: declarative YAML recipes for distributed LLM inference benchmarks on Slurm; ships an agent skill and MCP server.
- [awslabs/awsome-distributed-ai](https://github.com/awslabs/awsome-distributed-ai) ![GitHub stars](https://img.shields.io/github/stars/awslabs/awsome-distributed-ai?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/awslabs/awsome-distributed-ai?style=flat&label=commit) - Reference architectures and examples for distributed training and inference on AWS.
- [stas00/ml-engineering](https://github.com/stas00/ml-engineering) ![GitHub stars](https://img.shields.io/github/stars/stas00/ml-engineering?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/stas00/ml-engineering?style=flat&label=commit) - Open book on machine learning engineering: clusters, GPUs, storage, networking and debugging.
- [traceopt-ai/traceml](https://github.com/traceopt-ai/traceml) ![GitHub stars](https://img.shields.io/github/stars/traceopt-ai/traceml?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/traceopt-ai/traceml?style=flat&label=commit) - Finds why PyTorch training is slow and compares runs.

## Schedulers and Orchestration

The layer that decides which job runs where.

- [SchedMD/slurm](https://github.com/SchedMD/slurm) ![GitHub stars](https://img.shields.io/github/stars/SchedMD/slurm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/SchedMD/slurm?style=flat&label=commit) - The Slurm workload manager.
- [SlinkyProject/slurm-operator](https://github.com/SlinkyProject/slurm-operator) ![GitHub stars](https://img.shields.io/github/stars/SlinkyProject/slurm-operator?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/SlinkyProject/slurm-operator?style=flat&label=commit) - Runs Slurm on Kubernetes (Slinky project).
- [SlinkyProject/slurm-bridge](https://github.com/SlinkyProject/slurm-bridge) ![GitHub stars](https://img.shields.io/github/stars/SlinkyProject/slurm-bridge?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/SlinkyProject/slurm-bridge?style=flat&label=commit) - Uses Slurm as a Kubernetes scheduler.
- [nebius/soperator](https://github.com/nebius/soperator) ![GitHub stars](https://img.shields.io/github/stars/nebius/soperator?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/nebius/soperator?style=flat&label=commit) - Another Kubernetes operator for Slurm clusters.
- [kubernetes-sigs/kueue](https://github.com/kubernetes-sigs/kueue) ![GitHub stars](https://img.shields.io/github/stars/kubernetes-sigs/kueue?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/kubernetes-sigs/kueue?style=flat&label=commit) - Kubernetes-native job queueing.
- [volcano-sh/volcano](https://github.com/volcano-sh/volcano) ![GitHub stars](https://img.shields.io/github/stars/volcano-sh/volcano?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/volcano-sh/volcano?style=flat&label=commit) - Cloud-native batch system for Kubernetes (CNCF).
- [ray-project/ray](https://github.com/ray-project/ray) ![GitHub stars](https://img.shields.io/github/stars/ray-project/ray?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ray-project/ray?style=flat&label=commit) - Distributed compute engine for Python and AI workloads.
- [skypilot-org/skypilot](https://github.com/skypilot-org/skypilot) ![GitHub stars](https://img.shields.io/github/stars/skypilot-org/skypilot?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/skypilot-org/skypilot?style=flat&label=commit) - Runs AI workloads across Slurm, Kubernetes and clouds.
- [dstackai/dstack](https://github.com/dstackai/dstack) ![GitHub stars](https://img.shields.io/github/stars/dstackai/dstack?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/dstackai/dstack?style=flat&label=commit) - Orchestration for AI workloads on GPU clouds, Kubernetes, VMs and bare metal.
- [AndPuQing/gflow](https://github.com/AndPuQing/gflow) ![GitHub stars](https://img.shields.io/github/stars/AndPuQing/gflow?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/AndPuQing/gflow?style=flat&label=commit) - Lightweight GPU job scheduler for a single node.
- [dsx-ai-factory/topograph](https://github.com/dsx-ai-factory/topograph) ![GitHub stars](https://img.shields.io/github/stars/dsx-ai-factory/topograph?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/dsx-ai-factory/topograph?style=flat&label=commit) - Discovers cluster network topology for topology-aware scheduling.

## Job Submission and Terminal UIs

Everyday tools for people who use the cluster.

- [facebookincubator/submitit](https://github.com/facebookincubator/submitit) ![GitHub stars](https://img.shields.io/github/stars/facebookincubator/submitit?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/facebookincubator/submitit?style=flat&label=commit) - Submits Python functions as Slurm jobs.
- [PySlurm/pyslurm](https://github.com/PySlurm/pyslurm) ![GitHub stars](https://img.shields.io/github/stars/PySlurm/pyslurm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/PySlurm/pyslurm?style=flat&label=commit) - Python interface to Slurm.
- [TUM-DAML/seml](https://github.com/TUM-DAML/seml) ![GitHub stars](https://img.shields.io/github/stars/TUM-DAML/seml?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/TUM-DAML/seml?style=flat&label=commit) - Experiment management library for Slurm.
- [mbhall88/ssubmit](https://github.com/mbhall88/ssubmit) ![GitHub stars](https://img.shields.io/github/stars/mbhall88/ssubmit?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/mbhall88/ssubmit?style=flat&label=commit) - Submits sbatch jobs without writing a script.
- [karimknaebel/turm](https://github.com/karimknaebel/turm) ![GitHub stars](https://img.shields.io/github/stars/karimknaebel/turm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/karimknaebel/turm?style=flat&label=commit) - Terminal UI for Slurm.
- [wjwei-handsome/Slurmer](https://github.com/wjwei-handsome/Slurmer) ![GitHub stars](https://img.shields.io/github/stars/wjwei-handsome/Slurmer?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/wjwei-handsome/Slurmer?style=flat&label=commit) - Terminal UI for monitoring and managing Slurm jobs.
- [hill/lazyslurm](https://github.com/hill/lazyslurm) ![GitHub stars](https://img.shields.io/github/stars/hill/lazyslurm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/hill/lazyslurm?style=flat&label=commit) - lazygit-style terminal UI for Slurm.

## Web Portals and Dashboards

Browser access for users and at-a-glance status for administrators.

- [OSC/ondemand](https://github.com/OSC/ondemand) ![GitHub stars](https://img.shields.io/github/stars/OSC/ondemand?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/OSC/ondemand?style=flat&label=commit) - Open OnDemand: interactive HPC access through a web browser.
- [rackslab/Slurm-web](https://github.com/rackslab/Slurm-web) ![GitHub stars](https://img.shields.io/github/stars/rackslab/Slurm-web?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/rackslab/Slurm-web?style=flat&label=commit) - Web interface for Slurm HPC and AI clusters.
- [thediymaker/slurm-node-dashboard](https://github.com/thediymaker/slurm-node-dashboard) ![GitHub stars](https://img.shields.io/github/stars/thediymaker/slurm-node-dashboard?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/thediymaker/slurm-node-dashboard?style=flat&label=commit) - Status page for Slurm nodes.
- [NERSC/jupyterlab-slurm](https://github.com/NERSC/jupyterlab-slurm) ![GitHub stars](https://img.shields.io/github/stars/NERSC/jupyterlab-slurm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/NERSC/jupyterlab-slurm?style=flat&label=commit) - JupyterLab extension for Slurm.

## GPU and Cluster Monitoring

Metrics from the GPU up to the job, which is also the data an AI operator needs.

- [NVIDIA/dcgm-exporter](https://github.com/NVIDIA/dcgm-exporter) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/dcgm-exporter?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/dcgm-exporter?style=flat&label=commit) - NVIDIA GPU telemetry for Prometheus.
- [facebookresearch/gcm](https://github.com/facebookresearch/gcm) ![GitHub stars](https://img.shields.io/github/stars/facebookresearch/gcm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/facebookresearch/gcm?style=flat&label=commit) - Monitoring for large-scale AI research clusters, from Meta.
- [last9/gpu-telemetry](https://github.com/last9/gpu-telemetry) ![GitHub stars](https://img.shields.io/github/stars/last9/gpu-telemetry?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/last9/gpu-telemetry?style=flat&label=commit) - Ties GPU metrics to the Kubernetes pod or Slurm job using the GPU.
- [ceems-dev/ceems](https://github.com/ceems-dev/ceems) ![GitHub stars](https://img.shields.io/github/stars/ceems-dev/ceems?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ceems-dev/ceems?style=flat&label=commit) - Energy, emissions and performance metrics per job for Slurm, Kubernetes and others.
- [rivosinc/prometheus-slurm-exporter](https://github.com/rivosinc/prometheus-slurm-exporter) ![GitHub stars](https://img.shields.io/github/stars/rivosinc/prometheus-slurm-exporter?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/rivosinc/prometheus-slurm-exporter?style=flat&label=commit) - Exports Slurm metrics to Prometheus.
- [SckyzO/slurm_exporter](https://github.com/SckyzO/slurm_exporter) ![GitHub stars](https://img.shields.io/github/stars/SckyzO/slurm_exporter?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/SckyzO/slurm_exporter?style=flat&label=commit) - Slurm exporter covering CPU and GPU accounting, nodes, jobs and scheduler statistics.
- [utkuozdemir/nvidia_gpu_exporter](https://github.com/utkuozdemir/nvidia_gpu_exporter) ![GitHub stars](https://img.shields.io/github/stars/utkuozdemir/nvidia_gpu_exporter?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/utkuozdemir/nvidia_gpu_exporter?style=flat&label=commit) - Prometheus exporter based on nvidia-smi or NVML.
- [XuehaiPan/nvitop](https://github.com/XuehaiPan/nvitop) ![GitHub stars](https://img.shields.io/github/stars/XuehaiPan/nvitop?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/XuehaiPan/nvitop?style=flat&label=commit) - Interactive NVIDIA GPU process viewer.
- [Syllo/nvtop](https://github.com/Syllo/nvtop) ![GitHub stars](https://img.shields.io/github/stars/Syllo/nvtop?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Syllo/nvtop?style=flat&label=commit) - GPU and accelerator process monitor for several vendors.
- [lablup/all-smi](https://github.com/lablup/all-smi) ![GitHub stars](https://img.shields.io/github/stars/lablup/all-smi?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/lablup/all-smi?style=flat&label=commit) - Command-line GPU hardware monitor.

## Containers and GPU Runtime

Run the same software stack on every node.

- [apptainer/apptainer](https://github.com/apptainer/apptainer) ![GitHub stars](https://img.shields.io/github/stars/apptainer/apptainer?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/apptainer/apptainer?style=flat&label=commit) - Application containers for Linux, common on HPC systems.
- [NVIDIA/pyxis](https://github.com/NVIDIA/pyxis) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/pyxis?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/pyxis?style=flat&label=commit) - Container plugin for Slurm.
- [NVIDIA/enroot](https://github.com/NVIDIA/enroot) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/enroot?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/enroot?style=flat&label=commit) - Turns container images into unprivileged sandboxes; often paired with Pyxis.
- [NVIDIA/gpu-operator](https://github.com/NVIDIA/gpu-operator) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/gpu-operator?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/gpu-operator?style=flat&label=commit) - Creates, configures and manages GPUs in Kubernetes.

## Deployment and Administration

Build a cluster, or a small copy of one for testing.

- [giovtorres/slurm-docker-cluster](https://github.com/giovtorres/slurm-docker-cluster) ![GitHub stars](https://img.shields.io/github/stars/giovtorres/slurm-docker-cluster?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/giovtorres/slurm-docker-cluster?style=flat&label=commit) - Slurm cluster in Docker Compose; a safe place to test MCP servers and agents.
- [stackhpc/ansible-slurm-appliance](https://github.com/stackhpc/ansible-slurm-appliance) ![GitHub stars](https://img.shields.io/github/stars/stackhpc/ansible-slurm-appliance?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/stackhpc/ansible-slurm-appliance?style=flat&label=commit) - Slurm-based HPC environment driven by Ansible.
- [galaxyproject/ansible-slurm](https://github.com/galaxyproject/ansible-slurm) ![GitHub stars](https://img.shields.io/github/stars/galaxyproject/ansible-slurm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/galaxyproject/ansible-slurm?style=flat&label=commit) - Ansible role for installing and managing Slurm.
- [OleHolmNielsen/Slurm_tools](https://github.com/OleHolmNielsen/Slurm_tools) ![GitHub stars](https://img.shields.io/github/stars/OleHolmNielsen/Slurm_tools?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/OleHolmNielsen/Slurm_tools?style=flat&label=commit) - Collection of Slurm administration tools.
- [neilmunday/slurm-mail](https://github.com/neilmunday/slurm-mail) ![GitHub stars](https://img.shields.io/github/stars/neilmunday/slurm-mail?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/neilmunday/slurm-mail?style=flat&label=commit) - Replaces Slurm's e-mails with more detailed job reports.
- [Azure/cyclecloud-slurm](https://github.com/Azure/cyclecloud-slurm) ![GitHub stars](https://img.shields.io/github/stars/Azure/cyclecloud-slurm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Azure/cyclecloud-slurm?style=flat&label=commit) - Slurm clusters on Azure CycleCloud.
- [aws-samples/aws-hpc-recipes](https://github.com/aws-samples/aws-hpc-recipes) ![GitHub stars](https://img.shields.io/github/stars/aws-samples/aws-hpc-recipes?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/aws-samples/aws-hpc-recipes?style=flat&label=commit) - Example recipes for building HPC systems on AWS.

## Suggested Starting Points

| Goal | Combination |
|---|---|
| Try AI with Slurm safely | slurm-docker-cluster + slurm-mcp-server |
| Ask an AI how the GPUs are being used | dcgm-exporter + Prometheus + prometheus-mcp-server or mcp-grafana |
| Serve an LLM on shared GPUs | Slurm + Pyxis / Enroot + vLLM or vector-inference |
| Let an agent help with CAE jobs | HPC-Skills + a Slurm MCP server |

## Using AI Agents Safely

- Use a dedicated account; never give an agent root or Slurm administrator rights.
- Start read-only, and have a person approve job submission and cancellation.
- Set limits on time, GPUs and concurrent jobs in the scheduler, not in the prompt.
- Test on a non-production cluster first, and keep a log of what the agent did.

## Related Lists

- [shvyac/awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-hpc?style=flat&label=commit) - General HPC tools: compilers, MPI, file systems, provisioning and more. See it for anything not specific to AI.
- [dstdev/awesome-hpc](https://github.com/dstdev/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/dstdev/awesome-hpc?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/dstdev/awesome-hpc?style=flat&label=commit) - The original HPC list that shvyac/awesome-hpc is forked from.
- [coderonion/awesome-cuda-and-hpc](https://github.com/coderonion/awesome-cuda-and-hpc) ![GitHub stars](https://img.shields.io/github/stars/coderonion/awesome-cuda-and-hpc?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/coderonion/awesome-cuda-and-hpc?style=flat&label=commit) - CUDA and high performance computing projects.
- [kjrstory/awesome-cloud-hpc](https://github.com/kjrstory/awesome-cloud-hpc) ![GitHub stars](https://img.shields.io/github/stars/kjrstory/awesome-cloud-hpc?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/kjrstory/awesome-cloud-hpc?style=flat&label=commit) - Cloud HPC resources.

## Contributing

Pull requests are welcome. Use official URLs and a short description, and prefer maintained projects. No Wikipedia links. Update both `README.md` and `README.ja.md` when you can.

## shvyac's awesome lists

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-dev-tools?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-ai-dev-tools?style=flat&label=commit)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=commit)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=commit)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-audio-softwares?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-audio-softwares?style=flat&label=commit)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-cae?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-automotive-cae?style=flat&label=commit)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-todo-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-automotive-todo-mcp?style=flat&label=commit)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=commit)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ballroom-dance?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-ballroom-dance?style=flat&label=commit)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cad-cae?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-cad-cae?style=flat&label=commit)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cms-ai?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-cms-ai?style=flat&label=commit)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-compute-cluster-ai?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-compute-cluster-ai?style=flat&label=commit)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-dashboards-visualization?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-dashboards-visualization?style=flat&label=commit)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ghost-artists?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-ghost-artists?style=flat&label=commit)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hamradio?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-hamradio?style=flat&label=commit)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-hpc?style=flat&label=commit)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-iso27001-isms-tools?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-iso27001-isms-tools?style=flat&label=commit)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-local-llm?style=flat&label=commit)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-m5stack-arduino?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-m5stack-arduino?style=flat&label=commit)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-map-gis?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-map-gis?style=flat&label=commit)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-mcp-ai?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-mcp-ai?style=flat&label=commit)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-meshless-cae?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-meshless-cae?style=flat&label=commit)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-online-services?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-online-services?style=flat&label=commit)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-open-source-solvers?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-open-source-solvers?style=flat&label=commit)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-osint-ai?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-osint-ai?style=flat&label=commit)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-physical-ai-kaizen?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-physical-ai-kaizen?style=flat&label=commit)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-quantum?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-quantum?style=flat&label=commit)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-redmine-ai?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-redmine-ai?style=flat&label=commit)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-requirements-system-ai?style=flat&label=commit)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-trading-stock?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-trading-stock?style=flat&label=commit)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-web-app-design?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-web-app-design?style=flat&label=commit)
