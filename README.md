# 施工工地周邊車道人車安全偵測

Construction Site Surrounding Road Safety Detection

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Wei-Ren-Liao/1151-2115-/blob/main/Construction_Safety_Final_Demo.ipynb)

## 專題介紹

本專題結合兩種 YOLO 物件辨識模型、工程車物件追蹤及動態電子圍籬，辨識施工工地周邊人員、一般車輛與工程車輛，並在人員進入工程車影像危險區域時產生警示。本儲存庫為課程學習與期末展示程式的公開整理版。

## 研究與實作內容

- 通用物件模型與工程車專用模型整合，辨識三大類物件。
- 依 IoU 與重疊比例排除重複辨識；靜態圖片進行類別內 NMS。
- 工程車 ByteTrack 追蹤及 EMA 邊界框平滑。
- 依工程車位置、尺寸與類別建立動態梯形電子圍籬。
- 以人員邊界框底部中心點進行侵入判定。
- 警示保持與事件統計、警示截圖及 CSV 紀錄。
- 完整影片與模擬即時串流處理，統計 FPS、跳幀、模擬延遲等指標。
- 一鍵環境恢復、選用備援影片播放與 ZIP 備份還原。

上述為本 Notebook 的系統實作內容；最終辨識使用既有預訓練權重，不宣稱權重為本專題自行訓練。

## 模型及工具來源

| 項目 | 檔案 / 工具 | 來源與用途 |
| --- | --- | --- |
| 通用辨識 | `yolo26s.pt` | [Ultralytics 專案](https://github.com/ultralytics/ultralytics)，辨識人員及一般車輛 |
| 工程車辨識 | `yolo26l_construction_v1.pt` | [Zaafan/sitesense-weights](https://huggingface.co/Zaafan/sitesense-weights)，辨識 8 類工程車 |
| 工程車追蹤 | ByteTrack | [ByteTrack 原始專案](https://github.com/ifzhang/ByteTrack)，透過 Ultralytics 整合使用 |

工程車類別：excavator、dump_truck、bulldozer、wheel_loader、mobile_crane、tower_crane、roller_compactor、cement_mixer。

模型權重與原始素材不隨本儲存庫發佈；執行時依原始程式從模型來源取得權重，或使用具有合法使用權的既有備份。各模型、第三方套件及素材的授權依各來源條款為準；公開前請自行確認。本公開整理版未額外指定授權，亦不授予第三方模型或素材的再散布權。

## 執行環境

- Google Colab、Python 3；建議 GPU（原始紀錄使用 T4）。
- 原始 Notebook 成功載入模型的版本：Ultralytics 8.4.241、Hugging Face Hub 1.33.0、LAP 0.5.14。
- 其他依賴：Colab 環境的 PyTorch、Torchvision、OpenCV、NumPy、Pandas、IPython、tqdm；H.264 轉檔使用 FFmpeg。
- [requirements.txt](requirements.txt) 記錄上述三項已知版本，並非完整跨平台環境鎖定檔。Notebook 第 0 格會自動檢查及安裝這三項套件；若選用舊備份，既有版本清單優先。CPU 可嘗試執行，但不保證即時速度。

## 快速開始

1. 點上方 **Open In Colab**，或在 Colab 開啟 [Notebook](Construction_Safety_Final_Demo.ipynb)。
2. 選擇「執行階段 → 變更執行階段類型 → GPU」（若無可用 GPU，使用 CPU）。
3. 執行第 0 格「一鍵恢復」，等待環境及兩個模型載入；首次需要網路。若套件安裝後要求重啟，重新執行第 0 格。
4. **執行第 0 格的下一個程式格，建立影片上傳函式。** Demo B、C 依賴此函式。
5. 選擇一種展示模式，依畫面上傳有權使用的圖片或影片。不要直接「全部執行」，因各模式會要求不同素材。
6. 查看畫面與結果。預設輸出在 `/content/Construction_Safety_Final/results/`；工作階段中斷前請下載需要的成果。

| 展示模式 | 功能 | 主要成果 |
| --- | --- | --- |
| Demo A | 單張圖片辨識 | 標示後圖片、圍籬及警示數量 |
| Demo B | 完整影片逐影格辨識 | MP4、警示事件 CSV、統計 CSV、警示截圖；H.264 轉檔成功時提供播放版 |
| Demo C | 預錄影片模擬即時串流（預設 30 秒） | 即時畫面顯示、跳幀、FPS、模擬延遲、事件及統計 CSV |

### 選用：備份與還原

預設不掛載 Google Drive。若需跨工作階段保存，可在第 0 格設定 `USE_DRIVE = True`，授權自己的 Google Drive；資料將存放於 `MyDrive/Construction_Safety_Final/`。還原 ZIP 時也須選擇同一設定。H 格以 `PLAYBACK_USE_DRIVE` 選擇來源，只播放已保存影片，不會重新推論。I 格可下載執行資料備援包；它與 GitHub 原始碼 ZIP 不同。

## 歷史實驗成果

以下為原 Notebook G 格保留的先前實測數據，而非本公開整理版重新驗證的結果。

| 指標 | 基礎影片 | ByteTrack + EMA + 防抖 | 模擬即時 |
| --- | ---: | ---: | ---: |
| 處理影格 | 931 | 931 | 693 |
| 耗時（秒） | 41.48 | 46.43 | 30.01 |
| 平均 FPS | 22.44 | 20.05 | 23.09 |
| 原始警示影格 | 67 | 69 | 54 |
| 最終警示影格 | 67 | 134 | 107 |
| 警示事件 | 6 | 2 | 2 |
| 跳過影格 | 0 | 0 | 205 |
| 平均模擬延遲（ms） | — | — | 58.62 |
| P95 模擬延遲（ms） | — | — | 77.62 |

不同影片、硬體及環境的結果可能不同。完整影片與模擬串流的處理策略不同，表中 FPS 不應直接解讀為模型準確度或性能提升比例。

## 系統限制與注意事項

- 本 Notebook 的圍籬警示**僅對人員**觸發；一般車輛目前僅辨識與標示。ByteTrack 追蹤用於工程車。
- Demo C 使用預錄影片模擬即時串流，不是 Webcam 或真實攝影機串流；延遲未包含瀏覽器最終顯示延遲。
- 圍籬依 2D 影像座標估算，未驗證實際物理安全距離，可能漏檢或誤報。此研究原型不能取代實際工安防護措施。
- 模型下載依賴外部服務，現有模型及套件是否可下載、相容及實際 GPU 推論須在 Colab 中確認。
- 請勿上傳私人 API Key、模型權重、未授權的資料集、含可識別人臉或車牌的未處理素材。

## 檔案說明

| 檔案 | 用途 |
| --- | --- |
| [Construction_Safety_Final_Demo.ipynb](Construction_Safety_Final_Demo.ipynb) | 完整程式、操作步驟與歷史數據 |
| [requirements.txt](requirements.txt) | 已知套件版本 |
| [.gitignore](.gitignore) | 排除暫存資料、模型權重、敏感檔案等 |
| README.md | 專題介紹與執行指南 |

公開版保留原辨識邏輯及歷史數字；已移除執行輸出、內嵌影音與多餘中繼資料，調整初始套件版本及 Drive 使用設定。Open in Colab 連結依目前的儲存庫名稱、main 分支與根目錄檔名配置；需在完成 GitHub 上傳後測試。
