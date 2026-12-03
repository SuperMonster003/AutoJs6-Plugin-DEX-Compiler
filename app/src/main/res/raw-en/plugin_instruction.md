DEX Compiler compiles the JAR files that AutoJs6 scripts load: it uses a newer D8 compiler in a separate process to turn the Java classes in a JAR into DEX that Android can load. It has no screens and adds no script methods; once it is selected in the developer options, `runtime.loadJar()` hands the compilation to this plugin.

### Getting started

1. Make sure this plugin is enabled in the AutoJs6 Plugin Center.
2. Open "Developer options" in AutoJs6: it is in the "Developer" category of the settings page, or long-press the app icon on the "About app and developer" page.
3. Tap "Raw JAR compiler provider", choose the entry of this plugin (starting with `io.github.supermonster003.autojs6.plugin.dexcompiler`) and confirm.
4. Call `runtime.loadJar()` in scripts as usual; see the examples below.

### Main features

- **Newer D8**: compiles with D8 8.13.22; the compiler is updated with this plugin, without upgrading AutoJs6 for it.
- **Separate process**: compilation runs in this plugin's own process, so a compilation error does not affect AutoJs6 or other scripts.
- **Automatic fallback**: when this plugin is unavailable, the compilation fails or times out, AutoJs6 retries the same JAR once with its built-in compiler; stopping a script on purpose does not trigger the fallback.
- **Result cache**: AutoJs6 verifies and caches the compiled result, so loading the same JAR again does not compile it again.

### Using it in scripts

This plugin adds no global objects; scripts are written the same way as with the built-in compiler. Taking jsoup as an example, load the JAR and import its classes:

```js
runtime.loadJar("./libs/jsoup.jar");
importClass(org.jsoup.Jsoup);

let document = Jsoup.parse("<p>AutoJs6</p>");
console.log(document.text());
```

When the JAR refers to classes outside it at compile time (for example some API stubs), use `runtime.loadJarWithClasspath()` to pass a compile-time classpath:

```js
runtime.loadJarWithClasspath("./libs/program.jar", "./libs/compile-api-stubs.jar");
```

- The JARs on the classpath are only used to resolve references during compilation and are not loaded; classes needed at run time must already be provided by Android or AutoJs6.
- `.aar` and `.dex` files, and `runtime.loadJarWithR8()`, do not go through this plugin. It only compiles with D8 and does not shrink or obfuscate like R8.

### Requirements

- Android 7.0 or later and AutoJs6 6.8.0 or later.
- AutoJs6 and this plugin must have the same signature; otherwise this plugin does not appear in the selection list.
- This plugin needs no storage or network permission and only reads the JAR that AutoJs6 hands to it.

### FAQ

**Why scripts behave the same after installation**

This plugin has no effect by default. `runtime.loadJar()` hands the compilation to it only after it is selected under "Raw JAR compiler provider" in the developer options.

**Turning this plugin off**

Choose "Built-in D8/dx (experiment off; AAR always built-in)" under "Raw JAR compiler provider", confirm, and restart AutoJs6. There is no need to uninstall AutoJs6 or clear its data.

**Why this plugin is missing from the selection list**

The list only shows plugins that have the same signature as AutoJs6 and are enabled in the Plugin Center. Make sure both come from the same release source and that this plugin is not turned off.

See [AutoJs6 documentation > Runtime](https://supermonster003.github.io/AutoJs6-Documentation/#/runtime) for the full description of the methods, and the [project homepage](https://github.com/SuperMonster003/AutoJs6-Plugin-DEX-Compiler) for more information.
