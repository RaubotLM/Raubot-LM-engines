# Raubo LM engines

Raubo LM 使用的推論引擎（Windows x64）。下載位置：本頁的 **Releases**。

| 檔案 | 用途 |
|---|---|
| `llama.cpp-cuda-….zip` | 文字、看圖、語音模型，NVIDIA 顯示卡（含需要的 NVIDIA 函式庫） |
| `llama.cpp-hip-….zip` | 文字、看圖、語音模型，AMD 顯示卡 |
| `vendor-hip-….zip` | HIP 版需要的 AMD 函式庫 |

## 安裝

1. 引擎解壓到 `engines/llama.cpp/<版本>/`，版本就是檔名中間那一段。
2. AMD 顯示卡另外下載函式庫，解壓到 `engines/vendor/<版本>/`，例如 `engines/vendor/hip-10.2/`。

## 授權

- `llama.cpp` 和 Raubo LM 對它的修改是 MIT；引擎內含的其他元件授權列在 `LICENSE-third-party.txt`。
- AMD 函式庫與執行階段各自附授權檔。
- `cublas64_13.dll`、`cublasLt64_13.dll` 依 NVIDIA CUDA EULA 提供，只供本引擎使用，不適用 MIT，詳見 `NOTICE-NVIDIA.txt`。

---

Inference engines used by Raubo LM (Windows x64). Download them from **Releases**.

Unzip an engine into `engines/llama.cpp/<version>/` (the middle part of the file name). For AMD GPUs also unzip the library package into `engines/vendor/<version>/`.

`llama.cpp` and the Raubo LM changes to it are MIT licensed; see `LICENSE-third-party.txt` for other components. AMD libraries carry their own licenses. `cublas64_13.dll` and `cublasLt64_13.dll` are provided under the NVIDIA CUDA EULA for use by this engine only; they are not covered by the MIT license.
