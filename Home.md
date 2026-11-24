# Leica M Darkroom

An offline photo editor and RAW developer for Android, inspired by the colors of the Leica M9. · 以 Leica M9 色彩為靈感的 Android 離線暗房。 · Leica M9の色合いをヒントにした、Android用のオフライン暗室アプリ。

[English](#english) · [繁體中文](#繁體中文) · [日本語](#日本語)

**[Download v1.3.4 APK (ARM64)](https://github.com/marvinsir/leica-m-darkroom/releases/download/v1.3.4/Leica-M-Darkroom-1.3.4-arm64.apk)**  
[Release notes](https://github.com/marvinsir/leica-m-darkroom/releases/tag/v1.3.4) · [Source ZIP](https://github.com/marvinsir/leica-m-darkroom/releases/download/v1.3.4/Leica-M-Darkroom-1.3.4-source.zip) · [All releases](https://github.com/marvinsir/leica-m-darkroom/releases)

## English

### Install or update

- Requires **Android 10 or later on ARM64**. Download the APK from GitHub and open it with your phone’s file manager.
- **Updating from v1.3.3.** The published v1.3.4 APK uses a different signing certificate. If you want to keep working on existing projects, keep the old installation until you have an APK signed with the original key. If you choose a fresh install, first export the finished photos you want to keep and save copies of your custom LUT files. Uninstalling erases the app’s edit history, settings, and locally imported LUTs.

### Edit your first photo

1. Tap **Import** and select a RAW, JPEG, or PNG file. RAW decoding was checked with DNG, ARW, NEF, CR2, CR3, RAF, RW2, and ORF samples. Compatibility varies by camera model and compression.
2. Try **M9 Fast, High, or Full** for M9-inspired color, **MONOPAN** for black and white, or **LUT** for a color preset. The app processes photos on your phone, offline.
3. Open **Advanced** for free, 1:1, 4:5, or 16:9 cropping, exposure, contrast, shadows, highlights, color, and detail adjustments. Tap **Original** to compare, or reopen a project later from **History** while its original file is still accessible.
4. Tap **Save copy** to export to `Pictures/Leica M Darkroom`. Standard exports are capped at 16 MP with a maximum long edge of 8192 px. Film & Mono supports export at source resolution, subject to cropping and device memory.

### Work with LUTs

- **LUT → Built-in LUTs** gives you M9 Daylight and eight DAEDAL Film & Mono presets. The same preset is used for preview and export. The app handles the color conversion for the built-in DAEDAL presets.
- **LUT → Load .cube** accepts 3D LUTs with a grid size of 2–65 and a file size of up to 16 MiB. Unzip the pack first and choose a LUT intended for sRGB photos. LUTs designed for a camera’s Log profile expect a different input.

### Troubleshooting

- **`INSTALL_FAILED_UPDATE_INCOMPATIBLE`.** Check the signing note above before removing the installed app.
- **`Unable to open file` from a phone shell.** Install from the file manager, or have the shell copy the APK to `/data/local/tmp/` before running `pm install`.
- **RAW won’t open or a full-size export runs out of memory.** Try a standard JPEG to isolate the RAW issue, or try a smaller image for export. If you report a bug, include the phone, Android version, camera or file format, and exact error.

## 繁體中文

### 安裝與升級

- 支援 **Android 10 以上的 ARM64 手機**。從 GitHub 下載 APK，再用手機的檔案管理員開啟。
- **從 v1.3.3 升級。** 公開版 v1.3.4 APK 使用不同的簽署憑證。仍需編輯舊專案時，請保留原本的安裝，等你取得以原金鑰簽署的 APK。若選擇重新安裝，請先匯出要保留的成品，並另存自訂 LUT 原檔。卸載會清除 App 內的歷史圖庫、設定與已匯入的 LUT。

### 開始修第一張照片

1. 點 **匯入**，開啟 RAW、JPEG 或 PNG。RAW 解碼已用 DNG、ARW、NEF、CR2、CR3、RAF、RW2 和 ORF 樣本驗證，實際相容性依相機機型與壓縮方式而異。
2. 用 **M9 快速、高畫質或完整** 試日常光線下的色彩，以 **MONOPAN** 處理黑白，或在 **LUT** 選用色表。影像處理可在手機上離線完成。
3. 從 **進階** 裁切照片並微調曝光、對比、亮部、陰影、色彩或細節。裁切支援自由比例、1:1、4:5 和 16:9。點 **原圖** 比對效果。原始照片仍可存取時，可從 **歷史圖庫** 開啟專案繼續修圖。
4. 點 **儲存副本**，成品會寫入 `Pictures/Leica M Darkroom`。一般匯出上限為 1,600 萬像素、長邊 8192 像素。Film & Mono 支援依來源解析度匯出，實際尺寸取決於裁切與手機記憶體。

### 使用 LUT

- **LUT → 內建色表** 提供 M9 日光色表和八款 DAEDAL Film & Mono。預覽和匯出會使用同一款色表，內建 DAEDAL 色表所需的色彩轉換由 App 處理。
- **LUT → 載入 .cube** 支援格點尺寸 2–65、檔案大小上限 16 MiB 的 3D LUT。先解壓 ZIP，再選擇適用於 sRGB 照片的色表。相機 Log 色表有不同的輸入色彩要求。

### 常見問題

- **`INSTALL_FAILED_UPDATE_INCOMPATIBLE`** 表示簽章不相容。請先看上方升級說明，再決定是否移除舊版。
- 手機終端顯示 **`Unable to open file`** 時，可改用檔案管理員安裝，或先將 APK 複製到 `/data/local/tmp/`，再執行 `pm install`。
- RAW 開不開，可先用 JPEG 確認一般照片能否開啟。原解析度匯出遇到記憶體問題時，可試較小的照片。回報時請附手機、Android 版本、相機或檔案格式以及完整錯誤訊息。

## 日本語

### インストールと更新

- **Android 10以降のARM64端末**に対応。GitHubからAPKをダウンロードし、端末のファイル管理アプリで開きます。
- **v1.3.3からの移行。** 公開版v1.3.4のAPKは署名証明書が異なります。既存のプロジェクトを残したい場合は、以前の鍵で署名したAPKが用意できるまで旧版を残してください。入れ直す場合は、残したい写真を書き出し、自分で読み込んだLUTの元ファイルも別途保存してください。アンインストールすると、アプリ内の編集履歴・設定・読み込んだLUTが消去されます。

### 写真を一枚仕上げる

1. **読み込む**からRAW、JPEG、PNGを開きます。RAWはDNG、ARW、NEF、CR2、CR3、RAF、RW2、ORFのサンプルでデコードを確認しています。対応状況は機種や圧縮方式によって異なります。
2. M9の色合いは**高速・高画質・フル**、モノクロは**MONOPAN**、色調を変えるなら**LUT**を選びます。処理は端末内で行うため、オフラインでも使えます。
3. **詳細設定**で切り抜き、露出、コントラスト、ハイライト、シャドウ、色や質感を調整します。切り抜きは自由比率、1:1、4:5、16:9に対応。**元画像**で仕上がりを見比べられます。元画像にアクセスできる間は、**編集履歴**から作業を再開できます。
4. **コピーを保存**で `Pictures/Leica M Darkroom` に書き出します。通常は最大1,600万画素かつ長辺8192ピクセル。Film & Monoでは元の解像度での書き出しに対応し、実際のサイズは切り抜きと端末メモリに左右されます。

### LUTを使う

- **LUT → 内蔵LUT** でM9デイライトとDAEDAL Film & Monoの8種類を選べます。プレビューと書き出しに同じLUTが使われます。内蔵DAEDAL LUTに必要な色変換はアプリが行います。
- **LUT → .cube を読み込む** で、グリッドサイズ2～65、16 MiB以下の3D LUTを使えます。ZIPを展開し、sRGBの写真向けのファイルを選びます。カメラのLog用LUTは想定する入力色空間が異なります。

### トラブルシューティング

- **`INSTALL_FAILED_UPDATE_INCOMPATIBLE`** が出たら、旧版を削除する前に上の移行手順を確認してください。
- 端末のシェルで **`Unable to open file`** と表示された場合は、ファイル管理アプリからインストールするか、APKを `/data/local/tmp/` にコピーしてから `pm install` を実行します。
- RAWが開けない場合はJPEGで読み込みを試し、書き出しでメモリが不足する場合は小さめの画像でお試しください。不具合報告には端末、Androidのバージョン、カメラまたはファイル形式、エラー全文を添えてください。

## Film & Mono presets · 內建色表 · 内蔵LUT

| Color · 彩色 · カラー | Monochrome · 黑白 · モノクロ |
| --- | --- |
| Stock 250D, Stock 500T, Portrait 400, Reversal 100, Expired, Home Movie | Mono Silver, Mono Contrast |

- **DAEDAL Film & Mono** · The original eight presets and their CC0 1.0 notice are included with the app. [Project page](https://daedal.art/resources/film-and-mono-pack/) · [Original ZIP](https://github.com/luciansofronie/daedal-downloads/releases/download/packs-v1/DAEDAL_Film_and_Mono_Pack.zip) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
- **More LUTs to try** · [xMosaique 18-LUT ZIP](https://xmosaique.com/assets/luts/xmosaique-luts.zip) · [slay Cinematic LUTs](https://github.com/slaycamera/luts/tree/main/luts)
- **Feedback · 回報問題 · 不具合報告** · [GitHub Issues](https://github.com/marvinsir/leica-m-darkroom/issues)
