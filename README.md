# 夢境環（GitHub Pages 版）設定步驟

## 1. 註冊 GitHub
到 https://github.com 註冊帳號。帳號名稱之後會出現在網址裡，例如 `jikuai`。

## 2. 建立專案
1. 右上角「+」→「New repository」。
2. Repository name 填 `dream-ring`（可以自己取，但只用英文、數字和 -）。
3. 選 **Public**（免費帳號的 GitHub Pages 只能用公開專案）。
4. 按「Create repository」。

## 3. 上傳網站檔案
1. 在新專案頁面點「uploading an existing file」。
2. 把這個資料夾裡的所有檔案拖進去：
   `index.html`、`dreams.json`、`manifest.webmanifest`、`icon-192.png`、`icon-512.png`、`apple-touch-icon.png`
3. 按「Commit changes」。

## 4. 開啟 GitHub Pages
1. 專案頁面 →「Settings」→ 左邊「Pages」。
2. Source 選「Deploy from a branch」，Branch 選 `main`、資料夾選 `/ (root)`，按「Save」。
3. 等 1～2 分鐘，頁面上方會出現網址：`https://你的帳號.github.io/dream-ring/`

## 5. 建立存取權杖（讓主控台可以上傳影片）
1. 右上角頭像 →「Settings」→ 左邊最下面「Developer settings」。
2. 「Personal access tokens」→「Fine-grained tokens」→「Generate new token」。
3. 設定：
   - Token name：`dream-ring`
   - Expiration：選到展覽結束之後
   - Repository access：「Only select repositories」→ 選 `dream-ring`
   - Repository permissions → **Contents** 改成 **Read and write**
4. 按「Generate token」，把出現的那串字複製起來（只會出現一次）。

## 6. 在電腦打開主控台
1. 用 MacBook 打開 `https://你的帳號.github.io/dream-ring/#control`（網址最後要加 `#control`），加入書籤。
2. 帳號名稱和專案名稱通常會自動填好，貼上權杖，按「連結」。
3. 上傳夢境影片和背景音樂，調整順序與模糊設定。上傳後約 1～2 分鐘手機才會看到。

## 7. 手機（眼鏡）
1. iPhone 用 **Safari** 打開 `https://你的帳號.github.io/dream-ring/`（不要加 `#control`）。
2. 按「分享」→「加入主畫面」。
3. 之後從主畫面的「夢境環」圖示打開：畫面上沒有任何文字或按鈕。
4. 點一下畫面：開啟聲音和陀螺儀（第一次會跳出 iPhone 的「允許動作與方向」，按允許）。之後轉動手機就會繞著環看。

## 注意
- 專案是公開的：知道網址的人都看得到影片。展出前不想公開，可以等到要用再上傳。
- 每個檔案 30 MB 以內，建議 720p、H.264 的 MP4。
- 權杖只存在這台電腦的瀏覽器裡。不要在別人的電腦上連結；不用時按「中斷連結」。
- claude.ai 版裡上傳過的影片不會自動搬過來，要在這裡重新上傳。
