# PROGRESS

- last_machine: AFRO
- last_updated: 2026-12-06T23:18:23+08:00
- sync_state: synced
- handoff: 2026-12-06 上架 2514 期週報（2026.12.06，1,455,497 bytes）與 12-06 主日直播（`psRk6yotU6A`，信息：在盼望中彼此建立，帖撒羅尼迦前書 5:12-24），11-29 取消 `isCurrentWeek`。本機原缺 `node_modules`，已 `npm ci` 重建；`astro build` 136 頁通過，發布 `393ce67`、Actions 部署成功，線上 PDF 與直播頁 200。收工文件與駕駛艙已更新，鏡像 293 檔、79.45 MB，`check-drive` 判定 `SYNCED`。
- MCP：notebooklm, notion

## 交接卡

- 現在做到哪：2514 期週報與 12-06 主日直播已上架、線上驗證 200；收工文件、駕駛艙與鏡像完成
- 最後 commit：`a0c5fe1`（收工文件；同步狀態 commit 緊接其後，見 `git log`）
- 已 push：是
- 下一步第一個動作：更換高解析 Hero／OG（需至少 1920 寬素材），或跑 FB 素材庫 Phase A
- 阻塞：Hero／OG 缺高解析素材；歷史照片與兒童肖像同意原則未定
- 相關檔案／計畫：`src/content/liveStream/2026-12-06.md`、`src/content/bulletins/2026-12-06.md`、`public/uploads/bulletins/bulletin-2026-12-06.pdf`
- 讀取提示：只讀本卡與「下一步」，不要整檔重讀
- 更新時間／機器：2026-12-06 23:18／AFRO

## 目前目標

1. FB 歷史素材庫 Phase A：驗證 Meta Graph API 讀得到自家粉專資料（半天，不寫程式）。
2. 依 2026-10-27 健檢結論執行 Phase 0（下架測試公告、刪重複 draft、修正 09-12 檔名、下架 3 支失效直播、補 404 頁、修正 CMS slug；隱私頁已於 2026-11-17 完成）。
3. 建立素材收件匣，把手上照片與文件集中，再挑選適合的內容上網站。

## 已完成

