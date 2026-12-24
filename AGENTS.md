## 網站發布（固定流程，必遵守）

完成任何內容更新（照片、公告、週報、頁面調整等）後，**一律直接發布、不需詢問使用者確認**：

```
node scripts/publish-site.mjs -m "本次更新簡短說明"
```

- 腳本會自動：對齊 GitHub 最新版 → commit → push `main` → 等待 GitHub Actions 部署完成並回報結果
- `.git` 遺失或損壞時腳本會自動重建（Synology 同步環境曾發生多次，本機檔案不受影響）
- 唯一例外：使用者明確說「先不要發布／只改本機」時才不發布
- 發布完成後回報：commit、Actions 結果、網站網址（https://t22319915-arch.github.io/）

## 帳號與並行編輯（CMS＋本機）

本站有兩個 GitHub 身分，用途不同，**不要混用**：

| 身分 | 用途 |
|---|---|
| `t22319915-arch` | repo owner、Git commit 作者（本機指令與 `publish-site.mjs`）、`gh` CLI。Pages 網址由此帳號決定，不可改。 |
| `afrokhl-alt` | 人員瀏覽器登入的個人帳號，已加為 repo collaborator（write），用於 `/admin` Decap CMS。 |

- CMS 發布＝以 `afrokhl-alt` 身分直接 commit 到 `main`；本機發布＝`t22319915-arch`。作者不同是正常現象，不要改寫歷史或嘗試統一。
- 動手前先 `git fetch`；若使用者正在 CMS 編輯同一個檔案，先請他儲存並離開再改。
- `publish-site.mjs` 已內建 fetch → commit → `pull --rebase` → push；rebase 衝突就停止回報，**不 force push**。
- 不在 CMS 與本機同時修改同一個檔案；也不要直接在 GitHub 網頁改檔案，避免三方衝突。
- 新帳號要使用 CMS 時，先由 repo admin 邀為 collaborator 並接受邀請，否則會出現 `Your GitHub user account does not have access to this repo.`

## 每週主日講台／週報自動排程（Muse 雲端）

- **現行主路線（2026-12-24 決議）**：Muse（毛毛）每週日下午約 15:00 雲端排程讀取 Church+「主日講台」，核對直播影片與週報 PDF 後，先在副聊天室「規劃上傳當週直播與週報」送預覽；**使用者同意後**才用教會網站 CMS 上傳直播與週報，等待部署並驗證線上結果。
- 雲端 CMS 登入身分為 `t22319915-arch` 的 Google 帳號，與人員 CMS 帳號 `afrokhl-alt` 不同；兩者 commit 作者不同屬正常，不要改寫歷史或嘗試統一。
- 這條路線是「先預覽、同意後發布」，與本機 `publish-site.mjs`「內容更新直接發布」不同；兩條規則各自適用，互不取代。
- **同一週不可同時跑 Muse 排程與桌電 Telegram 自動上架**，避免重複上傳。桌電 Telegram 計畫保留為**備案、暫緩實作**（計畫在 notes：`projects\教會網站_台中北屯貴格會\主日講台自動上架計畫-2026-12-24.md`），除非使用者另行指示，不啟動。
- 交接文件：`HANDOVER.md` 放在本機專案根目錄供 Muse／本機使用；**不進公開的網站 repo**（已用本機 `.git/info/exclude` 排除）。跨電腦同步副本放 notes 私有 repo `projects/教會網站_台中北屯貴格會/HANDOVER.md`，由 OpenCode 收工時複製更新。
- Muse 每週更新 `HANDOVER.md` 後，OpenCode 收工時同步 notes 副本；若 Muse 因登入失效、資料缺漏或驗證失敗停下，不改用猜測內容、不 force push、不改寫歷史。
- 已知資料落差（預覽時由使用者確認）：2026-12-20 Church+ 影片連結為 `lVhY0mU9J6c`、網站現有為 `FNdK_L_zvic`；Church+ 的 12-20／12-13 聖經章節欄空白。自動排程不得自行替換連結或編造經文。

## 素材與資料夾約定

- `教會資料\`：原始素材收件匣（粉專匯出、照片、文件），已列入 `.gitignore`，不進 Git、不發布。
- 子資料夾：`01_粉專匯出\`、`02_照片\`、`03_文件\`、`04_待分類\`；規則見 `教會資料\README.md`。
- 上網站時只複製挑選並壓縮後的檔案到 `public/uploads/`（或 `src/assets/`），原始大圖留在原地。
- 此資料夾不參與 Git／Synology 同步，只存在目前這台電腦，重要素材需另行備份。

## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
