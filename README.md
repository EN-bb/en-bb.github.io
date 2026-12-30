# 家裡 KTV

給 iPad 用的點歌程式。影片用 YouTube 官方播放器播，不下載，廣告會照常出現。

## 只有 iPad：放到 GitHub（建議）

不能直接點檔案打開，YouTube 會不讓播，要有一個網址。GitHub 可以免費給你一個，之後不用開電腦。

1. 把 `index.html` 存到 iPad 的「檔案」，檔名不要改。
2. 用 Safari 到 `github.com` 註冊或登入。
3. 按右上角的「+」→ New repository。名稱填 `你的帳號.github.io`，選 Public，打開 Add README，按 Create repository。
4. 按 Add file → Upload files → choose your files，選 `index.html`，再按 Commit changes。
5. 按 Settings → Pages，Source 選 Deploy from a branch，Branch 選 main，按 Save。
6. 等最多 10 分鐘，用 Safari 打開 `https://你的帳號.github.io`。
7. 按分享 →「加入主畫面」，以後就像 App 一樣點開。

放上去的程式是公開的，知道網址的人都能打開。裡面沒有你的個人資料，金鑰、收藏和已點清單都只存在你的 iPad 上。

金鑰申請好之後，在 Google 後台把它限制成只能從 `https://你的帳號.github.io/*` 使用。

## 有 Mac：從電腦開網址

1. 在 Mac 上建一個新資料夾，例如「文件」裡的 `ktv`，只放 `index.html`。
2. 打開「終端機」，貼上這行再按 Enter：

   ```
   cd ~/Documents/ktv && python3 -m http.server 8000
   ```

   如果 Mac 問要不要安裝開發者工具，按安裝，裝好再貼一次。
3. 在 Mac 上用瀏覽器打開 `http://localhost:8000`，先確認看得到畫面。
4. 查 Mac 的網路位址：系統設定 → Wi-Fi → 目前的網路 → 詳細資訊 → IP 位址，例如 `192.168.1.20`。
5. iPad 連同一個 Wi-Fi，用 Safari 打開 `http://192.168.1.20:8000`，數字換成你自己的。

唱歌的時候，終端機要開著。同一個 Wi-Fi 上的人也能打開這個網址，唱完按 Control + C 關掉。

## 先試播，不用金鑰

1. 在 YouTube 複製一支影片的連結。
2. 貼到搜尋框，按「搜尋」，再按「點歌」。
3. 按「投到電視」，再從 iPad 右上角往下滑，點「螢幕鏡像輸出」，選你的電視。

## 打開搜尋

1. 到 `console.cloud.google.com` 建立一個專案。
2. 搜尋並啟用「YouTube Data API v3」。
3. 到「憑證」建立一把 API 金鑰，並把它限制成只能用 YouTube Data API v3。
4. 在程式裡按「設定」，貼上金鑰。

金鑰只存在你用的那台 iPad 上。YouTube 預設每天可以搜尋 100 次。找一首歌的伴奏版也算一次，同樣的搜尋一天內重複不算。

## 目前的限制

- 投電視是鏡像，電視和 iPad 會看到一樣的畫面。電視播影片、iPad 同時點歌，要包成 App 才做得到。
- 有些影片的主人不開放在別的地方播，程式會自動跳下一首。
- 伴奏版是用歌名比對找的，偶爾會找錯。
- 不能升降 key，YouTube 播放器沒有這個功能。