- 2026-10-27 全站健檢：sitemap 131 網址、43 期週報 PDF 全部 200、CMS OAuth worker 正常。
- 2026-10-28 從 GitHub clone 到本機工作區，改由 `D:\AI-Projects\教會網站_台中北屯貴格會` 作為正本；Synology `_CaseConflict` 資料夾不再編輯。
- 2026-10-28 建立 Synology 鏡像 `_mirror\教會網站_台中北屯貴格會`（277 檔、72.44 MB）；等雲端上傳確認後再把 `sync_state` 改 `synced`。
- 2026-11-06 建立 FB 歷史素材庫計畫（三層架構：原始層在 Synology、索引層進 repo、發布層精選壓縮；Phase A–E）。
- 2026-11-06 確認 Meta 已移除粉專層級一次性匯出，Phase B 取消；歷史資料改以 Meta Graph API 為唯一管道。
- 2026-11-06 確認 `sync_state: synced`（原待辦「確認 Synology 上傳後改 synced」已完成）。
- 2026-11-08 驗證使用者下載的 FB 粉專匯出 zip：確認為本粉專（`@tcfcTAIWAN`、分類「基督教會」、官網 `tcfc.tw`、衛道路112號），但內容僅 `profile_information` 4 檔，無貼文／相片／影片／粉絲／洞察。
- 2026-11-08 建立 `教會資料\` 素材收件匣（01_粉專匯出／02_照片／03_文件／04_待分類），已 gitignore；匯出檔解壓完成，並產出可讀的 `粉專基本資料.md`（含 321 理念與聚會時間）。
- 2026-11-08 更新 `.gitignore`（`教會資料/`）並發布（`6a2b322`）。
- 2026-11-08 上架 2509（2026.11.01）、2510（2026.11.08）期週報與兩週主日直播（`2073671`）。
- 2026-11-09 移除誤放的 2505 期重複 PDF（`5817edc`）；原檔在 `src/content/bulletins/public/uploads/bulletins/`，不在服務路徑，線上不受影響。
- 2026-11-10 開工驗證上述兩筆：線上 PDF 200、大小一致、週報頁列 2509／2510、首頁顯示 11-08 直播；另查出 11-08 影片禁止嵌入。
- 2026-11-10 診斷 CMS 登入失敗：Worker、OAuth 憑證、線上設定都正常，原因是瀏覽器帳號 `afrokhl-alt` 對 repo 沒有 push 權限；已邀為 collaborator（write），並在 `AGENTS.md` 明定「repo owner／commit 作者」與「CMS 登入帳號」分工。
- 2026-11-10 `afrokhl-alt` 接受 collaborator 邀請，CMS 後台登入成功；雙身分規則同步寫入全域 `AGENTS.md`。
- 2026-11-17 上架 2511 期週報（2026.11.15，1,678,091 bytes）與 11-15 主日直播（`Gke-Zx76yOg`，信息：質疑、拒絕與災禍（二））；11-01、11-08 的 `isCurrentWeek` 取消。
- 2026-11-17 新增隱私權政策頁 `src/pages/privacy.astro`（Google OAuth 應用程式發布用），Footer 加入連結（`543871c`）。
- 2026-11-24 上架 2512 期週報（2026.11.22，1,615,407 bytes、4 頁）與 11-22 主日直播（`f5eYcDAGv-0`，信息：想不通的時候，進上帝的聖所，詩篇 73 篇）；11-15 取消 `isCurrentWeek`。影片 oEmbed 回應 200，判斷可嵌入。
- 2026-11-24 在 YouTube Studio 開啟 11-08（`Y7HNCo-B_I4`）與 11-15（`Gke-Zx76yOg`）的「允許嵌入」；實測三支直播（含 11-22）皆 `playableInEmbed=true`、oEmbed 200。
- 2026-11-24 清理舊直播檔殘留的 `isCurrentWeek: true`（2026-09-27、10-11、10-18、10-25 改 false）。
- 2026-11-24 Phase 0（保留測試公告）：刪除 2505 重複 draft `2026-10-03.md`；`2026-09-12.md` 改名 `2026-09-13.md` 並加 `/media/live/2026-09-12` → `/media/live/2026-09-13/` 轉向；下架 3 支失效直播（2025-10-26 `oI5nph00Yjg` ERROR、2026-07-05 `_JRyhAcYmuM` LOGIN_REQUIRED、2026-10-11 `TchLYj4FprM` ERROR）；新增 `src/pages/404.astro`；CMS slug 改為 `{{date | date('YYYY-MM-DD')}}` 避開 UTC 前一天；新增 `scripts/preflight-check.mjs` 並接進 `publish-site.mjs`。
- 2026-12-01 上架 2513 期週報（2026.11.29，982,369 bytes、PDF 首頁 `%PDF`）與 11-29 主日直播（`PnZ85_InFgg`，信息：在盼望中警醒等候，經文：帖撒羅尼迦前書 5:1-11）；`playableInEmbed=true`、oEmbed 200，11-22 取消 `isCurrentWeek`。`preflight` 通過、`astro build` 成功、部署成功（`200e8dc`，Actions run 46545422119），線上 PDF 200、大小一致。
- 2026-12-06 上架 2514 期週報（2026.12.06，1,455,497 bytes、PDF 首頁 `%PDF`）與 12-06 主日直播（`psRk6yotU6A`，信息：在盼望中彼此建立，經文：帖撒羅尼迦前書 5:12-24）；11-29 取消 `isCurrentWeek`。本機缺 `node_modules`，`npm ci` 重建後 `astro build` 136 頁通過；`preflight` 通過、部署成功（`393ce67`，Actions run 47665502550），線上直播頁含影片 ID、PDF 200、大小一致。

## 進行中

- 無。

## 待辦

1. FB 歷史素材庫 Phase A：建 Meta app、用 Graph API Explorer 打 `GET /me/accounts` 與 `GET /{page-id}/posts?limit=5`，確認自家粉專資料讀得到（約半天，不寫程式）。
2. Phase 0 收尾：更換高解析 Hero／OG（需素材，至少 1920 寬）、決定是否移除未使用的 `src/assets/logo-white.jpg`（4000×3938、約 1.1MB）。
3. 等使用者把照片／文件放進 `教會資料\`，盤點素材並挑選適合上網站的內容（相簿、教會簡介、場地照）。
4. Phase 1.5：歷史週報 74 期匯入（2391–2465，2424 缺）。
5. Phase 1：補牧師團隊、信仰宣言、教會簡介、交通資訊與 2026.04.12 相簿。

## 風險／阻塞

- 本機 `node_modules` 於 2026-12-06 以 `npm ci` 重建（先前不存在，導致首次 `npm run build` 找不到 `astro`）；`dist` 可重建。換機或清掉後需再 `npm ci`。`scripts/publish-site.mjs` 只需 Node 與 `gh`。
- `publish-site.mjs` 會自動 commit＋push＋等待 Actions；部署失敗或逾時要自行到 Actions 頁確認。
- repo 是 GitHub Pages 使用者站（`t22319915-arch.github.io`），remote 名稱不可改。
- 2026-10-04 主日直播連結從缺、2424 期週報缺件（沿用舊紀錄）。
- 本站是 GitHub Pages（總量 1 GB、單檔 100 MB）且 repo 為公開：FB 原始照片與影片**不得進 Git**，只放精選壓縮後的相簿。
- 歷史照片與兒童肖像的使用同意原則尚未定案，會阻塞相簿上架（Phase D），不會阻塞 Phase A 驗證。
- 2026-11-08 直播影片 `Y7HNCo-B_I4`、2026-11-15 直播影片 `Gke-Zx76yOg` 原先禁止嵌入，2026-11-24 已在 YouTube 開啟，實測 `playableInEmbed=true`，風險解除。
- `afrokhl-alt` 已接受 collaborator 邀請（2026-11-10），CMS 登入正常。
- CMS 發布的作者是 `afrokhl-alt`、本機發布是 `t22319915-arch`，`git log` 會混用兩種作者，屬正常；不要為了一致而改寫歷史。
- 歷史資料取得只剩 Graph API 一條路（官方粉專匯出已不可用）；若 API 也不通，只能人工逐本相簿下載，約 30 本、可分次完成。
- 若貼文是先用個人帳號發布、再分享到粉專，不會出現在粉專 API，需人工補或放棄。
- `教會資料\`（素材收件匣）已 gitignore，**只存在 LAPTOP-IISERVR8，不會透過 Git 或 Synology 同步**；換電腦就看不到，重要素材要另外備份。
- 測試公告依 2026-11-24 指示保留置頂，不下架。
- CMS slug 已改用 `{{date | date('YYYY-MM-DD')}}`，尚未從 `/admin` 實測；下次 CMS 新增直播或週報時要確認檔名等於日期。
- `src/assets/logo-white.jpg` 未使用（4000×3938、約 1.1MB），待決定是否移除。

## 下一步

1. 更換高解析 Hero／OG（需素材，至少 1920 寬），並決定是否移除未使用的 `src/assets/logo-white.jpg`。
2. 使用者把照片／文件放進 `教會資料\`（一活動一資料夾、檔名帶日期）後盤點素材；或跑 FB 素材庫 Phase A（建 Meta app → Graph API Explorer 測 `me/accounts` 與 `/{page-id}/posts`）。
3. 歷史週報 74 期（2391–2465，2424 缺）匯入。

## 工作日誌

- 2026-10-27：健檢與完善計畫；發布 2508 期週報與 10-25 直播（`afe4111`）。
- 2026-10-28：ASUS clone 本 repo，改為本機正本；補 `PROGRESS.md`。
- 2026-11-06：評估 FB 歷史資料取得方式（比較 Apify 模式、盤點 GitHub 現成專案），決議改走 Meta Graph API；建立 FB 歷史素材庫計畫（三層架構、Phase A–E），掛入待辦第 1 項。本項由 `ai-agent-external-tools` 轉入。
- 2026-11-06：實測粉專匯出，確認三個入口（粉專設定／Business Suite／專業主控板）都導向個人帳號「下載你的資訊」，「粉絲專頁」分類僅含按讚與追蹤。Phase B 取消，改以 Graph API 為唯一管道；`sync_state` 確認為 `synced`。
- 2026-11-08：驗證新下載的 FB 匯出 zip（僅 `profile_information`，無貼文與照片），確認是本粉專；建立 `教會資料\` 素材收件匣並 gitignore，解壓匯出檔、產出 `粉專基本資料.md`；發布 `6a2b322`。
- 2026-11-10：開工後驗證 2509／2510 上架與 `5817edc` 重複檔清理，線上 PDF、週報頁、首頁直播都正常；查出 11-08 影片禁止嵌入；補記兩筆未入 PROGRESS 的提交，修正駕駛艙 head。
- 2026-11-10：診斷 CMS 登入問題，確認是 `afrokhl-alt` 無 repo 寫入權限；已邀為 collaborator，並在 `AGENTS.md` 明定「repo owner／commit 作者」與「CMS 登入帳號」分工。
- 2026-11-10：`afrokhl-alt` 接受邀請，CMS 登入成功；收工。
- 2026-11-17：上架 2511 期週報與 11-15 主日直播，取消 11-01、11-08 的「本週直播」標記。
- 2026-11-17：新增隱私權政策頁（`543871c`），Footer 加入連結。
- 2026-11-24：上架 2512 期週報與 11-22 主日直播（`f5eYcDAGv-0`），11-15 取消「本週直播」；`astro build` 通過（136 頁）、部署成功（`726c95f`、`afe13bd`）。同時修正文件：`node_modules` 風險已過時、`sync_state` 與 `check-drive` 的差異、駕駛艙 head 落後；收工。
- 2026-11-24：開啟 11-08／11-15 允許嵌入並實測 `playableInEmbed=true`；清理 4 筆舊直播的 `isCurrentWeek` 殘留。
- 2026-11-24：Phase 0（保留測試公告）——刪 2505 重複 draft、09-12 直播改名 09-13 並加轉向、下架 3 支失效直播、新增 404 頁、修正 CMS slug、新增 `preflight-check.mjs`（接進發布流程）。
- 2026-11-24：收工；文件與駕駛艙更新完成，鏡像與 Synology 同步確認 `SYNCED`。
- 2026-12-01：開工後上架 2513 期週報與 11-29 主日直播（`200e8dc`），部署成功；PROGRESS 同步更新，鏡像待收工重跑。
- 2026-12-06：在 AFRO 上架 2514 期週報與 12-06 主日直播（`393ce67`）。Dropbox PDF 以 `dl=1` 下載、確認 `%PDF`；`npm ci` 補回 `node_modules` 後建置 136 頁通過，部署成功；線上直播頁與 PDF 均 200。
