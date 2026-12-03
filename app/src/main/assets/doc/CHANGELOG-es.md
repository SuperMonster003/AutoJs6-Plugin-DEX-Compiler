******

### Historial de versiones

******

# v1.1.5

###### 2026/12/03

* `Mejora` Se reescribieron las instrucciones del Centro de plugins en cinco partes: primeros pasos, funciones principales, uso en scripts, requisitos y preguntas frecuentes
* `Mejora` Se reemplazaron los enlaces a autojs6.com por sus direcciones en GitHub (el dominio caduca en marzo de 2027)

# v1.1.4

###### 2026/11/18

* `Mejora` Icono del plugin rediseñado como una figura de un solo color sobre fondo transparente, bien visible en los temas claro y oscuro

# v1.1.3

###### 2026/11/04

* `Mejora` Los iconos de información de la aplicación de Android comparten las imágenes y los fondos claros y oscuros de Icon Studio, conservando las imágenes transparentes del centro de plugins y las opciones del lanzador

# v1.1.2

###### 2026/09/19

* `Corrección` Resuelve android.jar de la matriz de pruebas D8 mediante AGP y retrasa la lectura del boot classpath hasta la ejecución, evitando fallos de compilación al crear tareas Test antes de tiempo
* `Corrección` Advertencias de lectura de SDK XML v4 con AGP 9.1 y comprobaciones de alineación nativa de APK activadas por error al ensamblar pruebas unitarias JVM, mediante los plugins de compilación compartidos 1.8.3
* `Mejora` compileSdk y targetSdk suben a 37 (Android 17); el comportamiento del plugin no depende del nuevo objetivo

# v1.1.1

###### 2026/09/13

* `Corrección` Mantener la fecha de versión del complemento en inglés sin depender del idioma del equipo de compilación
* `Mejora` Recursos traducidos coherentes, activación explícita del complemento y validación de los paquetes de publicación

# v1.1.0

###### 2026/09/11

* `Aviso` `runtime.loadJarWithClasspath()` requiere un build emparejado de AutoJs6 5274 o posterior; `runtime.loadJar()` sigue siendo compatible con el build 5270 o posterior
* `Función` Añade classpath ordenado de tiempo de compilación V1.1: un JAR de programa puede hacer referencia a JAR de API externos, mientras que las entradas de classpath solo se usan para compilar y no se incluyen en el DEX ni se cargan automáticamente
* `Corrección` Acepta comentarios de archivo ZIP/JAR estándar y acotados cuando la longitud declarada termina exactamente en el límite del archivo, y sigue rechazando registros EOCD ambiguos, longitudes incoherentes y datos finales
* `Corrección` Conserva el motor D8 integrado y sus proveedores de servicio en las compilaciones Release minificadas para que los APK de producción puedan compilar entradas JAR
* `Mejora` Proporciona diagnósticos D8 info/warning/error acotados y sin datos sensibles, con metadatos disponibles de origen, archive entry y posición, para facilitar la investigación de fallos de compilación del plugin
* `Mejora` Limita la compilación paralela interna de D8 a dos hilos de trabajo para reducir el pico de memoria al compilar en frío JAR grandes, sin cambiar la salida ni la semántica de caché
* `Mejora` La verificación de compilación rechaza dependencias nativas accidentales y genera un informe JSON
* `Dependencia` Actualiza la biblioteca Google R8 incluida a la versión 8.13.22 (que proporciona el compilador D8)

# v1.0.0

###### 2026/08/08

* `Aviso` Primera versión estable. Inactiva por defecto tras la instalación; debe habilitarse manualmente en las opciones de desarrollador de AutoJs6, ver la sección "Instalación y uso" del README
* `Función` Actúa como plugin externo de compilación DEX para AutoJs6: cuando un script carga un JAR con `runtime.loadJar()`, este plugin puede realizar la compilación de JAR a DEX en lugar del compilador integrado
* `Función` La compilación se ejecuta en un sandbox privado dentro del propio proceso del plugin, aislado de AutoJs6; si el plugin falla o no está disponible, AutoJs6 recurre a su compilador integrado como máximo una vez
* `Función` Valida estrictamente el tamaño, el SHA-256, la estructura ZIP, los nombres de entrada y el contenido de clases del JAR antes de compilar, rechazando entradas malformadas, sobredimensionadas o manipuladas
* `Función` Admite los modos de compilación DEBUG y RELEASE, salida multi-dex y minApi de 24 a 36; la salida es un ZIP `classes*.dex` numerado consecutivamente, reportado con su tamaño real y su SHA-256
* `Función` Compatible con dispositivos con Android 7.0 (API 24) o superior; API 26+ usa D8Command mientras que API 24/25 usan automáticamente una ruta de compatibilidad D8 CLI
* `Función` Se comunica solo con un AutoJs6 de firma idéntica (protegido por el permiso `org.autojs.permission.PLUGIN`) y no solicita permisos de red ni de almacenamiento
* `Función` Implementación JVM pura con un único APK universal que cubre todas las arquitecturas; incluye interfaz, README e instrucciones integradas en 10 idiomas
* `Dependencia` Incluye la biblioteca Google R8 8.13.17 (que proporciona el compilador D8)
