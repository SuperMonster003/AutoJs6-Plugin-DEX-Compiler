DEX Compiler 為 AutoJs6 編譯腳本加載的 JAR: 在獨立進程中使用較新的 D8 編譯器, 把 JAR 中的 Java 類編譯為 Android 可以加載的 DEX. 本插件沒有界面, 也不增加新的腳本方法; 在開發者選項中選擇本插件後, `runtime.loadJar()` 的編譯即由本插件完成.

### 開始使用

1. 確認 AutoJs6 插件中心裏本插件已啟用.
2. 在 AutoJs6 中打開 "開發者選項": 位於設置頁的 "開發者" 分類, 也可以長按 "關於應用與開發者" 頁面的應用圖標進入.
3. 點按 "Raw JAR 編譯器 provider", 選擇本插件對應的一項 (以 `io.github.supermonster003.autojs6.plugin.dexcompiler` 開頭) 並確認.
4. 在腳本中照常調用 `runtime.loadJar()`, 示例見下文.

### 主要功能

- **較新的 D8**: 使用 D8 8.13.22 編譯; 編譯器隨本插件更新, 不必為此升級 AutoJs6.
- **獨立進程**: 編譯在本插件自己的進程中運行, 編譯出錯不影響 AutoJs6 與其他腳本.
- **自動回退**: 本插件不可用, 編譯失敗或超時時, AutoJs6 對同一個 JAR 改用內置編譯器重試一次; 主動停止腳本不會觸發回退.
- **結果緩存**: 編譯結果經 AutoJs6 校驗後緩存, 再次加載相同的 JAR 時不再編譯.

### 在腳本中使用

本插件不增加新的全局對象, 腳本寫法與使用內置編譯器時相同. 以 jsoup 為例, 加載 JAR 後導入其中的類:

```js
runtime.loadJar("./libs/jsoup.jar");
importClass(org.jsoup.Jsoup);

let document = Jsoup.parse("<p>AutoJs6</p>");
console.log(document.text());
```

JAR 編譯時引用了不在其中的類 (例如某些 API 的存根) 時, 改用 `runtime.loadJarWithClasspath()` 傳入編譯期 classpath:

```js
runtime.loadJarWithClasspath("./libs/program.jar", "./libs/compile-api-stubs.jar");
```

- classpath 中的 JAR 只在編譯時用於解析引用, 不會被加載; 運行時用到的類須已由 Android 系統或 AutoJs6 提供.
- `.aar` 與 `.dex` 文件, 以及 `runtime.loadJarWithR8()` 不經過本插件. 本插件只做 D8 編譯, 不做 R8 的壓縮與混淆.

### 運行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- AutoJs6 與本插件須使用相同的簽名; 簽名不同時, 選擇列表中不會出現本插件.
- 本插件不需要存儲與網絡權限, 只讀取 AutoJs6 交給它的 JAR.

### 常見問題

**安裝後腳本行為沒有變化的原因**

本插件默認不生效. 在開發者選項的 "Raw JAR 編譯器 provider" 中選擇本插件後, `runtime.loadJar()` 才會交給本插件編譯.

**停用本插件的方法**

在 "Raw JAR 編譯器 provider" 中選擇 "內置 D8/dx (實驗關閉; AAR 始終內置)" 並確認, 然後重啟 AutoJs6. 無需卸載 AutoJs6 或清除數據.

**選擇列表中沒有本插件的原因**

列表只顯示與 AutoJs6 簽名相同, 且在插件中心已啟用的插件. 請確認兩者來自同一發佈來源, 且本插件沒有被關閉.

方法的完整說明見 [AutoJs6 文檔 > 運行時 (Runtime)](https://supermonster003.github.io/AutoJs6-Documentation/#/runtime), 其他信息見 [項目主頁](https://github.com/SuperMonster003/AutoJs6-Plugin-DEX-Compiler).
