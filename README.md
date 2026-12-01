# llm2026-rag-final
# 2026年大規模言語モデル講座2 最終課題コンペティション 提出コード

役割分離型2段階RAGおよび独立学習モデルの重み平均（Model Soup）による推論・学習コードです。

## ファイル構成

### 1. 検索・推論（最終提出用）
- `final_submission_run051.ipynb`: 最終提出用の検索・推論ノートブック（Hugging Face公開モデル4本を固定revision指定で読み込み、無料版相当T4 GPUにて約86分で完走を確認済み）

### 2. データ合成・データ構築
- `01_build_multihop_data.ipynb`: 2ホップ質問データの初期合成
- `01b_expand_multihop_data.ipynb`: 2ホップ質問データの追加合成（計14,256件）
- `15_train_ans_v7_comp.ipynb`: 正規表現による機械生成比較QAの構築

### 3. モデル学習・重み平均
- `05_train_reranker_ruri.ipynb`: 1段目リランカー（`ruri-reranker-ft-v1`）のListwise学習
- `07_train_hop2_reranker_and_multihyp.ipynb`: 2段目専用リランカー（`ruri-reranker-hop2-v1`）のListwise学習
- `06_train_vt3b.ipynb`: 2段目クエリ生成モデル（`vt3b-merged`）のLoRA学習・マージ
- `04_train_ans_v4.ipynb`: 最終回答モデルの構成①（`ans_v4`）のLoRA学習・マージ
- `08_train_ans_v5.ipynb`: 最終回答モデルの構成②③（`ans_v5a` / `ans_v5c`）のLoRA学習・3本重み平均
- `20261129-3-ans_v9_fresh.ipynb`: 最終回答モデルの構成④（`ans_v9_fresh`）のLoRA学習・マージ
- `build-upload_v9_fin_a40.ipynb`: 最終回答モデル（`ans-v9-soup-a50`）の50:50重み平均およびHugging Face公開

## 公開モデル一覧（Hugging Face）
- 1段目リランカー: https://huggingface.co/2tkmpe/llm2026-ruri-reranker-ft-v1
- 2段目リランカー: https://huggingface.co/2tkmpe/llm2026-ruri-reranker-hop2-v1
- 2段目クエリ生成: https://huggingface.co/2tkmpe/llm2026-vt3b-merged
- 回答生成（最終）: https://huggingface.co/2tkmpe/llm2026-ans-v9-soup-a50
