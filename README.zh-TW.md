[English](README.md) | 繁體中文

# corridorkey-greenscreen

## 推廣重點 ／ Why & Highlights

> **先量出綠幕去背在哪裡失敗，再驗證修法有沒有用。**<br>
> **Measure where chroma keying fails, then test a fix against it.**

髮絲綠邊、肩膀溢色、邊緣爬動老是出現。這是研究實驗台，不是一鍵去背軟體。<br>
Green hair rims, shoulder spill and crawling edges keep coming back. This is a research bench, not a one-click keyer.

- **CorridorKey 逐格去背，批次可續跑**<br>Frame-by-frame CorridorKey matting with resumable batches
- **三代 Resolve DCTL 去溢色著色器**<br>Three generations of Resolve DCTL despill shaders
- **防止誤清資料夾與產出空檔**<br>Guards against wiping folders or producing empty output

## 快速上手

```powershell
git clone https://github.com/TWilightStudio-AI/corridorkey-greenscreen.git
cd corridorkey-greenscreen
pip install -r requirements.txt
$env:COMFYUI_ROOT = "D:\ComfyUI_windows_portable"
python .\skills\corridorkey-video-matting\scripts\run_corridorkey_video_matte.py --help
```

需要裝有 CorridorKey 節點的 ComfyUI、可用速度需 CUDA 顯卡，以及 ffmpeg。

---

## 完整說明

綠幕去背研究台：用測試素材跑 CorridorKey 去背模型，把它的 alpha 和傳統色鍵比較，再透過 DaVinci Resolve 用特製的去溢色著色器重建乾淨合成。

## 做什麼／為什麼

色鍵會在特定且可重現的地方失敗——逆光髮絲的綠邊、面向綠幕的肩膀溢色、影格之間爬動的 alpha 邊緣。這個倉庫是用來量測這些失敗並試修法的實驗台，不是完成品去背器。

三條線：

- **`run_corridorkey_test.py`／`skills/.../run_corridorkey_video_matte.py`** — 逐格驅動 CorridorKey ComfyUI 自訂節點處理片段，寫出 alpha 與合成串流。
- **`resolve_tools/*.dctl`** — 三代 DaVinci Resolve DCTL 去溢色著色器。目前版本是 `v3_edge`：針對「來源 RGB 加 alpha」合成做積極的邊緣去溢色。
- **`scripts/build_*.py`** — 建立 Resolve 端的比較：cube-holdout alpha、邊緣修正、混合合成，加上 `.cube` LUT 與 Resolve 匯入用的專案素材整備。

`run_corridorkey_batch.ps1` 對整個資料夾的片段跑去背，每支片段有完成標記，中斷的批次會續跑而不是重來。

## 環境需求

- **裝有 CorridorKey 自訂節點的 ComfyUI。** 去背階段呼叫 ComfyUI 內嵌的 Python。
- 要有可用速度需 **支援 CUDA 的 PyTorch**。原始工作在 8 GB 的 RTX 2070 上完成，所以測試素材先縮到 720p。
- `numpy`、`opencv-python`、`Pillow`——見 `requirements.txt`。
- `PATH` 上的 **ffmpeg**，或用 `FFMPEG` 指向執行檔。
- **DaVinci Resolve Studio**，只有 `scripts/build_davinci_*.py` 那一半需要。

### 設定

沒有任何東西寫死在特定機器上，有什麼就設什麼：

| 變數 | 使用者 | 意思 |
| --- | --- | --- |
| `COMFYUI_ROOT` | 去背 | ComfyUI 可攜版根目錄。CorridorKey 節點預期在 `ComfyUI/custom_nodes/ComfyUI-CorridorKey`。 |
| `FFMPEG` | 所有編碼 | ffmpeg 完整路徑，預設用 `PATH` 上的 `ffmpeg`。 |
| `FFMPEG_DIR` | `run_corridorkey_batch.ps1` | 批次執行時加到 `PATH` 最前面的目錄。 |
| `CORRIDORKEY_SCRIPTS` | 批次執行器 | 去背腳本位置，預設用本倉庫內的版本。 |
| `CORRIDORKEY_BATCH_ROOT` | 批次執行器 | 要處理的片段資料夾，也可用 `-Root` 傳入。 |
| `BACKSTAGE_WORK_DIR` | Resolve 建置 | 素材整備暫存區，預設 `./_backstage`。 |
| `RESOLVE_SCRIPT_API` | Resolve 建置 | Blackmagic scripting 根目錄（不在標準位置時）。 |
| `RESOLVE_LUT_DIR` | Resolve 建置 | 產生的 `.cube` 寫到哪裡讓 Resolve 看得到。 |

