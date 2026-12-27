# Awesome Compute Cluster AI

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

English | [日本語](README.ja.md)

A curated list of open-source tools for **running compute clusters with AI**: MCP servers, agent skills and LLM inference on clusters, plus the schedulers (Slurm, Kubernetes, Ray), GPU monitoring and containers they depend on.

For general HPC tools, see [awesome-hpc](https://github.com/shvyac/awesome-hpc). Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Contents

- [MCP Servers for Clusters](#mcp-servers-for-clusters)
- [Agent Skills and AI Operators](#agent-skills-and-ai-operators)
- [LLM Inference and AI Training on Clusters](#llm-inference-and-ai-training-on-clusters)
- [Schedulers and Orchestration](#schedulers-and-orchestration)
- [Job Submission and Terminal UIs](#job-submission-and-terminal-uis)
- [Web Portals and Dashboards](#web-portals-and-dashboards)
- [GPU and Cluster Monitoring](#gpu-and-cluster-monitoring)
- [Containers and GPU Runtime](#containers-and-gpu-runtime)
- [Storage and File Systems](#storage-and-file-systems)
- [Deployment and Administration](#deployment-and-administration)
- [Suggested Starting Points](#suggested-starting-points)
- [Using AI Agents Safely](#using-ai-agents-safely)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

## MCP Servers for Clusters

Let an AI assistant submit, watch and cancel jobs, or read cluster state. Most Slurm servers here are young, small projects: start with a test account and read-only use.

- [Charlie-Z-work/slurm-mcp-server](https://github.com/Charlie-Z-work/slurm-mcp-server) ![](https://shvyac.github.io/b/Charlie-Z-work/slurm-mcp-server.svg) - Single-file, zero-dependency MCP server for Slurm with job watching and desktop notifications.
- [WenzhuoXu/slurm-mcp](https://github.com/WenzhuoXu/slurm-mcp) ![](https://shvyac.github.io/b/WenzhuoXu/slurm-mcp.svg) - Drives Slurm clusters over SSH from a Claude Code session: submit, monitor, balance across partitions, collect results.
- [xpluspro/Awaitless](https://github.com/xpluspro/Awaitless) ![](https://shvyac.github.io/b/xpluspro/Awaitless.svg) - Durable MCP tasks on machines you already own: local, SSH and Slurm.
- [gbrlpzz/eth-euler-hpc-mcp](https://github.com/gbrlpzz/eth-euler-hpc-mcp) ![](https://shvyac.github.io/b/gbrlpzz/eth-euler-hpc-mcp.svg) - MCP server, CLI and agent skill for ETH Zürich's Euler cluster, with enforced resource limits; a useful model for site-specific guardrails.
- [The66user/dft-autopilot-mcp](https://github.com/The66user/dft-autopilot-mcp) ![](https://shvyac.github.io/b/The66user/dft-autopilot-mcp.svg) - Runs DFT chemistry jobs (Quantum ESPRESSO, VASP, Gaussian) on your own cluster through MCP.
- [containers/kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server) ![](https://shvyac.github.io/b/containers/kubernetes-mcp-server.svg) - MCP server for Kubernetes and OpenShift.
- [Flux159/mcp-server-kubernetes](https://github.com/Flux159/mcp-server-kubernetes) ![](https://shvyac.github.io/b/Flux159/mcp-server-kubernetes.svg) - MCP server for Kubernetes management commands.
- [grafana/mcp-grafana](https://github.com/grafana/mcp-grafana) ![](https://shvyac.github.io/b/grafana/mcp-grafana.svg) - MCP server for Grafana, maintained by Grafana Labs.
- [pab1it0/prometheus-mcp-server](https://github.com/pab1it0/prometheus-mcp-server) ![](https://shvyac.github.io/b/pab1it0/prometheus-mcp-server.svg) - Lets agents query and analyze Prometheus metrics.

## Agent Skills and AI Operators

Skills and agents that know cluster workflows, plus AI helpers that diagnose cluster problems.

- [SciMate-AI/HPC-Skills](https://github.com/SciMate-AI/HPC-Skills) ![](https://shvyac.github.io/b/SciMate-AI/HPC-Skills.svg) - Portable agent skills for HPC and CAE workflows: OpenFOAM, LS-DYNA, CalculiX, MPI, GPU, Spack and cluster orchestration.
- [RIKEN-RCCS/HPC-Agentic-SDK](https://github.com/RIKEN-RCCS/HPC-Agentic-SDK) ![](https://shvyac.github.io/b/RIKEN-RCCS/HPC-Agentic-SDK.svg) - Skills and MCP servers from RIKEN R-CCS for developing, benchmarking and tuning HPC code, with packs for its own machines and Fugaku.
- [HeshamFS/materials-simulation-skills](https://github.com/HeshamFS/materials-simulation-skills) ![](https://shvyac.github.io/b/HeshamFS/materials-simulation-skills.svg) - Agent skills for computational materials science: solvers, meshing, convergence, V&V and HPC workflows.
- [bioteam/claude-science-hpc-integrations](https://github.com/bioteam/claude-science-hpc-integrations) ![](https://shvyac.github.io/b/bioteam/claude-science-hpc-integrations.svg) - Claude skills and how-tos for scientific and HPC integrations (Slurm, AWS ParallelCluster, GROMACS and more).
- [Lyken17/slurm-doc-markdown](https://github.com/Lyken17/slurm-doc-markdown) ![](https://shvyac.github.io/b/Lyken17/slurm-doc-markdown.svg) - Slurm documentation converted to Markdown for use by skills, MCP servers and LLMs.
- [k8sgpt-ai/k8sgpt](https://github.com/k8sgpt-ai/k8sgpt) ![](https://shvyac.github.io/b/k8sgpt-ai/k8sgpt.svg) - AI-assisted diagnosis of Kubernetes cluster problems.
- [kagent-dev/kagent](https://github.com/kagent-dev/kagent) ![](https://shvyac.github.io/b/kagent-dev/kagent.svg) - Cloud-native framework for running AI agents on Kubernetes (CNCF).
- [andylizf/open-daytona](https://github.com/andylizf/open-daytona) ![](https://shvyac.github.io/b/andylizf/open-daytona.svg) - Self-hosted, rootless sandboxes for agent reinforcement learning on Slurm; very new (Nov 2026).

## LLM Inference and AI Training on Clusters

Tools for running models on shared GPU nodes.

- [vllm-project/vllm](https://github.com/vllm-project/vllm) ![](https://shvyac.github.io/b/vllm-project/vllm.svg) - High-throughput, memory-efficient LLM inference and serving engine.
- [VectorInstitute/vector-inference](https://github.com/VectorInstitute/vector-inference) ![](https://shvyac.github.io/b/VectorInstitute/vector-inference.svg) - Runs LLM inference servers on Slurm clusters.
- [NVIDIA/srt-slurm](https://github.com/NVIDIA/srt-slurm) ![](https://shvyac.github.io/b/NVIDIA/srt-slurm.svg) - srtctl: declarative YAML recipes for distributed LLM inference benchmarks on Slurm; ships an agent skill and MCP server.
- [awslabs/awsome-distributed-ai](https://github.com/awslabs/awsome-distributed-ai) ![](https://shvyac.github.io/b/awslabs/awsome-distributed-ai.svg) - Reference architectures and examples for distributed training and inference on AWS.
- [stas00/ml-engineering](https://github.com/stas00/ml-engineering) ![](https://shvyac.github.io/b/stas00/ml-engineering.svg) - Open book on machine learning engineering: clusters, GPUs, storage, networking and debugging.
- [traceopt-ai/traceml](https://github.com/traceopt-ai/traceml) ![](https://shvyac.github.io/b/traceopt-ai/traceml.svg) - Finds why PyTorch training is slow and compares runs.

## Schedulers and Orchestration

The layer that decides which job runs where.

- [SchedMD/slurm](https://github.com/SchedMD/slurm) ![](https://shvyac.github.io/b/SchedMD/slurm.svg) - The Slurm workload manager.
- [SlinkyProject/slurm-operator](https://github.com/SlinkyProject/slurm-operator) ![](https://shvyac.github.io/b/SlinkyProject/slurm-operator.svg) - Runs Slurm on Kubernetes (Slinky project).
- [SlinkyProject/slurm-bridge](https://github.com/SlinkyProject/slurm-bridge) ![](https://shvyac.github.io/b/SlinkyProject/slurm-bridge.svg) - Uses Slurm as a Kubernetes scheduler.
- [nebius/soperator](https://github.com/nebius/soperator) ![](https://shvyac.github.io/b/nebius/soperator.svg) - Another Kubernetes operator for Slurm clusters.
- [kubernetes-sigs/kueue](https://github.com/kubernetes-sigs/kueue) ![](https://shvyac.github.io/b/kubernetes-sigs/kueue.svg) - Kubernetes-native job queueing.
- [volcano-sh/volcano](https://github.com/volcano-sh/volcano) ![](https://shvyac.github.io/b/volcano-sh/volcano.svg) - Cloud-native batch system for Kubernetes (CNCF).
- [ray-project/ray](https://github.com/ray-project/ray) ![](https://shvyac.github.io/b/ray-project/ray.svg) - Distributed compute engine for Python and AI workloads.
- [skypilot-org/skypilot](https://github.com/skypilot-org/skypilot) ![](https://shvyac.github.io/b/skypilot-org/skypilot.svg) - Runs AI workloads across Slurm, Kubernetes and clouds.
- [dstackai/dstack](https://github.com/dstackai/dstack) ![](https://shvyac.github.io/b/dstackai/dstack.svg) - Orchestration for AI workloads on GPU clouds, Kubernetes, VMs and bare metal.
- [AndPuQing/gflow](https://github.com/AndPuQing/gflow) ![](https://shvyac.github.io/b/AndPuQing/gflow.svg) - Lightweight GPU job scheduler for a single node.
- [dsx-ai-factory/topograph](https://github.com/dsx-ai-factory/topograph) ![](https://shvyac.github.io/b/dsx-ai-factory/topograph.svg) - Discovers cluster network topology for topology-aware scheduling.

## Job Submission and Terminal UIs

Everyday tools for people who use the cluster.

- [facebookincubator/submitit](https://github.com/facebookincubator/submitit) ![](https://shvyac.github.io/b/facebookincubator/submitit.svg) - Submits Python functions as Slurm jobs.
- [PySlurm/pyslurm](https://github.com/PySlurm/pyslurm) ![](https://shvyac.github.io/b/PySlurm/pyslurm.svg) - Python interface to Slurm.
- [TUM-DAML/seml](https://github.com/TUM-DAML/seml) ![](https://shvyac.github.io/b/TUM-DAML/seml.svg) - Experiment management library for Slurm.
- [mbhall88/ssubmit](https://github.com/mbhall88/ssubmit) ![](https://shvyac.github.io/b/mbhall88/ssubmit.svg) - Submits sbatch jobs without writing a script.
- [karimknaebel/turm](https://github.com/karimknaebel/turm) ![](https://shvyac.github.io/b/karimknaebel/turm.svg) - Terminal UI for Slurm.
- [wjwei-handsome/Slurmer](https://github.com/wjwei-handsome/Slurmer) ![](https://shvyac.github.io/b/wjwei-handsome/Slurmer.svg) - Terminal UI for monitoring and managing Slurm jobs.
- [hill/lazyslurm](https://github.com/hill/lazyslurm) ![](https://shvyac.github.io/b/hill/lazyslurm.svg) - lazygit-style terminal UI for Slurm.

## Web Portals and Dashboards

Browser access for users and at-a-glance status for administrators.

- [OSC/ondemand](https://github.com/OSC/ondemand) ![](https://shvyac.github.io/b/OSC/ondemand.svg) - Open OnDemand: interactive HPC access through a web browser.
- [rackslab/Slurm-web](https://github.com/rackslab/Slurm-web) ![](https://shvyac.github.io/b/rackslab/Slurm-web.svg) - Web interface for Slurm HPC and AI clusters.
- [thediymaker/slurm-node-dashboard](https://github.com/thediymaker/slurm-node-dashboard) ![](https://shvyac.github.io/b/thediymaker/slurm-node-dashboard.svg) - Status page for Slurm nodes.
- [NERSC/jupyterlab-slurm](https://github.com/NERSC/jupyterlab-slurm) ![](https://shvyac.github.io/b/NERSC/jupyterlab-slurm.svg) - JupyterLab extension for Slurm.

## GPU and Cluster Monitoring

Metrics from the GPU up to the job, which is also the data an AI operator needs.

- [NVIDIA/dcgm-exporter](https://github.com/NVIDIA/dcgm-exporter) ![](https://shvyac.github.io/b/NVIDIA/dcgm-exporter.svg) - NVIDIA GPU telemetry for Prometheus.
- [facebookresearch/gcm](https://github.com/facebookresearch/gcm) ![](https://shvyac.github.io/b/facebookresearch/gcm.svg) - Monitoring for large-scale AI research clusters, from Meta.
- [last9/gpu-telemetry](https://github.com/last9/gpu-telemetry) ![](https://shvyac.github.io/b/last9/gpu-telemetry.svg) - Ties GPU metrics to the Kubernetes pod or Slurm job using the GPU.
- [ceems-dev/ceems](https://github.com/ceems-dev/ceems) ![](https://shvyac.github.io/b/ceems-dev/ceems.svg) - Energy, emissions and performance metrics per job for Slurm, Kubernetes and others.
- [rivosinc/prometheus-slurm-exporter](https://github.com/rivosinc/prometheus-slurm-exporter) ![](https://shvyac.github.io/b/rivosinc/prometheus-slurm-exporter.svg) - Exports Slurm metrics to Prometheus.
- [SckyzO/slurm_exporter](https://github.com/SckyzO/slurm_exporter) ![](https://shvyac.github.io/b/SckyzO/slurm_exporter.svg) - Slurm exporter covering CPU and GPU accounting, nodes, jobs and scheduler statistics.
- [utkuozdemir/nvidia_gpu_exporter](https://github.com/utkuozdemir/nvidia_gpu_exporter) ![](https://shvyac.github.io/b/utkuozdemir/nvidia_gpu_exporter.svg) - Prometheus exporter based on nvidia-smi or NVML.
- [XuehaiPan/nvitop](https://github.com/XuehaiPan/nvitop) ![](https://shvyac.github.io/b/XuehaiPan/nvitop.svg) - Interactive NVIDIA GPU process viewer.
- [Syllo/nvtop](https://github.com/Syllo/nvtop) ![](https://shvyac.github.io/b/Syllo/nvtop.svg) - GPU and accelerator process monitor for several vendors.
- [lablup/all-smi](https://github.com/lablup/all-smi) ![](https://shvyac.github.io/b/lablup/all-smi.svg) - Command-line GPU hardware monitor.

## Containers and GPU Runtime

Run the same software stack on every node.

- [apptainer/apptainer](https://github.com/apptainer/apptainer) ![](https://shvyac.github.io/b/apptainer/apptainer.svg) - Application containers for Linux, common on HPC systems.
- [NVIDIA/pyxis](https://github.com/NVIDIA/pyxis) ![](https://shvyac.github.io/b/NVIDIA/pyxis.svg) - Container plugin for Slurm.
- [NVIDIA/enroot](https://github.com/NVIDIA/enroot) ![](https://shvyac.github.io/b/NVIDIA/enroot.svg) - Turns container images into unprivileged sandboxes; often paired with Pyxis.
- [NVIDIA/gpu-operator](https://github.com/NVIDIA/gpu-operator) ![](https://shvyac.github.io/b/NVIDIA/gpu-operator.svg) - Creates, configures and manages GPUs in Kubernetes.

## Storage and File Systems

Shared storage for training data and other large files.

- [XTXMarkets/ternfs](https://github.com/XTXMarkets/ternfs) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/XTXMarkets/ternfs.svg) - Distributed file system for large immutable files, built by XTX Markets for its machine-learning workloads.

## Deployment and Administration

Build a cluster, or a small copy of one for testing.

- [giovtorres/slurm-docker-cluster](https://github.com/giovtorres/slurm-docker-cluster) ![](https://shvyac.github.io/b/giovtorres/slurm-docker-cluster.svg) - Slurm cluster in Docker Compose; a safe place to test MCP servers and agents.
- [stackhpc/ansible-slurm-appliance](https://github.com/stackhpc/ansible-slurm-appliance) ![](https://shvyac.github.io/b/stackhpc/ansible-slurm-appliance.svg) - Slurm-based HPC environment driven by Ansible.
- [galaxyproject/ansible-slurm](https://github.com/galaxyproject/ansible-slurm) ![](https://shvyac.github.io/b/galaxyproject/ansible-slurm.svg) - Ansible role for installing and managing Slurm.
- [OleHolmNielsen/Slurm_tools](https://github.com/OleHolmNielsen/Slurm_tools) ![](https://shvyac.github.io/b/OleHolmNielsen/Slurm_tools.svg) - Collection of Slurm administration tools.
- [neilmunday/slurm-mail](https://github.com/neilmunday/slurm-mail) ![](https://shvyac.github.io/b/neilmunday/slurm-mail.svg) - Replaces Slurm's e-mails with more detailed job reports.
- [Azure/cyclecloud-slurm](https://github.com/Azure/cyclecloud-slurm) ![](https://shvyac.github.io/b/Azure/cyclecloud-slurm.svg) - Slurm clusters on Azure CycleCloud.
- [aws-samples/aws-hpc-recipes](https://github.com/aws-samples/aws-hpc-recipes) ![](https://shvyac.github.io/b/aws-samples/aws-hpc-recipes.svg) - Example recipes for building HPC systems on AWS.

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

- [shvyac/awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/shvyac/awesome-hpc.svg) - General HPC tools: compilers, MPI, file systems, provisioning and more. See it for anything not specific to AI.
- [dstdev/awesome-hpc](https://github.com/dstdev/awesome-hpc) ![](https://shvyac.github.io/b/dstdev/awesome-hpc.svg) - The original HPC list that shvyac/awesome-hpc is forked from.
- [coderonion/awesome-cuda-and-hpc](https://github.com/coderonion/awesome-cuda-and-hpc) ![](https://shvyac.github.io/b/coderonion/awesome-cuda-and-hpc.svg) - CUDA and high performance computing projects.
- [kjrstory/awesome-cloud-hpc](https://github.com/kjrstory/awesome-cloud-hpc) ![](https://shvyac.github.io/b/kjrstory/awesome-cloud-hpc.svg) - Cloud HPC resources.

## Contributing

Pull requests are welcome. Use official URLs and a short description, and prefer maintained projects. No Wikipedia links. Update both `README.md` and `README.ja.md` when you can.

## shvyac's awesome lists

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
