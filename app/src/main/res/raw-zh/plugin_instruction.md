DEX Compiler 为 AutoJs6 编译脚本加载的 JAR: 在独立进程中使用较新的 D8 编译器, 把 JAR 中的 Java 类编译为 Android 可以加载的 DEX. 本插件没有界面, 也不增加新的脚本方法; 在开发者选项中选择本插件后, `runtime.loadJar()` 的编译即由本插件完成.

### 开始使用

1. 确认 AutoJs6 插件中心里本插件已启用.
2. 在 AutoJs6 中打开 "开发者选项": 位于设置页的 "开发者" 分类, 也可以长按 "关于应用与开发者" 页面的应用图标进入.
3. 点按 "Raw JAR 编译器 provider", 选择本插件对应的一项 (以 `io.github.supermonster003.autojs6.plugin.dexcompiler` 开头) 并确认.
4. 在脚本中照常调用 `runtime.loadJar()`, 示例见下文.

### 主要功能

- **较新的 D8**: 使用 D8 8.13.22 编译; 编译器随本插件更新, 不必为此升级 AutoJs6.
- **独立进程**: 编译在本插件自己的进程中运行, 编译出错不影响 AutoJs6 与其他脚本.
- **自动回退**: 本插件不可用, 编译失败或超时时, AutoJs6 对同一个 JAR 改用内置编译器重试一次; 主动停止脚本不会触发回退.
- **结果缓存**: 编译结果经 AutoJs6 校验后缓存, 再次加载相同的 JAR 时不再编译.

### 在脚本中使用

本插件不增加新的全局对象, 脚本写法与使用内置编译器时相同. 以 jsoup 为例, 加载 JAR 后导入其中的类:

```js
runtime.loadJar("./libs/jsoup.jar");
importClass(org.jsoup.Jsoup);

let document = Jsoup.parse("<p>AutoJs6</p>");
console.log(document.text());
```

JAR 编译时引用了不在其中的类 (例如某些 API 的存根) 时, 改用 `runtime.loadJarWithClasspath()` 传入编译期 classpath:

```js
runtime.loadJarWithClasspath("./libs/program.jar", "./libs/compile-api-stubs.jar");
```

- classpath 中的 JAR 只在编译时用于解析引用, 不会被加载; 运行时用到的类须已由 Android 系统或 AutoJs6 提供.
- `.aar` 与 `.dex` 文件, 以及 `runtime.loadJarWithR8()` 不经过本插件. 本插件只做 D8 编译, 不做 R8 的压缩与混淆.

### 运行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- AutoJs6 与本插件须使用相同的签名; 签名不同时, 选择列表中不会出现本插件.
- 本插件不需要存储与网络权限, 只读取 AutoJs6 交给它的 JAR.

### 常见问题

**安装后脚本行为没有变化的原因**

本插件默认不生效. 在开发者选项的 "Raw JAR 编译器 provider" 中选择本插件后, `runtime.loadJar()` 才会交给本插件编译.

**停用本插件的方法**

在 "Raw JAR 编译器 provider" 中选择 "内置 D8/dx (实验关闭; AAR 始终内置)" 并确认, 然后重启 AutoJs6. 无需卸载 AutoJs6 或清除数据.

**选择列表中没有本插件的原因**

列表只显示与 AutoJs6 签名相同, 且在插件中心已启用的插件. 请确认两者来自同一发布来源, 且本插件没有被关闭.

方法的完整说明见 [AutoJs6 文档 > 运行时 (Runtime)](https://supermonster003.github.io/AutoJs6-Documentation/#/runtime), 其他信息见 [项目主页](https://github.com/SuperMonster003/AutoJs6-Plugin-DEX-Compiler).