## 安裝

```
git clone https://github.com/TWilightStudio-AI/corridorkey-greenscreen.git
cd corridorkey-greenscreen
pip install -r requirements.txt
```

然後取得測試素材（見下），並把 `COMFYUI_ROOT` 指到你的 ComfyUI。

## 測試素材

**倉庫內不含任何影片。** [`SOURCES_AND_LICENSES.md`](SOURCES_AND_LICENSES.md) 列出用過的每支片段、來源頁、授權與選它的理由，都能從該處網址下載。

加自己的素材前值得先讀那份檔案。原始實驗台的每支片段都追到明確授權——經由 Voice of America 的公有領域、具名標示的 CC-BY 3.0、CC-BY 4.0——因為不能發表的去背比較，就是不能討論的比較。

## 用法

去背單支片段：

```powershell
$env:COMFYUI_ROOT = "D:\ComfyUI_windows_portable"
python .\skills\corridorkey-video-matting\scripts\run_corridorkey_video_matte.py --help
```

整夾批次，可續跑：

```powershell
$env:COMFYUI_ROOT = "D:\ComfyUI_windows_portable"
powershell -ExecutionPolicy Bypass -File .\run_corridorkey_batch.ps1 -Root "D:\clips"
```

它在 `<Root>\corridorkey` 底下寫 `batch_corridorkey.log` 與 `batch_status.csv`，每支完成的片段放一個 `_corridorkey_complete.txt` 標記，重跑時跳過已完成的。

重建 alpha 邊緣：

```powershell
python .\scripts\build_edgefix_alpha.py --help
```

安裝去溢色著色器：把 `.dctl` 複製到 Resolve 的 LUT 目錄，再於調色頁以 DCTL 節點選用。

## 測試

```
python -m pytest
```

50 個測試，全部通過。`pytest.ini` 限制只收 `tests/`，因為 `run_corridorkey_test.py` 雖然是執行腳本，卻符合 pytest 預設的 `*_test.py` 樣式。

**測試需要能 import `torch`**，因為去背模組在開頭就匯入它，而且有幾個測試會替換 `torch.cuda.is_available`。CPU 版就夠：

```
pip install torch --index-url https://download.pytorch.org/whl/cpu
```

沒裝的話 50 個裡有 24 個會在匯入時以 `No module named 'torch'` 失敗，看起來像測試壞掉，其實只是缺相依。

這套測試是在實作前當契約寫的，很長時間有一半不過。它指出的缺口已補上：

- **輸出目錄防護。** `clean_frame_dirs` 會刪除並重建五個影格資料夾，所以現在拒絕碰不是本工具建立的目錄。執行時在輸出夾寫 `.corridorkey_output` 標記；有影格資料夾但沒有標記的目錄，在刪任何東西之前就拒絕。全新的空目錄一律接受。
- **影格率檢查。** 兩支 alpha 重建腳本在解碼器啟動前就拒絕影格率與原片不同的 alpha 片段，否則同尺寸不同影格率會默默漂移。
- **零影格檢查。** 兩個解碼器都開了卻沒產出任何完整影格時，現在會丟錯，而不是回傳 `0` 留下一個看似成功的空檔。

這些是用真實 ffmpeg 輸出驗過的，不只是測試裡的 mock。

## 已知限制

- **這是實驗台，不是產品。** 沒有「丟一支片段、拿回完成去背」的單一入口。
- **沒有 ComfyUI 加 CorridorKey 節點就什麼都跑不了**；那是另外安裝的東西，本倉庫沒有內含也沒鎖版本。
- **顯示卡記憶體是天花板。** 原始工作為了塞進 8 GB 全部縮到 720p；更大的畫面需要更多。
- **Resolve 那一半需要 Resolve Studio**，透過 scripting API 驅動，無法在無介面或沒授權的機器上執行。
- **DCTL 著色器是針對特定測試片段用眼睛調的。** 常數請當起點。
- **輸出目錄標記是檔案不是鎖。** `.corridorkey_output` 阻止工具清空它沒建立的資料夾，擋不住人手動刪除或放置標記。

## 授權

程式碼 MIT，見 [LICENSE](LICENSE)。

測試素材不在此散布；每支片段自己的授權記在 [`SOURCES_AND_LICENSES.md`](SOURCES_AND_LICENSES.md)。
