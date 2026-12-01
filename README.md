# Raubo LM engines

Raubo LM 使用的推論引擎（Windows x64）。下載位置：本頁的 **Releases**。

| 顯示卡 | 要下載的檔案 |
|---|---|
| NVIDIA | `llama.cpp-cuda-….zip` |
| AMD Radeon RX 6800／6900、7000、9000 系列 | `llama.cpp-hip-….zip` 和 `vendor-hip-….zip` |

用於文字、看圖和語音模型。需要 Raubo LM 0.1.6 以上。

## 安裝

安裝版的引擎資料夾是 `%LOCALAPPDATA%\dev.raubolm.desktop\engines\`（沒有就自己建立）。

1. 引擎解壓到 `engines\llama.cpp\<版本>\`，版本就是檔名中間那一段，例如 `cuda-a386950-pe24f78`。
2. AMD 顯示卡另外把函式庫解壓到 `engines\vendor\hip-10.2\`。
3. 重新打開 Raubo LM，到「引擎」分頁確認。

## 授權

- Raubo LM 引擎的條款見 `LICENSE`（`LICENSE-Raubo-LM.txt`）。`llama.cpp` 是 MIT（`LICENSE.txt`），其他第三方元件的授權列在 `LICENSE-third-party.txt`。
- AMD 函式庫與執行階段各自附授權檔。
- 引擎附有 Microsoft Visual C++ 執行階段，詳見 `NOTICE-Microsoft.txt`，不需另外安裝。
- `cublas64_13.dll`、`cublasLt64_13.dll` 依 NVIDIA CUDA EULA 提供，只供本引擎使用，詳見 `NOTICE-NVIDIA.txt`。

---

Inference engines used by Raubo LM (Windows x64). Download them from **Releases**.

| GPU | Files to download |
|---|---|
| NVIDIA | `llama.cpp-cuda-….zip` |
| AMD Radeon RX 6800/6900, 7000 and 9000 series | `llama.cpp-hip-….zip` and `vendor-hip-….zip` |

For text, vision and speech models. Requires Raubo LM 0.1.6 or newer.

The installed app keeps engines in `%LOCALAPPDATA%\dev.raubolm.desktop\engines\` (create it if needed). Unzip an engine into `engines\llama.cpp\<version>\` (the middle part of the file name). For AMD GPUs also unzip the library package into `engines\vendor\hip-10.2\`. Restart Raubo LM and check the Engines tab.

The Raubo LM engine terms are in `LICENSE` (`LICENSE-Raubo-LM.txt`, in Chinese). `llama.cpp` is MIT licensed (`LICENSE.txt`); see `LICENSE-third-party.txt` for other components. AMD libraries carry their own licenses. The Microsoft Visual C++ runtime files are included (see `NOTICE-Microsoft.txt`). `cublas64_13.dll` and `cublasLt64_13.dll` are provided under the NVIDIA CUDA EULA for use by this engine only; they are not covered by the license of this project.
