DEX Compiler compile les fichiers JAR chargés par les scripts AutoJs6: il utilise un compilateur D8 plus récent dans un processus séparé pour transformer les classes Java d'un JAR en DEX qu'Android peut charger. Il n'a pas d'écran et n'ajoute aucune méthode de script; une fois sélectionné dans les options du développeur, `runtime.loadJar()` lui confie la compilation.

### Prise en main

1. Vérifiez que ce plugin est activé dans le Centre des plugins d'AutoJs6.
2. Ouvrez "Les options du développeur" dans AutoJs6: elles se trouvent dans la catégorie "Développeur" de la page des réglages, ou appuyez longuement sur l'icône de l'application dans la page "A propos de l'application et du développeur".
3. Touchez "Provider du compilateur JAR brut", choisissez l'entrée de ce plugin (qui commence par `io.github.supermonster003.autojs6.plugin.dexcompiler`) et confirmez.
4. Appelez `runtime.loadJar()` dans les scripts comme d'habitude; voir les exemples ci-dessous.

### Fonctionnalités principales

- **D8 plus récent**: compilation avec D8 8.13.22; le compilateur est mis à jour avec ce plugin, sans mettre à jour AutoJs6 pour autant.
- **Processus séparé**: la compilation s'exécute dans le processus propre à ce plugin, si bien qu'une erreur de compilation n'affecte ni AutoJs6 ni les autres scripts.
- **Repli automatique**: si ce plugin est indisponible, si la compilation échoue ou expire, AutoJs6 réessaie une fois le même JAR avec son compilateur intégré; l'arrêt volontaire d'un script ne déclenche pas le repli.
- **Cache des résultats**: AutoJs6 vérifie puis met en cache le résultat compilé; charger de nouveau le même JAR ne le recompile pas.

### Utilisation dans les scripts

Ce plugin n'ajoute aucun objet global; les scripts s'écrivent comme avec le compilateur intégré. En prenant jsoup comme exemple, chargez le JAR puis importez ses classes:

```js
runtime.loadJar("./libs/jsoup.jar");
importClass(org.jsoup.Jsoup);

let document = Jsoup.parse("<p>AutoJs6</p>");
console.log(document.text());
```

Si le JAR fait référence, à la compilation, à des classes qu'il ne contient pas (par exemple des stubs d'API), utilisez `runtime.loadJarWithClasspath()` pour transmettre un classpath de compilation:

```js
runtime.loadJarWithClasspath("./libs/program.jar", "./libs/compile-api-stubs.jar");
```

- Les JAR du classpath servent seulement à résoudre les références pendant la compilation et ne sont pas chargés; les classes utilisées à l'exécution doivent déjà être fournies par Android ou AutoJs6.
- Les fichiers `.aar` et `.dex`, ainsi que `runtime.loadJarWithR8()`, ne passent pas par ce plugin. Il compile seulement avec D8 et ne réduit ni n'obfusque le code comme R8.

### Prérequis

- Android 7.0 ou version ultérieure et AutoJs6 6.8.0 ou version ultérieure.
- AutoJs6 et ce plugin doivent avoir la même signature; sinon ce plugin n'apparaît pas dans la liste de sélection.
- Ce plugin n'a besoin d'aucune autorisation de stockage ou de réseau et lit seulement le JAR qu'AutoJs6 lui transmet.

### Questions fréquentes

**Raisons pour lesquelles les scripts se comportent de la même façon après l'installation**

Ce plugin n'a aucun effet par défaut. `runtime.loadJar()` ne lui confie la compilation qu'après sa sélection dans "Provider du compilateur JAR brut" des options du développeur.

**Désactivation de ce plugin**

Choisissez "D8/dx intégré (expérimentation désactivée; AAR toujours intégré)" dans "Provider du compilateur JAR brut", confirmez, puis redémarrez AutoJs6. Il n'est pas nécessaire de désinstaller AutoJs6 ni d'effacer ses données.

**Raisons pour lesquelles ce plugin est absent de la liste de sélection**

La liste n'affiche que les plugins qui ont la même signature qu'AutoJs6 et qui sont activés dans le Centre des plugins. Vérifiez que les deux proviennent de la même source de publication et que ce plugin n'est pas désactivé.

Voir [Documentation AutoJs6 > Runtime](https://supermonster003.github.io/AutoJs6-Documentation/#/runtime) pour la description complète des méthodes, et la [page du projet](https://github.com/SuperMonster003/AutoJs6-Plugin-DEX-Compiler) pour plus d'informations.
