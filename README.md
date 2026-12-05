# Raubot LM engines

Raubot LM 使用的推論引擎（Windows x64、Linux x64）。下載位置：本頁的 **Releases**。

| 系統與顯示卡 | 要下載的檔案 |
|---|---|
| Windows，NVIDIA | `<引擎>-cuda-…-win-x64.zip`；繪圖和聽寫引擎另外要 `vendor-cuda-…-win-x64.zip` |
| Windows，AMD Radeon RX 6800／6900、7000、9000 系列 | `<引擎>-hip-…-win-x64.zip` 和 `vendor-hip-…-win-x64.zip` |
| Linux，NVIDIA | `<引擎>-cuda-…-linux-x64.zip`；繪圖和聽寫引擎另外要 `vendor-cuda-…-linux-x64.zip` |

`llama.cpp` 用於文字、看圖和語音模型；`stable-diffusion.cpp` 用於繪圖和影片；`whisper.cpp` 用於聽寫。建議直接在 Raubot LM 的「引擎」分頁下載安裝。

## AMD：另外要取得兩個檔案

HIP 引擎需要 AMD 的 `amdhip64_7.dll` 和 `amd_comgr.dll`（`rocm_sdk_core` 10.2.0），這兩個檔案不在本頁的壓縮檔裡。Raubot LM 0.5.6 以上會在「引擎」分頁提供「向 AMD 下載」，並核對是否和編譯時相同。離線安裝時，把這兩個檔案放進該引擎的資料夾。

## 安裝

Windows 安裝版的引擎資料夾是 `%LOCALAPPDATA%\com.raubotlm.desktop\engines\`（沒有就自己建立）。

1. 引擎解壓到 `engines\<引擎>\<版本>\`。引擎是檔名開頭（`llama.cpp`、`stable-diffusion.cpp`、`whisper.cpp`），版本是中間那一段，例如 `cuda-a386950-pe24f78`。
2. 函式庫解壓到 `engines\vendor\hip-10.2\`（AMD）或 `engines\vendor\cuda-13.3\`（NVIDIA 的繪圖和聽寫引擎）。
3. 重新打開 Raubot LM，到「引擎」分頁確認。

Linux 建議直接在「引擎」分頁下載安裝，或由主控派送到運算節點。

## 授權

- Raubot LM 引擎的條款見 `LICENSE`（`LICENSE-Raubot-LM.txt`）。`llama.cpp` 是 MIT（`LICENSE.txt`），其他第三方元件的授權列在 `LICENSE-third-party.txt`。
- AMD 函式庫與執行階段各自附授權檔。
- Windows 版引擎附有 Microsoft Visual C++ 執行階段，詳見 `NOTICE-Microsoft.txt`，不需另外安裝。
- NVIDIA 的函式庫（Windows：`cublas64_13.dll`、`cublasLt64_13.dll`；Linux：`libcudart`、`libcublas`、`libcublasLt`）依 NVIDIA CUDA EULA 提供，只供本引擎使用，詳見 `NOTICE-NVIDIA.txt`。

---

Inference engines used by Raubot LM (Windows x64 and Linux x64). Download them from **Releases**.

| System and GPU | Files to download |
|---|---|
| Windows, NVIDIA | `<engine>-cuda-…-win-x64.zip`; the drawing and transcription engines also need `vendor-cuda-…-win-x64.zip` |
| Windows, AMD Radeon RX 6800/6900, 7000 and 9000 series | `<engine>-hip-…-win-x64.zip` and `vendor-hip-…-win-x64.zip` |
| Linux, NVIDIA | `<engine>-cuda-…-linux-x64.zip`; the drawing and transcription engines also need `vendor-cuda-…-linux-x64.zip` |

`llama.cpp` runs text, vision and speech models, `stable-diffusion.cpp` images and video, `whisper.cpp` transcription. The easiest way to install them is the Engines tab in Raubot LM.

AMD HIP engines also need `amdhip64_7.dll` and `amd_comgr.dll` from AMD (`rocm_sdk_core` 10.2.0), which are not part of these archives. Raubot LM 0.5.6 or newer offers "Download from AMD" in the Engines tab and checks that the files match the ones used for the build. For offline installation, put the two files in the engine's folder.

On Windows the installed app keeps engines in `%LOCALAPPDATA%\com.raubotlm.desktop\engines\` (create it if needed). Unzip an engine into `engines\<engine>\<version>\` (the start and the middle part of the file name). Unzip the library package into `engines\vendor\hip-10.2\` (AMD) or `engines\vendor\cuda-13.3\` (NVIDIA drawing and transcription engines). Restart Raubot LM and check the Engines tab. On Linux, install from the Engines tab or send the engine to a worker from the controller.

The Raubot LM engine terms are in `LICENSE` (`LICENSE-Raubot-LM.txt`, in Chinese). `llama.cpp` is MIT licensed (`LICENSE.txt`); see `LICENSE-third-party.txt` for other components. AMD libraries carry their own licenses. The Windows engines include the Microsoft Visual C++ runtime files (see `NOTICE-Microsoft.txt`). The NVIDIA libraries (Windows: `cublas64_13.dll`, `cublasLt64_13.dll`; Linux: `libcudart`, `libcublas`, `libcublasLt`) are provided under the NVIDIA CUDA EULA for use by this engine only; they are not covered by the license of this project.
