# 桜日語 · 新手至 N5 日語學習館（離線自然男女聲 + GitHub 自動打包 APK）

呢個專案已經配置好 **Capacitor + GitHub Actions**，並且直接內置 **12 段 AI 自然日語人聲 MP3（6 篇朗讀文章 × 男聲／女聲，合共僅約 2.7 MB）**，同時加入 Android 原生語音插件（`@capacitor-community/text-to-speech`），支援喺手機 100% 離線切換男女聲朗讀！

## 語音配置說明
- **6 篇中日對照朗讀文章**：100% 離線播放內置自然 AI 女聲／男聲（`www/audio/a1_female.mp3` ～ `a6_male.mp3`），支援即時切換男女聲、語速調整（0.65x / 0.85x / 1.0x）、全文跟讀高亮、單句點擊發音與單句循環跟讀。
- **五十音、N5 單字、文法例句與測驗**：自動調用 Android 原生離線 TTS 並依你揀選嘅「女聲／男聲」切換日語語音（網頁瀏覽器預覽則自動使用 Web Speech API）。

## 3 步透過 GitHub 自動生成 APK

### 步驟 1：建立 GitHub Repository 並上載全部檔案
1. 登入 [GitHub](https://github.com/)，建立新 Repository（例如 `sakura-nihongo-n5`）。
2. 將解壓後資料夾內**所有檔案**（包括 `www/audio/` 同隱藏嘅 `.github/workflows/build-apk.yml`）推送到 `main` 分支：
   ```bash
   cd sakura-nihongo-n5-apk
   git init
   git branch -M main
   git add .
   git commit -m "Add Sakura Nihongo N5 App with offline natural male/female voices"
   git remote add origin https://github.com/你的用戶名/sakura-nihongo-n5.git
   git push -u origin main
   ```
   > **提示（如果用網頁拖曳上載）**：Mac 按 `Cmd + Shift + .`、Windows 剔選「顯示隱藏項目」，先會見到 `.github` 資料夾。

### 步驟 2：等待 GitHub Actions 自動編譯
上載後去 Repository 頂部 **Actions** 分頁，等 **Build Android APK** 跑完出現綠色勾號（約 2–4 分鐘）。

### 步驟 3：下載並安裝 APK
點入完成嘅 Workflow 紀錄，捲去最底 **Artifacts** 下載 `sakura-nihongo-n5-apk`，解壓後將 `app-debug.apk` 傳去 Android 手機安裝即可離線使用。
