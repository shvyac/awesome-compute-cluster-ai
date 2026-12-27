# Awesome Compute Cluster AI（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) | 日本語

**AI を使った計算クラスタ運用** のためのオープンソースツールの厳選リストです。MCP サーバー、エージェントスキル、クラスタ上の LLM 推論と、それを支えるスケジューラ（Slurm、Kubernetes、Ray）、GPU 監視、コンテナを扱います。

HPC 全般のツールは [awesome-hpc](https://github.com/shvyac/awesome-hpc) を参照してください。バッジは GitHub の統計（⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット）で、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次

- [クラスタ用 MCP サーバー](#クラスタ用-mcp-サーバー)
- [エージェントスキル・AI 運用支援](#エージェントスキルai-運用支援)
- [クラスタでの LLM 推論・AI 学習](#クラスタでの-llm-推論ai-学習)
- [ジョブスケジューラ・オーケストレーション](#ジョブスケジューラオーケストレーション)
- [ジョブ投入・ターミナル UI](#ジョブ投入ターミナル-ui)
- [Web ポータル・ダッシュボード](#web-ポータルダッシュボード)
- [GPU・クラスタ監視](#gpuクラスタ監視)
- [コンテナ・GPU 実行環境](#コンテナgpu-実行環境)
- [ストレージ・ファイルシステム](#ストレージファイルシステム)
- [構築・管理](#構築管理)
- [まず試す組み合わせ](#まず試す組み合わせ)
- [安全に使うために](#安全に使うために)
- [関連リスト](#関連リスト)
- [コントリビューション](#コントリビューション)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

## クラスタ用 MCP サーバー

AI アシスタントからジョブの投入・監視・取り消しや、クラスタ状態の参照を行うためのサーバーです。Slurm 向けはまだ若く小さなものが多いため、テスト用アカウントと参照のみの利用から始めてください。

- [Charlie-Z-work/slurm-mcp-server](https://github.com/Charlie-Z-work/slurm-mcp-server) ![](https://shvyac.github.io/b/Charlie-Z-work/slurm-mcp-server.svg) - 依存なし・単一ファイルの Slurm 用 MCP サーバー。ジョブ監視とデスクトップ通知付き。
- [WenzhuoXu/slurm-mcp](https://github.com/WenzhuoXu/slurm-mcp) ![](https://shvyac.github.io/b/WenzhuoXu/slurm-mcp.svg) - Claude Code から SSH 経由で Slurm を操作。投入、監視、パーティション間の振り分け、結果回収。
- [xpluspro/Awaitless](https://github.com/xpluspro/Awaitless) ![](https://shvyac.github.io/b/xpluspro/Awaitless.svg) - 手持ちの環境（ローカル、SSH、Slurm）で長時間タスクを MCP から実行。
- [gbrlpzz/eth-euler-hpc-mcp](https://github.com/gbrlpzz/eth-euler-hpc-mcp) ![](https://shvyac.github.io/b/gbrlpzz/eth-euler-hpc-mcp.svg) - ETH Zürich の Euler クラスタ用 MCP サーバー・CLI・スキル。資源上限を強制しており、自組織向けの安全策の参考になる。
- [The66user/dft-autopilot-mcp](https://github.com/The66user/dft-autopilot-mcp) ![](https://shvyac.github.io/b/The66user/dft-autopilot-mcp.svg) - DFT 計算（Quantum ESPRESSO、VASP、Gaussian）を自前のクラスタで MCP から実行。
- [containers/kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server) ![](https://shvyac.github.io/b/containers/kubernetes-mcp-server.svg) - Kubernetes／OpenShift 用の MCP サーバー。
- [Flux159/mcp-server-kubernetes](https://github.com/Flux159/mcp-server-kubernetes) ![](https://shvyac.github.io/b/Flux159/mcp-server-kubernetes.svg) - Kubernetes の管理コマンドを扱う MCP サーバー。
- [grafana/mcp-grafana](https://github.com/grafana/mcp-grafana) ![](https://shvyac.github.io/b/grafana/mcp-grafana.svg) - Grafana Labs による Grafana 用 MCP サーバー。
- [pab1it0/prometheus-mcp-server](https://github.com/pab1it0/prometheus-mcp-server) ![](https://shvyac.github.io/b/pab1it0/prometheus-mcp-server.svg) - エージェントから Prometheus のメトリクスを検索・分析。

## エージェントスキル・AI 運用支援

クラスタの作業手順を知っているスキルやエージェントと、障害診断を助ける AI です。

- [SciMate-AI/HPC-Skills](https://github.com/SciMate-AI/HPC-Skills) ![](https://shvyac.github.io/b/SciMate-AI/HPC-Skills.svg) - HPC・CAE 向けの汎用スキル集。OpenFOAM、LS-DYNA、CalculiX、MPI、GPU、Spack、クラスタ操作など。
- [RIKEN-RCCS/HPC-Agentic-SDK](https://github.com/RIKEN-RCCS/HPC-Agentic-SDK) ![](https://shvyac.github.io/b/RIKEN-RCCS/HPC-Agentic-SDK.svg) - 理研 R-CCS のスキル・MCP サーバー集。HPC コードの開発・ベンチマーク・調整に対応し、R-CCS の計算機や富岳向けパックもある。
- [HeshamFS/materials-simulation-skills](https://github.com/HeshamFS/materials-simulation-skills) ![](https://shvyac.github.io/b/HeshamFS/materials-simulation-skills.svg) - 計算材料科学のスキル集。ソルバー、メッシュ、収束、V&V、HPC ワークフロー。
- [bioteam/claude-science-hpc-integrations](https://github.com/bioteam/claude-science-hpc-integrations) ![](https://shvyac.github.io/b/bioteam/claude-science-hpc-integrations.svg) - 科学計算・HPC 連携用の Claude スキルと手引き（Slurm、AWS ParallelCluster、GROMACS など）。
- [Lyken17/slurm-doc-markdown](https://github.com/Lyken17/slurm-doc-markdown) ![](https://shvyac.github.io/b/Lyken17/slurm-doc-markdown.svg) - Slurm の公式文書を LLM やスキルで使いやすい Markdown に変換したもの。
- [k8sgpt-ai/k8sgpt](https://github.com/k8sgpt-ai/k8sgpt) ![](https://shvyac.github.io/b/k8sgpt-ai/k8sgpt.svg) - AI による Kubernetes クラスタの障害診断。
- [kagent-dev/kagent](https://github.com/kagent-dev/kagent) ![](https://shvyac.github.io/b/kagent-dev/kagent.svg) - Kubernetes 上で AI エージェントを動かすクラウドネイティブな基盤（CNCF）。
- [andylizf/open-daytona](https://github.com/andylizf/open-daytona) ![](https://shvyac.github.io/b/andylizf/open-daytona.svg) - Slurm 上で動く root 不要のエージェント強化学習用サンドボックス。2026 年 11 月公開で非常に新しい。

## クラスタでの LLM 推論・AI 学習

共用 GPU ノードでモデルを動かすための道具です。

- [vllm-project/vllm](https://github.com/vllm-project/vllm) ![](https://shvyac.github.io/b/vllm-project/vllm.svg) - 高スループットで省メモリな LLM 推論・配信エンジン。
- [VectorInstitute/vector-inference](https://github.com/VectorInstitute/vector-inference) ![](https://shvyac.github.io/b/VectorInstitute/vector-inference.svg) - Slurm クラスタ上で LLM 推論サーバーを起動。
- [NVIDIA/srt-slurm](https://github.com/NVIDIA/srt-slurm) ![](https://shvyac.github.io/b/NVIDIA/srt-slurm.svg) - srtctl。Slurm 上の分散 LLM 推論ベンチマークを YAML で定義。エージェントスキルと MCP サーバー付き。
- [awslabs/awsome-distributed-ai](https://github.com/awslabs/awsome-distributed-ai) ![](https://shvyac.github.io/b/awslabs/awsome-distributed-ai.svg) - AWS での分散学習・推論の参照構成とサンプル。
- [stas00/ml-engineering](https://github.com/stas00/ml-engineering) ![](https://shvyac.github.io/b/stas00/ml-engineering.svg) - 機械学習エンジニアリングの公開書籍。クラスタ、GPU、ストレージ、ネットワーク、デバッグ。
- [traceopt-ai/traceml](https://github.com/traceopt-ai/traceml) ![](https://shvyac.github.io/b/traceopt-ai/traceml.svg) - PyTorch 学習が遅い原因を探し、実行結果を比較。

## ジョブスケジューラ・オーケストレーション

どのジョブをどこで動かすかを決める層です。

- [SchedMD/slurm](https://github.com/SchedMD/slurm) ![](https://shvyac.github.io/b/SchedMD/slurm.svg) - ワークロードマネージャー Slurm 本体。
- [SlinkyProject/slurm-operator](https://github.com/SlinkyProject/slurm-operator) ![](https://shvyac.github.io/b/SlinkyProject/slurm-operator.svg) - Kubernetes 上で Slurm を動かす（Slinky プロジェクト）。
- [SlinkyProject/slurm-bridge](https://github.com/SlinkyProject/slurm-bridge) ![](https://shvyac.github.io/b/SlinkyProject/slurm-bridge.svg) - Slurm を Kubernetes のスケジューラとして使う。
- [nebius/soperator](https://github.com/nebius/soperator) ![](https://shvyac.github.io/b/nebius/soperator.svg) - Slurm クラスタ用の別の Kubernetes オペレーター。
- [kubernetes-sigs/kueue](https://github.com/kubernetes-sigs/kueue) ![](https://shvyac.github.io/b/kubernetes-sigs/kueue.svg) - Kubernetes 標準系のジョブキュー。
- [volcano-sh/volcano](https://github.com/volcano-sh/volcano) ![](https://shvyac.github.io/b/volcano-sh/volcano.svg) - Kubernetes 用のバッチシステム（CNCF）。
- [ray-project/ray](https://github.com/ray-project/ray) ![](https://shvyac.github.io/b/ray-project/ray.svg) - Python・AI 向けの分散計算エンジン。
- [skypilot-org/skypilot](https://github.com/skypilot-org/skypilot) ![](https://shvyac.github.io/b/skypilot-org/skypilot.svg) - Slurm・Kubernetes・各種クラウドをまたいで AI ジョブを実行。
- [dstackai/dstack](https://github.com/dstackai/dstack) ![](https://shvyac.github.io/b/dstackai/dstack.svg) - GPU クラウド、Kubernetes、VM、物理サーバー向けの AI ジョブ管理。
- [AndPuQing/gflow](https://github.com/AndPuQing/gflow) ![](https://shvyac.github.io/b/AndPuQing/gflow.svg) - 単一ノード用の軽量 GPU ジョブスケジューラ。
- [dsx-ai-factory/topograph](https://github.com/dsx-ai-factory/topograph) ![](https://shvyac.github.io/b/dsx-ai-factory/topograph.svg) - ネットワーク構成を検出し、それを考慮したスケジューリングに役立てる。

## ジョブ投入・ターミナル UI

クラスタ利用者が毎日使う道具です。

- [facebookincubator/submitit](https://github.com/facebookincubator/submitit) ![](https://shvyac.github.io/b/facebookincubator/submitit.svg) - Python 関数を Slurm ジョブとして投入。
- [PySlurm/pyslurm](https://github.com/PySlurm/pyslurm) ![](https://shvyac.github.io/b/PySlurm/pyslurm.svg) - Slurm の Python インターフェース。
- [TUM-DAML/seml](https://github.com/TUM-DAML/seml) ![](https://shvyac.github.io/b/TUM-DAML/seml.svg) - Slurm 用の実験管理ライブラリ。
- [mbhall88/ssubmit](https://github.com/mbhall88/ssubmit) ![](https://shvyac.github.io/b/mbhall88/ssubmit.svg) - スクリプトを書かずに sbatch ジョブを投入。
- [karimknaebel/turm](https://github.com/karimknaebel/turm) ![](https://shvyac.github.io/b/karimknaebel/turm.svg) - Slurm 用のターミナル UI。
- [wjwei-handsome/Slurmer](https://github.com/wjwei-handsome/Slurmer) ![](https://shvyac.github.io/b/wjwei-handsome/Slurmer.svg) - Slurm ジョブを監視・管理するターミナル UI。
- [hill/lazyslurm](https://github.com/hill/lazyslurm) ![](https://shvyac.github.io/b/hill/lazyslurm.svg) - lazygit 風の Slurm 用ターミナル UI。

## Web ポータル・ダッシュボード

利用者のブラウザ利用と、管理者の状況把握のためのものです。

- [OSC/ondemand](https://github.com/OSC/ondemand) ![](https://shvyac.github.io/b/OSC/ondemand.svg) - Open OnDemand。ブラウザから HPC を対話的に利用。
- [rackslab/Slurm-web](https://github.com/rackslab/Slurm-web) ![](https://shvyac.github.io/b/rackslab/Slurm-web.svg) - Slurm クラスタの Web 画面。
- [thediymaker/slurm-node-dashboard](https://github.com/thediymaker/slurm-node-dashboard) ![](https://shvyac.github.io/b/thediymaker/slurm-node-dashboard.svg) - Slurm ノードの状態表示ページ。
- [NERSC/jupyterlab-slurm](https://github.com/NERSC/jupyterlab-slurm) ![](https://shvyac.github.io/b/NERSC/jupyterlab-slurm.svg) - JupyterLab の Slurm 拡張。

## GPU・クラスタ監視

GPU からジョブ単位までのメトリクスです。AI による運用支援の元データにもなります。

- [NVIDIA/dcgm-exporter](https://github.com/NVIDIA/dcgm-exporter) ![](https://shvyac.github.io/b/NVIDIA/dcgm-exporter.svg) - NVIDIA GPU の計測値を Prometheus に出力。
- [facebookresearch/gcm](https://github.com/facebookresearch/gcm) ![](https://shvyac.github.io/b/facebookresearch/gcm.svg) - Meta による大規模 AI 研究クラスタの監視。
- [last9/gpu-telemetry](https://github.com/last9/gpu-telemetry) ![](https://shvyac.github.io/b/last9/gpu-telemetry.svg) - GPU の計測値を、使用中の Pod や Slurm ジョブに結び付ける。
- [ceems-dev/ceems](https://github.com/ceems-dev/ceems) ![](https://shvyac.github.io/b/ceems-dev/ceems.svg) - ジョブ単位の電力・排出量・性能を計測（Slurm、Kubernetes など）。
- [rivosinc/prometheus-slurm-exporter](https://github.com/rivosinc/prometheus-slurm-exporter) ![](https://shvyac.github.io/b/rivosinc/prometheus-slurm-exporter.svg) - Slurm のメトリクスを Prometheus に出力。
- [SckyzO/slurm_exporter](https://github.com/SckyzO/slurm_exporter) ![](https://shvyac.github.io/b/SckyzO/slurm_exporter.svg) - CPU／GPU 利用、ノード、ジョブ、スケジューラ統計を扱う Slurm exporter。
- [utkuozdemir/nvidia_gpu_exporter](https://github.com/utkuozdemir/nvidia_gpu_exporter) ![](https://shvyac.github.io/b/utkuozdemir/nvidia_gpu_exporter.svg) - nvidia-smi または NVML を使う Prometheus exporter。
- [XuehaiPan/nvitop](https://github.com/XuehaiPan/nvitop) ![](https://shvyac.github.io/b/XuehaiPan/nvitop.svg) - NVIDIA GPU プロセスの対話型ビューア。
- [Syllo/nvtop](https://github.com/Syllo/nvtop) ![](https://shvyac.github.io/b/Syllo/nvtop.svg) - 複数ベンダー対応の GPU・アクセラレータ監視。
- [lablup/all-smi](https://github.com/lablup/all-smi) ![](https://shvyac.github.io/b/lablup/all-smi.svg) - GPU ハードウェアのコマンドライン監視。

## コンテナ・GPU 実行環境

どのノードでも同じソフトウェア環境を動かすためのものです。

- [apptainer/apptainer](https://github.com/apptainer/apptainer) ![](https://shvyac.github.io/b/apptainer/apptainer.svg) - HPC で広く使われる Linux 用アプリケーションコンテナ。
- [NVIDIA/pyxis](https://github.com/NVIDIA/pyxis) ![](https://shvyac.github.io/b/NVIDIA/pyxis.svg) - Slurm 用のコンテナプラグイン。
- [NVIDIA/enroot](https://github.com/NVIDIA/enroot) ![](https://shvyac.github.io/b/NVIDIA/enroot.svg) - コンテナイメージを特権不要のサンドボックスに変換。Pyxis と組で使うことが多い。
- [NVIDIA/gpu-operator](https://github.com/NVIDIA/gpu-operator) ![](https://shvyac.github.io/b/NVIDIA/gpu-operator.svg) - Kubernetes 上の GPU を構成・管理。

## ストレージ・ファイルシステム

学習データなどの大きなファイルを共有するためのものです。

- [XTXMarkets/ternfs](https://github.com/XTXMarkets/ternfs) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/XTXMarkets/ternfs.svg) - 変更されない大きなファイル向けの分散ファイルシステム。XTX Markets が自社の機械学習用に開発。

## 構築・管理

クラスタの構築と、試験用の小さな環境づくりのためのものです。

- [giovtorres/slurm-docker-cluster](https://github.com/giovtorres/slurm-docker-cluster) ![](https://shvyac.github.io/b/giovtorres/slurm-docker-cluster.svg) - Docker Compose で動く Slurm クラスタ。MCP サーバーやエージェントを安全に試せる。
- [stackhpc/ansible-slurm-appliance](https://github.com/stackhpc/ansible-slurm-appliance) ![](https://shvyac.github.io/b/stackhpc/ansible-slurm-appliance.svg) - Ansible で構築する Slurm ベースの HPC 環境。
- [galaxyproject/ansible-slurm](https://github.com/galaxyproject/ansible-slurm) ![](https://shvyac.github.io/b/galaxyproject/ansible-slurm.svg) - Slurm の導入・管理用 Ansible ロール。
- [OleHolmNielsen/Slurm_tools](https://github.com/OleHolmNielsen/Slurm_tools) ![](https://shvyac.github.io/b/OleHolmNielsen/Slurm_tools.svg) - Slurm 管理者向けツール集。
- [neilmunday/slurm-mail](https://github.com/neilmunday/slurm-mail) ![](https://shvyac.github.io/b/neilmunday/slurm-mail.svg) - Slurm の通知メールを、より詳しいジョブ報告に置き換える。
- [Azure/cyclecloud-slurm](https://github.com/Azure/cyclecloud-slurm) ![](https://shvyac.github.io/b/Azure/cyclecloud-slurm.svg) - Azure CycleCloud で Slurm クラスタを構築。
- [aws-samples/aws-hpc-recipes](https://github.com/aws-samples/aws-hpc-recipes) ![](https://shvyac.github.io/b/aws-samples/aws-hpc-recipes.svg) - AWS で HPC 環境を作るためのレシピ集。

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

- [shvyac/awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/shvyac/awesome-hpc.svg) - HPC 全般（コンパイラ、MPI、ファイルシステム、構築など）。AI に限らない情報はこちら。
- [dstdev/awesome-hpc](https://github.com/dstdev/awesome-hpc) ![](https://shvyac.github.io/b/dstdev/awesome-hpc.svg) - shvyac/awesome-hpc のフォーク元。
- [coderonion/awesome-cuda-and-hpc](https://github.com/coderonion/awesome-cuda-and-hpc) ![](https://shvyac.github.io/b/coderonion/awesome-cuda-and-hpc.svg) - CUDA と HPC のプロジェクト集。
- [kjrstory/awesome-cloud-hpc](https://github.com/kjrstory/awesome-cloud-hpc) ![](https://shvyac.github.io/b/kjrstory/awesome-cloud-hpc.svg) - クラウド HPC の資料集。

## コントリビューション

プルリクエストを歓迎します。公式の URL と短い説明を添え、現在も保守されているプロジェクトを優先してください。Wikipedia へのリンクは使いません。可能であれば `README.md` と `README.ja.md` の両方を更新してください。

## shvyac の awesome リスト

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
