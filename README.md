# 文言文模型聊天（GitHub Pages 版）

在瀏覽器中運行 ClassicalChinese-V1 / V2 / V3 文言文模型，與之對談，可從側欄切換版本。模型推論完全在訪客的瀏覽器裡完成（[wllama](https://github.com/ngxson/wllama)，即 llama.cpp 的 WebAssembly 版），不需要任何後端伺服器，對話紀錄只保存在訪客自己的瀏覽器（localStorage）。

這個 repository 只包含文字檔案（`index.html`、`README.md`、`.nojekyll`），沒有任何 binary。執行時，瀏覽器會從外部載入：

- **wllama 4.1.0**（JS 與 WebAssembly，含 Safari / iPhone 相容版）— 從 jsDelivr CDN 載入，版本已固定：
  - `https://cdn.jsdelivr.net/npm/@wllama/wllama@4.1.0/esm/index.js`
  - `https://cdn.jsdelivr.net/npm/@wllama/wllama@4.1.0/esm/wasm/wllama.wasm`
  - `https://cdn.jsdelivr.net/npm/@wllama/wllama-compat@4.1.0/wasm/wllama.wasm`
- **模型權重**（依版本切換）— 從 Hugging Face 載入：
  - V1（74.86M 參數，Q4_K_M 約 48 MB）：`https://huggingface.co/collapse-python/ClassicalChinese-v1-GGUF/resolve/main/ClassicalChinese-V1-Q4_K_M.gguf`
  - V2（74.86M 參數，Q4_K_M 約 48 MB）：`https://huggingface.co/collapse-python/ClassicalChinese-v2-GGUF/resolve/main/ClassicalChinese-V2-Q4_K_M.gguf`
  - V3（247.79M 參數，Q4_K_M 約 182 MB）：`https://huggingface.co/collapse-python/ClassicalChinese-v3-GGUF/resolve/main/ClassicalChinese-V3-Q4_K_M.gguf`

GitHub Pages 不會送出限制性的 CSP，jsDelivr 與 Hugging Face 也都提供 CORS 標頭，所以跨來源載入可以正常運作。第一次發問會下載所選模型並顯示進度（V1／V2 約 48 MB、V3 約 182 MB），之後由瀏覽器快取（OPFS），再次開啟載入較快。

## 部署到 GitHub Pages

1. 把 `index.html`、`README.md`、`.nojekyll` 三個檔案放到 repository 的 `main` 分支根目錄。
2. 到 repository 的 **Settings → Pages**，在 **Build and deployment** 選擇 **Deploy from a branch**，分支選 `main`、資料夾選 `/ (root)`，按 Save。
3. 等一兩分鐘，網站會出現在 `https://<你的帳號>.github.io/<repo 名稱>/`。

頁面本身不依賴相對路徑的資產，所以放在 project site 的子路徑（`/<repo>/`）下也能正常運作。

## 使用說明

- 從側欄「V1 / V2 / V3」下拉選單切換模型；切換後會重新載入模型（V1／V2 約 48 MB、V3 約 182 MB），第一次下載後使用快取。
- 側欄「進階設定」可調整：上下文 tokens（預設 512）、最多生成 tokens（預設 192）、Top-p（預設 0.90）、重複懲罰（預設 1.10）、帶入歷史則數（預設 16）、量化版本（Q4_K_M / Q8_0 / QNVFP4 / f32，各版本檔案大小不同，介面會顯示所選版本的約略大小），以及清除對話與設定。
- 更改上下文或量化版本會卸載目前模型並於下次發問時重新載入；模型原生訓練上下文為 512，調高上下文可能影響長對話品質。
- 四種程度（輸入框上方）：`low`（temp 0，96 tokens）、`medium`（0.4，192 tokens）、`high`（0.55，256 tokens）、`max`（0.7，384 tokens）；進階設定可微調各程度參數。
- 答覆串流顯示，可中途停止；新對話不需確認。
- GitHub Pages 無法設定 COOP/COEP 標頭，所以多執行緒不可用，推論以單執行緒 CPU 運行；V1／V2 只有 74.86M 參數，一般裝置仍可流暢生成；V3 為 247.79M 參數（0.25B），下載量與生成時間都較高，速度依訪客裝置而定。

## 授權

- 模型 ClassicalChinese-V1 / V2 / V3 採 **AGPL-3.0** 授權，來源：https://huggingface.co/collapse-python/ClassicalChinese-V1 、 https://huggingface.co/collapse-python/ClassicalChinese-V2 與 https://huggingface.co/collapse-python/ClassicalChinese-V3 。再散布或修改時請遵守 AGPL-3.0 條款。本 repository 不散布模型權重，權重於執行時自 Hugging Face 載入。
- wllama 採 MIT 授權，於執行時自 jsDelivr CDN 載入。
