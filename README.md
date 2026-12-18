# gsm8k（GSM8K）

Hugging Face 資料集 [openai/gsm8k](https://huggingface.co/datasets/openai/gsm8k) 的完整複本。整份 5.9 MB，一個 repo 放得下，沒有分 part。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 小學數學應用題 |
| 訓練步驟 | 文字 RL |
| 規模 | 訓練 7,473 題 |
| 用到的訓練框架 | verl，62 支腳本 |
| 授權 | MIT |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `gsm8k/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[openai/gsm8k](https://huggingface.co/datasets/openai/gsm8k)，revision `740312add88f781978c0658806c59bc2815b9866`，2026-12-18 下載，收錄 6 個檔案、5,898,742 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`gsm8k/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 7,935 | gsm8k |
| `eval.yaml` | 920 | gsm8k |
| `main/test-00000-of-00001.parquet` | 419,088 | gsm8k |
| `main/train-00000-of-00001.parquet` | 2,306,545 | gsm8k |
| `socratic/test-00000-of-00001.parquet` | 486,995 | gsm8k |
| `socratic/train-00000-of-00001.parquet` | 2,677,259 | gsm8k |

另外有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 還原

下載後 `gsm8k/` 就是原本的資料集，可以直接讀：

```bash
git clone --depth 1 https://github.com/chihyu-wang-tsmc/gsm8k.git
cd gsm8k
sha256sum -c SHA256SUMS
```

合併後的 `gsm8k/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./gsm8k")` 讀，或直接讀裡面的檔案。
