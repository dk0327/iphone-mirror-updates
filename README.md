# iPhone Mirror 更新來源

這個 repo 是「iPhone Mirror」（Windows 投影/操控 iPhone 工具）的**線上更新來源**，請保持**公開**（程式不帶任何 token，直接讀公開網址）。程式碼在私人 repo `iphone-mirror`。

## 檔案
| 路徑 | 用途 |
|---|---|
| `update.json` | 最新版資訊：version、url、sha256、size、date、notes |
| `releases/iphone-mirror-<版本>-win64.zip` | Windows 64 位元版（內含 iphone-mirror.exe、ios.exe、setup-wda.cmd、README） |

## 更新怎麼運作
1. 程式啟動時（或按「檢查更新」）讀取 `https://raw.githubusercontent.com/dk0327/iphone-mirror-updates/main/update.json`。
2. `version` 比目前版本新才提示，並顯示 `notes`。
3. 按「立即更新」下載 `url`（只接受 GitHub 的 HTTPS 網址），核對 `size` 與 **SHA-256**，不符就刪檔。
4. 解壓後由批次檔等程式關閉、覆蓋檔案、重新啟動。

> raw.githubusercontent.com 有約 5 分鐘快取，剛推送的新版可能要稍等。

## 發布新版流程
1. 在 `iphone-mirror` repo 改 `VERSION`，執行 `NOTES="..." ./build.sh`。
2. 把 `dist/iphone-mirror-<版本>-win64.zip` 放到 `releases/`，**先 commit/push zip**。
3. 再把 `dist/update.json` 複製成這裡的 `update.json`，commit/push。
