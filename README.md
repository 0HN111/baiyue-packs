# 百岳 PMTiles 離線包主機（玉山包）

baiyue-toolkit 單檔離線包的靜態主機內容。前端以 `NEXT_PUBLIC_PMTILES_BASE_URL` 指向本目錄的公開 URL，讀 `index.json` 列包、下載 `.pmtiles` 後離線開啟。

## 檔案

| 檔案 | 大小 | 內容 |
|---|---|---|
| `index.json` | 347 B | 包清單（id、名稱、vector/dem 檔名、bytes、bbox、center、updated） |
| `yushan.pmtiles` | 1,243,732 B | 玉山向量圖磚 z0–15（211 tiles），bbox 120.88–120.99°E、23.42–23.53°N |
| `yushan-dem.pmtiles` | 1,240,228 B | 玉山 DEM terrarium PNG z11–13（22 tiles） |

玉山包合計 2,483,960 B（約 2.5 MB）。

## 授權標示

- 向量資料：© OpenStreetMap contributors，ODbL。由 Protomaps Basemap（OSM + Natural Earth）20261231 daily build 以 pmtiles CLI extract 產生；地圖上必須顯示 attribution。
- DEM：Terrain Tiles（AWS Open Data），terrarium 編碼，來源含 SRTM/GMTED 等公開資料集，須標示出處。
- 本目錄的包檔是上述公開資料的裁切封裝，授權依各來源條款。

## 產生方式

- 向量：`pmtiles extract` 自 Protomaps daily build，bbox 120.88,23.42,120.99,23.53，z0–15。
- DEM：AWS Terrain Tiles 公開桶抓 z11–13 terrarium PNG（22 張）→ 組 MBTiles（TMS tile_row）→ `pmtiles convert` 成單檔。
- 驗證：`pmtiles show` 兩檔 header 合法（spec v3、bounds/zoom/tile 數正確）。

## 主機注意事項（GitHub Pages）

- 單檔限制：GitHub 單檔上限 100 MB、Pages 站台建議 < 1 GB、每月頻寬軟上限 100 GB。單山包約 2.5 MB，100 座全放估計 150–250 MB，仍在限制內；全台包（z15 254 MB）不放這裡。
- CORS：GitHub Pages 預設回 `Access-Control-Allow-Origin: *`，前端可跨域 fetch `index.json` 與 `.pmtiles`（含 Range 請求）。
- MIME：`.pmtiles` 會以 `application/octet-stream` 供應，前端以 blob 下載不受影響；`index.json` 為 `application/json`。
- 更新包時同步更新 `index.json` 的 `bytes` 與 `updated`，前端以此顯示大小與包日期。
