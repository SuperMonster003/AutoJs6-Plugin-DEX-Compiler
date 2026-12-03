DEX Compiler 為 AutoJs6 編譯指令碼載入的 JAR: 在獨立行程中使用較新的 D8 編譯器, 把 JAR 中的 Java 類別編譯為 Android 可以載入的 DEX. 本外掛沒有介面, 也不增加新的指令碼方法; 在開發者選項中選擇本外掛後, `runtime.loadJar()` 的編譯即由本外掛完成.

### 開始使用

1. 確認 AutoJs6 外掛中心裡本外掛已啟用.
2. 在 AutoJs6 中開啟 "開發者選項": 位於設定頁的 "開發者" 分類, 也可以長按 "關於應用與開發者" 頁面的應用程式圖示進入.
3. 點按 "Raw JAR 編譯器 provider", 選擇本外掛對應的一項 (以 `io.github.supermonster003.autojs6.plugin.dexcompiler` 開頭) 並確認.
4. 在指令碼中照常呼叫 `runtime.loadJar()`, 範例見下文.

### 主要功能

- **較新的 D8**: 使用 D8 8.13.22 編譯; 編譯器隨本外掛更新, 不必為此升級 AutoJs6.
- **獨立行程**: 編譯在本外掛自己的行程中執行, 編譯出錯不影響 AutoJs6 與其他指令碼.
- **自動退回**: 本外掛無法使用, 編譯失敗或逾時時, AutoJs6 對同一個 JAR 改用內建編譯器重試一次; 主動停止指令碼不會觸發退回.
- **結果快取**: 編譯結果經 AutoJs6 驗證後快取, 再次載入相同的 JAR 時不再編譯.

### 在指令碼中使用

本外掛不增加新的全域物件, 指令碼寫法與使用內建編譯器時相同. 以 jsoup 為例, 載入 JAR 後匯入其中的類別:

```js
runtime.loadJar("./libs/jsoup.jar");
importClass(org.jsoup.Jsoup);

let document = Jsoup.parse("<p>AutoJs6</p>");
console.log(document.text());
```

JAR 編譯時參照了不在其中的類別 (例如某些 API 的虛設常式) 時, 改用 `runtime.loadJarWithClasspath()` 傳入編譯期 classpath:

```js
runtime.loadJarWithClasspath("./libs/program.jar", "./libs/compile-api-stubs.jar");
```

- classpath 中的 JAR 只在編譯時用於解析參照, 不會被載入; 執行時用到的類別須已由 Android 系統或 AutoJs6 提供.
- `.aar` 與 `.dex` 檔案, 以及 `runtime.loadJarWithR8()` 不經過本外掛. 本外掛只做 D8 編譯, 不做 R8 的壓縮與混淆.

### 執行需求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- AutoJs6 與本外掛須使用相同的簽章; 簽章不同時, 選擇清單中不會出現本外掛.
- 本外掛不需要儲存空間與網路權限, 只讀取 AutoJs6 交給它的 JAR.

### 常見問題

**安裝後指令碼行為沒有變化的原因**

本外掛預設不生效. 在開發者選項的 "Raw JAR 編譯器 provider" 中選擇本外掛後, `runtime.loadJar()` 才會交給本外掛編譯.

**停用本外掛的方法**

在 "Raw JAR 編譯器 provider" 中選擇 "內建 D8/dx (實驗關閉; AAR 一律內建)" 並確認, 然後重新啟動 AutoJs6. 無需解除安裝 AutoJs6 或清除資料.

**選擇清單中沒有本外掛的原因**

清單只顯示與 AutoJs6 簽章相同, 且在外掛中心已啟用的外掛. 請確認兩者來自同一發布來源, 且本外掛沒有被關閉.

方法的完整說明見 [AutoJs6 文件 > 執行時 (Runtime)](https://supermonster003.github.io/AutoJs6-Documentation/#/runtime), 其他資訊見 [專案主頁](https://github.com/SuperMonster003/AutoJs6-Plugin-DEX-Compiler).
