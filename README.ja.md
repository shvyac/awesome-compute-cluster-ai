# Awesome Compute Cluster AI（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) | 日本語

**AI を使った計算クラスタ運用** のためのオープンソースツールの厳選リストです。MCP サーバー、エージェントスキル、クラスタ上の LLM 推論と、それを支えるスケジューラ（Slurm、Kubernetes、Ray）、GPU 監視、コンテナを扱います。

HPC 全般のツールは [awesome-hpc](https://github.com/shvyac/awesome-hpc) を参照してください。バッジは GitHub のスター数と最終コミットです。

## 目次

- [クラスタ用 MCP サーバー](#クラスタ用-mcp-サーバー)
- [エージェントスキル・AI 運用支援](#エージェントスキルai-運用支援)
- [クラスタでの LLM 推論・AI 学習](#クラスタでの-llm-推論ai-学習)
- [ジョブスケジューラ・オーケストレーション](#ジョブスケジューラオーケストレーション)
- [ジョブ投入・ターミナル UI](#ジョブ投入ターミナル-ui)
- [Web ポータル・ダッシュボード](#web-ポータルダッシュボード)
- [GPU・クラスタ監視](#gpuクラスタ監視)
- [コンテナ・GPU 実行環境](#コンテナgpu-実行環境)
- [構築・管理](#構築管理)
- [まず試す組み合わせ](#まず試す組み合わせ)
- [安全に使うために](#安全に使うために)
- [関連リスト](#関連リスト)
- [コントリビューション](#コントリビューション)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

## クラスタ用 MCP サーバー

AI アシスタントからジョブの投入・監視・取り消しや、クラスタ状態の参照を行うためのサーバーです。Slurm 向けはまだ若く小さなものが多いため、テスト用アカウントと参照のみの利用から始めてください。

- [Charlie-Z-work/slurm-mcp-server](https://github.com/Charlie-Z-work/slurm-mcp-server) ![GitHub stars](https://img.shields.io/github/stars/Charlie-Z-work/slurm-mcp-server?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Charlie-Z-work/slurm-mcp-server?style=flat&label=commit) - 依存なし・単一ファイルの Slurm 用 MCP サーバー。ジョブ監視とデスクトップ通知付き。
- [WenzhuoXu/slurm-mcp](https://github.com/WenzhuoXu/slurm-mcp) ![GitHub stars](https://img.shields.io/github/stars/WenzhuoXu/slurm-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/WenzhuoXu/slurm-mcp?style=flat&label=commit) - Claude Code から SSH 経由で Slurm を操作。投入、監視、パーティション間の振り分け、結果回収。
- [xpluspro/Awaitless](https://github.com/xpluspro/Awaitless) ![GitHub stars](https://img.shields.io/github/stars/xpluspro/Awaitless?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/xpluspro/Awaitless?style=flat&label=commit) - 手持ちの環境（ローカル、SSH、Slurm）で長時間タスクを MCP から実行。
- [gbrlpzz/eth-euler-hpc-mcp](https://github.com/gbrlpzz/eth-euler-hpc-mcp) ![GitHub stars](https://img.shields.io/github/stars/gbrlpzz/eth-euler-hpc-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/gbrlpzz/eth-euler-hpc-mcp?style=flat&label=commit) - ETH Zürich の Euler クラスタ用 MCP サーバー・CLI・スキル。資源上限を強制しており、自組織向けの安全策の参考になる。
- [The66user/dft-autopilot-mcp](https://github.com/The66user/dft-autopilot-mcp) ![GitHub stars](https://img.shields.io/github/stars/The66user/dft-autopilot-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/The66user/dft-autopilot-mcp?style=flat&label=commit) - DFT 計算（Quantum ESPRESSO、VASP、Gaussian）を自前のクラスタで MCP から実行。
- [containers/kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server) ![GitHub stars](https://img.shields.io/github/stars/containers/kubernetes-mcp-server?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/containers/kubernetes-mcp-server?style=flat&label=commit) - Kubernetes／OpenShift 用の MCP サーバー。
- [Flux159/mcp-server-kubernetes](https://github.com/Flux159/mcp-server-kubernetes) ![GitHub stars](https://img.shields.io/github/stars/Flux159/mcp-server-kubernetes?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Flux159/mcp-server-kubernetes?style=flat&label=commit) - Kubernetes の管理コマンドを扱う MCP サーバー。
- [grafana/mcp-grafana](https://github.com/grafana/mcp-grafana) ![GitHub stars](https://img.shields.io/github/stars/grafana/mcp-grafana?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/grafana/mcp-grafana?style=flat&label=commit) - Grafana Labs による Grafana 用 MCP サーバー。
- [pab1it0/prometheus-mcp-server](https://github.com/pab1it0/prometheus-mcp-server) ![GitHub stars](https://img.shields.io/github/stars/pab1it0/prometheus-mcp-server?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/pab1it0/prometheus-mcp-server?style=flat&label=commit) - エージェントから Prometheus のメトリクスを検索・分析。

## エージェントスキル・AI 運用支援

クラスタの作業手順を知っているスキルやエージェントと、障害診断を助ける AI です。

- [SciMate-AI/HPC-Skills](https://github.com/SciMate-AI/HPC-Skills) ![GitHub stars](https://img.shields.io/github/stars/SciMate-AI/HPC-Skills?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/SciMate-AI/HPC-Skills?style=flat&label=commit) - HPC・CAE 向けの汎用スキル集。OpenFOAM、LS-DYNA、CalculiX、MPI、GPU、Spack、クラスタ操作など。
- [RIKEN-RCCS/HPC-Agentic-SDK](https://github.com/RIKEN-RCCS/HPC-Agentic-SDK) ![GitHub stars](https://img.shields.io/github/stars/RIKEN-RCCS/HPC-Agentic-SDK?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/RIKEN-RCCS/HPC-Agentic-SDK?style=flat&label=commit) - 理研 R-CCS のスキル・MCP サーバー集。HPC コードの開発・ベンチマーク・調整に対応し、R-CCS の計算機や富岳向けパックもある。
- [HeshamFS/materials-simulation-skills](https://github.com/HeshamFS/materials-simulation-skills) ![GitHub stars](https://img.shields.io/github/stars/HeshamFS/materials-simulation-skills?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/HeshamFS/materials-simulation-skills?style=flat&label=commit) - 計算材料科学のスキル集。ソルバー、メッシュ、収束、V&V、HPC ワークフロー。
- [bioteam/claude-science-hpc-integrations](https://github.com/bioteam/claude-science-hpc-integrations) ![GitHub stars](https://img.shields.io/github/stars/bioteam/claude-science-hpc-integrations?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/bioteam/claude-science-hpc-integrations?style=flat&label=commit) - 科学計算・HPC 連携用の Claude スキルと手引き（Slurm、AWS ParallelCluster、GROMACS など）。
- [Lyken17/slurm-doc-markdown](https://github.com/Lyken17/slurm-doc-markdown) ![GitHub stars](https://img.shields.io/github/stars/Lyken17/slurm-doc-markdown?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Lyken17/slurm-doc-markdown?style=flat&label=commit) - Slurm の公式文書を LLM やスキルで使いやすい Markdown に変換したもの。
- [k8sgpt-ai/k8sgpt](https://github.com/k8sgpt-ai/k8sgpt) ![GitHub stars](https://img.shields.io/github/stars/k8sgpt-ai/k8sgpt?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/k8sgpt-ai/k8sgpt?style=flat&label=commit) - AI による Kubernetes クラスタの障害診断。
- [kagent-dev/kagent](https://github.com/kagent-dev/kagent) ![GitHub stars](https://img.shields.io/github/stars/kagent-dev/kagent?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/kagent-dev/kagent?style=flat&label=commit) - Kubernetes 上で AI エージェントを動かすクラウドネイティブな基盤（CNCF）。
- [andylizf/open-daytona](https://github.com/andylizf/open-daytona) ![GitHub stars](https://img.shields.io/github/stars/andylizf/open-daytona?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/andylizf/open-daytona?style=flat&label=commit) - Slurm 上で動く root 不要のエージェント強化学習用サンドボックス。2026 年 11 月公開で非常に新しい。

## クラスタでの LLM 推論・AI 学習

共用 GPU ノードでモデルを動かすための道具です。

- [vllm-project/vllm](https://github.com/vllm-project/vllm) ![GitHub stars](https://img.shields.io/github/stars/vllm-project/vllm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/vllm-project/vllm?style=flat&label=commit) - 高スループットで省メモリな LLM 推論・配信エンジン。
- [VectorInstitute/vector-inference](https://github.com/VectorInstitute/vector-inference) ![GitHub stars](https://img.shields.io/github/stars/VectorInstitute/vector-inference?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/VectorInstitute/vector-inference?style=flat&label=commit) - Slurm クラスタ上で LLM 推論サーバーを起動。
- [NVIDIA/srt-slurm](https://github.com/NVIDIA/srt-slurm) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/srt-slurm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/srt-slurm?style=flat&label=commit) - srtctl。Slurm 上の分散 LLM 推論ベンチマークを YAML で定義。エージェントスキルと MCP サーバー付き。
- [awslabs/awsome-distributed-ai](https://github.com/awslabs/awsome-distributed-ai) ![GitHub stars](https://img.shields.io/github/stars/awslabs/awsome-distributed-ai?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/awslabs/awsome-distributed-ai?style=flat&label=commit) - AWS での分散学習・推論の参照構成とサンプル。
- [stas00/ml-engineering](https://github.com/stas00/ml-engineering) ![GitHub stars](https://img.shields.io/github/stars/stas00/ml-engineering?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/stas00/ml-engineering?style=flat&label=commit) - 機械学習エンジニアリングの公開書籍。クラスタ、GPU、ストレージ、ネットワーク、デバッグ。
- [traceopt-ai/traceml](https://github.com/traceopt-ai/traceml) ![GitHub stars](https://img.shields.io/github/stars/traceopt-ai/traceml?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/traceopt-ai/traceml?style=flat&label=commit) - PyTorch 学習が遅い原因を探し、実行結果を比較。

## ジョブスケジューラ・オーケストレーション

どのジョブをどこで動かすかを決める層です。

- [SchedMD/slurm](https://github.com/SchedMD/slurm) ![GitHub stars](https://img.shields.io/github/stars/SchedMD/slurm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/SchedMD/slurm?style=flat&label=commit) - ワークロードマネージャー Slurm 本体。
- [SlinkyProject/slurm-operator](https://github.com/SlinkyProject/slurm-operator) ![GitHub stars](https://img.shields.io/github/stars/SlinkyProject/slurm-operator?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/SlinkyProject/slurm-operator?style=flat&label=commit) - Kubernetes 上で Slurm を動かす（Slinky プロジェクト）。
- [SlinkyProject/slurm-bridge](https://github.com/SlinkyProject/slurm-bridge) ![GitHub stars](https://img.shields.io/github/stars/SlinkyProject/slurm-bridge?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/SlinkyProject/slurm-bridge?style=flat&label=commit) - Slurm を Kubernetes のスケジューラとして使う。
- [nebius/soperator](https://github.com/nebius/soperator) ![GitHub stars](https://img.shields.io/github/stars/nebius/soperator?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/nebius/soperator?style=flat&label=commit) - Slurm クラスタ用の別の Kubernetes オペレーター。
- [kubernetes-sigs/kueue](https://github.com/kubernetes-sigs/kueue) ![GitHub stars](https://img.shields.io/github/stars/kubernetes-sigs/kueue?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/kubernetes-sigs/kueue?style=flat&label=commit) - Kubernetes 標準系のジョブキュー。
- [volcano-sh/volcano](https://github.com/volcano-sh/volcano) ![GitHub stars](https://img.shields.io/github/stars/volcano-sh/volcano?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/volcano-sh/volcano?style=flat&label=commit) - Kubernetes 用のバッチシステム（CNCF）。
- [ray-project/ray](https://github.com/ray-project/ray) ![GitHub stars](https://img.shields.io/github/stars/ray-project/ray?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ray-project/ray?style=flat&label=commit) - Python・AI 向けの分散計算エンジン。
- [skypilot-org/skypilot](https://github.com/skypilot-org/skypilot) ![GitHub stars](https://img.shields.io/github/stars/skypilot-org/skypilot?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/skypilot-org/skypilot?style=flat&label=commit) - Slurm・Kubernetes・各種クラウドをまたいで AI ジョブを実行。
- [dstackai/dstack](https://github.com/dstackai/dstack) ![GitHub stars](https://img.shields.io/github/stars/dstackai/dstack?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/dstackai/dstack?style=flat&label=commit) - GPU クラウド、Kubernetes、VM、物理サーバー向けの AI ジョブ管理。
- [AndPuQing/gflow](https://github.com/AndPuQing/gflow) ![GitHub stars](https://img.shields.io/github/stars/AndPuQing/gflow?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/AndPuQing/gflow?style=flat&label=commit) - 単一ノード用の軽量 GPU ジョブスケジューラ。
- [dsx-ai-factory/topograph](https://github.com/dsx-ai-factory/topograph) ![GitHub stars](https://img.shields.io/github/stars/dsx-ai-factory/topograph?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/dsx-ai-factory/topograph?style=flat&label=commit) - ネットワーク構成を検出し、それを考慮したスケジューリングに役立てる。

## ジョブ投入・ターミナル UI

クラスタ利用者が毎日使う道具です。

- [facebookincubator/submitit](https://github.com/facebookincubator/submitit) ![GitHub stars](https://img.shields.io/github/stars/facebookincubator/submitit?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/facebookincubator/submitit?style=flat&label=commit) - Python 関数を Slurm ジョブとして投入。
- [PySlurm/pyslurm](https://github.com/PySlurm/pyslurm) ![GitHub stars](https://img.shields.io/github/stars/PySlurm/pyslurm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/PySlurm/pyslurm?style=flat&label=commit) - Slurm の Python インターフェース。
- [TUM-DAML/seml](https://github.com/TUM-DAML/seml) ![GitHub stars](https://img.shields.io/github/stars/TUM-DAML/seml?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/TUM-DAML/seml?style=flat&label=commit) - Slurm 用の実験管理ライブラリ。
- [mbhall88/ssubmit](https://github.com/mbhall88/ssubmit) ![GitHub stars](https://img.shields.io/github/stars/mbhall88/ssubmit?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/mbhall88/ssubmit?style=flat&label=commit) - スクリプトを書かずに sbatch ジョブを投入。
- [karimknaebel/turm](https://github.com/karimknaebel/turm) ![GitHub stars](https://img.shields.io/github/stars/karimknaebel/turm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/karimknaebel/turm?style=flat&label=commit) - Slurm 用のターミナル UI。
- [wjwei-handsome/Slurmer](https://github.com/wjwei-handsome/Slurmer) ![GitHub stars](https://img.shields.io/github/stars/wjwei-handsome/Slurmer?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/wjwei-handsome/Slurmer?style=flat&label=commit) - Slurm ジョブを監視・管理するターミナル UI。
- [hill/lazyslurm](https://github.com/hill/lazyslurm) ![GitHub stars](https://img.shields.io/github/stars/hill/lazyslurm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/hill/lazyslurm?style=flat&label=commit) - lazygit 風の Slurm 用ターミナル UI。

## Web ポータル・ダッシュボード

利用者のブラウザ利用と、管理者の状況把握のためのものです。

- [OSC/ondemand](https://github.com/OSC/ondemand) ![GitHub stars](https://img.shields.io/github/stars/OSC/ondemand?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/OSC/ondemand?style=flat&label=commit) - Open OnDemand。ブラウザから HPC を対話的に利用。
- [rackslab/Slurm-web](https://github.com/rackslab/Slurm-web) ![GitHub stars](https://img.shields.io/github/stars/rackslab/Slurm-web?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/rackslab/Slurm-web?style=flat&label=commit) - Slurm クラスタの Web 画面。
- [thediymaker/slurm-node-dashboard](https://github.com/thediymaker/slurm-node-dashboard) ![GitHub stars](https://img.shields.io/github/stars/thediymaker/slurm-node-dashboard?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/thediymaker/slurm-node-dashboard?style=flat&label=commit) - Slurm ノードの状態表示ページ。
- [NERSC/jupyterlab-slurm](https://github.com/NERSC/jupyterlab-slurm) ![GitHub stars](https://img.shields.io/github/stars/NERSC/jupyterlab-slurm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/NERSC/jupyterlab-slurm?style=flat&label=commit) - JupyterLab の Slurm 拡張。

## GPU・クラスタ監視

GPU からジョブ単位までのメトリクスです。AI による運用支援の元データにもなります。

- [NVIDIA/dcgm-exporter](https://github.com/NVIDIA/dcgm-exporter) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/dcgm-exporter?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/dcgm-exporter?style=flat&label=commit) - NVIDIA GPU の計測値を Prometheus に出力。
- [facebookresearch/gcm](https://github.com/facebookresearch/gcm) ![GitHub stars](https://img.shields.io/github/stars/facebookresearch/gcm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/facebookresearch/gcm?style=flat&label=commit) - Meta による大規模 AI 研究クラスタの監視。
- [last9/gpu-telemetry](https://github.com/last9/gpu-telemetry) ![GitHub stars](https://img.shields.io/github/stars/last9/gpu-telemetry?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/last9/gpu-telemetry?style=flat&label=commit) - GPU の計測値を、使用中の Pod や Slurm ジョブに結び付ける。
- [ceems-dev/ceems](https://github.com/ceems-dev/ceems) ![GitHub stars](https://img.shields.io/github/stars/ceems-dev/ceems?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ceems-dev/ceems?style=flat&label=commit) - ジョブ単位の電力・排出量・性能を計測（Slurm、Kubernetes など）。
- [rivosinc/prometheus-slurm-exporter](https://github.com/rivosinc/prometheus-slurm-exporter) ![GitHub stars](https://img.shields.io/github/stars/rivosinc/prometheus-slurm-exporter?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/rivosinc/prometheus-slurm-exporter?style=flat&label=commit) - Slurm のメトリクスを Prometheus に出力。
- [SckyzO/slurm_exporter](https://github.com/SckyzO/slurm_exporter) ![GitHub stars](https://img.shields.io/github/stars/SckyzO/slurm_exporter?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/SckyzO/slurm_exporter?style=flat&label=commit) - CPU／GPU 利用、ノード、ジョブ、スケジューラ統計を扱う Slurm exporter。
- [utkuozdemir/nvidia_gpu_exporter](https://github.com/utkuozdemir/nvidia_gpu_exporter) ![GitHub stars](https://img.shields.io/github/stars/utkuozdemir/nvidia_gpu_exporter?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/utkuozdemir/nvidia_gpu_exporter?style=flat&label=commit) - nvidia-smi または NVML を使う Prometheus exporter。
- [XuehaiPan/nvitop](https://github.com/XuehaiPan/nvitop) ![GitHub stars](https://img.shields.io/github/stars/XuehaiPan/nvitop?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/XuehaiPan/nvitop?style=flat&label=commit) - NVIDIA GPU プロセスの対話型ビューア。
- [Syllo/nvtop](https://github.com/Syllo/nvtop) ![GitHub stars](https://img.shields.io/github/stars/Syllo/nvtop?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Syllo/nvtop?style=flat&label=commit) - 複数ベンダー対応の GPU・アクセラレータ監視。
- [lablup/all-smi](https://github.com/lablup/all-smi) ![GitHub stars](https://img.shields.io/github/stars/lablup/all-smi?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/lablup/all-smi?style=flat&label=commit) - GPU ハードウェアのコマンドライン監視。

## コンテナ・GPU 実行環境

どのノードでも同じソフトウェア環境を動かすためのものです。

- [apptainer/apptainer](https://github.com/apptainer/apptainer) ![GitHub stars](https://img.shields.io/github/stars/apptainer/apptainer?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/apptainer/apptainer?style=flat&label=commit) - HPC で広く使われる Linux 用アプリケーションコンテナ。
- [NVIDIA/pyxis](https://github.com/NVIDIA/pyxis) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/pyxis?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/pyxis?style=flat&label=commit) - Slurm 用のコンテナプラグイン。
- [NVIDIA/enroot](https://github.com/NVIDIA/enroot) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/enroot?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/enroot?style=flat&label=commit) - コンテナイメージを特権不要のサンドボックスに変換。Pyxis と組で使うことが多い。
- [NVIDIA/gpu-operator](https://github.com/NVIDIA/gpu-operator) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/gpu-operator?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/gpu-operator?style=flat&label=commit) - Kubernetes 上の GPU を構成・管理。

## 構築・管理

クラスタの構築と、試験用の小さな環境づくりのためのものです。

- [giovtorres/slurm-docker-cluster](https://github.com/giovtorres/slurm-docker-cluster) ![GitHub stars](https://img.shields.io/github/stars/giovtorres/slurm-docker-cluster?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/giovtorres/slurm-docker-cluster?style=flat&label=commit) - Docker Compose で動く Slurm クラスタ。MCP サーバーやエージェントを安全に試せる。
- [stackhpc/ansible-slurm-appliance](https://github.com/stackhpc/ansible-slurm-appliance) ![GitHub stars](https://img.shields.io/github/stars/stackhpc/ansible-slurm-appliance?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/stackhpc/ansible-slurm-appliance?style=flat&label=commit) - Ansible で構築する Slurm ベースの HPC 環境。
- [galaxyproject/ansible-slurm](https://github.com/galaxyproject/ansible-slurm) ![GitHub stars](https://img.shields.io/github/stars/galaxyproject/ansible-slurm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/galaxyproject/ansible-slurm?style=flat&label=commit) - Slurm の導入・管理用 Ansible ロール。
- [OleHolmNielsen/Slurm_tools](https://github.com/OleHolmNielsen/Slurm_tools) ![GitHub stars](https://img.shields.io/github/stars/OleHolmNielsen/Slurm_tools?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/OleHolmNielsen/Slurm_tools?style=flat&label=commit) - Slurm 管理者向けツール集。
- [neilmunday/slurm-mail](https://github.com/neilmunday/slurm-mail) ![GitHub stars](https://img.shields.io/github/stars/neilmunday/slurm-mail?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/neilmunday/slurm-mail?style=flat&label=commit) - Slurm の通知メールを、より詳しいジョブ報告に置き換える。
- [Azure/cyclecloud-slurm](https://github.com/Azure/cyclecloud-slurm) ![GitHub stars](https://img.shields.io/github/stars/Azure/cyclecloud-slurm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Azure/cyclecloud-slurm?style=flat&label=commit) - Azure CycleCloud で Slurm クラスタを構築。
- [aws-samples/aws-hpc-recipes](https://github.com/aws-samples/aws-hpc-recipes) ![GitHub stars](https://img.shields.io/github/stars/aws-samples/aws-hpc-recipes?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/aws-samples/aws-hpc-recipes?style=flat&label=commit) - AWS で HPC 環境を作るためのレシピ集。

## まず試す組み合わせ

| 目的 | 組み合わせ |
|---|---|
| AI から Slurm を安全に試す | slurm-docker-cluster + slurm-mcp-server |
| GPU の使われ方を AI に質問する | dcgm-exporter + Prometheus + prometheus-mcp-server または mcp-grafana |
| 共用 GPU で LLM を動かす | Slurm + Pyxis／Enroot + vLLM または vector-inference |
| CAE ジョブをエージェントに手伝わせる | HPC-Skills + Slurm 用 MCP サーバー |

## 安全に使うために

- 専用アカウントを使い、root や Slurm 管理者の権限を与えない。
- まず参照だけを許可し、ジョブの投入と取り消しは人が承認する。
- 時間・GPU 数・同時実行数の上限は、AI への指示ではなくスケジューラ側で設定する。
- 本番の前に試験用クラスタで確認し、操作の記録を残す。

## 関連リスト

- [shvyac/awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/shvyac/awesome-hpc?style=flat&label=commit) - HPC 全般（コンパイラ、MPI、ファイルシステム、構築など）。AI に限らない情報はこちら。
- [dstdev/awesome-hpc](https://github.com/dstdev/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/dstdev/awesome-hpc?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/dstdev/awesome-hpc?style=flat&label=commit) - shvyac/awesome-hpc のフォーク元。
- [coderonion/awesome-cuda-and-hpc](https://github.com/coderonion/awesome-cuda-and-hpc) ![GitHub stars](https://img.shields.io/github/stars/coderonion/awesome-cuda-and-hpc?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/coderonion/awesome-cuda-and-hpc?style=flat&label=commit) - CUDA と HPC のプロジェクト集。
- [kjrstory/awesome-cloud-hpc](https://github.com/kjrstory/awesome-cloud-hpc) ![GitHub stars](https://img.shields.io/github/stars/kjrstory/awesome-cloud-hpc?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/kjrstory/awesome-cloud-hpc?style=flat&label=commit) - クラウド HPC の資料集。

## コントリビューション

プルリクエストを歓迎します。公式の URL と短い説明を添え、現在も保守されているプロジェクトを優先してください。Wikipedia へのリンクは使いません。可能であれば `README.md` と `README.ja.md` の両方を更新してください。

## shvyac の awesome リスト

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
