DEX Compiler compila los archivos JAR que cargan los scripts de AutoJs6: usa un compilador D8 más reciente en un proceso independiente para convertir las clases Java de un JAR en DEX que Android puede cargar. No tiene pantallas ni añade métodos de script; una vez seleccionado en las opciones del desarrollador, `runtime.loadJar()` le encarga la compilación.

### Primeros pasos

1. Compruebe que este plugin está activado en el Centro de plugins de AutoJs6.
2. Abra "Opciones del desarrollador" en AutoJs6: están en la categoría "Desarrollador" de la página de configuración, o mantenga pulsado el icono de la aplicación en la página "Sobre la aplicación y el desarrollador".
3. Toque "Provider del compilador de JAR sin procesar", elija la entrada de este plugin (que empieza por `io.github.supermonster003.autojs6.plugin.dexcompiler`) y confirme.
4. Llame a `runtime.loadJar()` en los scripts como de costumbre; vea los ejemplos más abajo.

### Funciones principales

- **D8 más reciente**: compila con D8 8.13.22; el compilador se actualiza con este plugin, sin necesidad de actualizar AutoJs6 para ello.
- **Proceso independiente**: la compilación se ejecuta en el proceso propio de este plugin, de modo que un error de compilación no afecta a AutoJs6 ni a otros scripts.
- **Respaldo automático**: si este plugin no está disponible, la compilación falla o se agota el tiempo, AutoJs6 reintenta una vez el mismo JAR con su compilador integrado; detener un script a propósito no activa el respaldo.
- **Caché de resultados**: AutoJs6 verifica y guarda en caché el resultado compilado, así que cargar de nuevo el mismo JAR no lo vuelve a compilar.

### Uso en scripts

Este plugin no añade objetos globales; los scripts se escriben igual que con el compilador integrado. Tomando jsoup como ejemplo, cargue el JAR e importe sus clases:

```js
runtime.loadJar("./libs/jsoup.jar");
importClass(org.jsoup.Jsoup);

let document = Jsoup.parse("<p>AutoJs6</p>");
console.log(document.text());
```

Si el JAR hace referencia en la compilación a clases que no contiene (por ejemplo, stubs de alguna API), use `runtime.loadJarWithClasspath()` para pasar un classpath de compilación:

```js
runtime.loadJarWithClasspath("./libs/program.jar", "./libs/compile-api-stubs.jar");
```

- Los JAR del classpath solo sirven para resolver referencias durante la compilación y no se cargan; las clases que se usan en tiempo de ejecución deben estar ya disponibles en Android o en AutoJs6.
- Los archivos `.aar` y `.dex`, así como `runtime.loadJarWithR8()`, no pasan por este plugin. Solo compila con D8 y no reduce ni ofusca el código como R8.

### Requisitos

- Android 7.0 o posterior y AutoJs6 6.8.0 o posterior.
- AutoJs6 y este plugin deben tener la misma firma; de lo contrario, este plugin no aparece en la lista de selección.
- Este plugin no necesita permisos de almacenamiento ni de red y solo lee el JAR que AutoJs6 le entrega.

### Preguntas frecuentes

**Motivos por los que los scripts se comportan igual tras la instalación**

Este plugin no tiene efecto por defecto. `runtime.loadJar()` solo le encarga la compilación después de seleccionarlo en "Provider del compilador de JAR sin procesar" de las opciones del desarrollador.

**Desactivación de este plugin**

Elija "D8/dx integrado (experimento desactivado; AAR siempre integrado)" en "Provider del compilador de JAR sin procesar", confirme y reinicie AutoJs6. No hace falta desinstalar AutoJs6 ni borrar sus datos.

**Motivos por los que este plugin no aparece en la lista de selección**

La lista solo muestra los plugins que tienen la misma firma que AutoJs6 y están activados en el Centro de plugins. Compruebe que ambos proceden de la misma fuente de publicación y que este plugin no está desactivado.

Consulte [Documentación de AutoJs6 > Runtime](https://supermonster003.github.io/AutoJs6-Documentation/#/runtime) para la descripción completa de los métodos y la [página del proyecto](https://github.com/SuperMonster003/AutoJs6-Plugin-DEX-Compiler) para más información.
