DEX Compiler는 AutoJs6 스크립트가 불러오는 JAR를 컴파일합니다. 별도 프로세스에서 최신 D8 컴파일러를 사용해 JAR 안의 Java 클래스를 Android가 불러올 수 있는 DEX로 변환합니다. 화면이 없고 스크립트 메서드도 추가하지 않으며, 개발자 옵션에서 이 플러그인을 선택하면 `runtime.loadJar()`의 컴파일을 이 플러그인이 맡습니다.

### 시작하기

1. AutoJs6 플러그인 센터에서 이 플러그인이 활성화되어 있는지 확인합니다.
2. AutoJs6에서 "개발자 옵션"을 엽니다. 설정 화면의 "개발자" 분류에 있으며, "앱과 개발자에 대해" 화면의 앱 아이콘을 길게 눌러 열 수도 있습니다.
3. "Raw JAR 컴파일러 provider"를 탭하고 이 플러그인의 항목 (`io.github.supermonster003.autojs6.plugin.dexcompiler`로 시작) 을 선택한 뒤 확인합니다.
4. 스크립트에서 평소처럼 `runtime.loadJar()`를 호출합니다. 예시는 아래를 참고하십시오.

### 주요 기능

- **최신 D8**: D8 8.13.22로 컴파일합니다. 컴파일러는 이 플러그인과 함께 업데이트되므로 이를 위해 AutoJs6를 업그레이드할 필요가 없습니다.
- **별도 프로세스**: 컴파일은 이 플러그인 자체 프로세스에서 실행되므로 컴파일 오류가 AutoJs6나 다른 스크립트에 영향을 주지 않습니다.
- **자동 대체**: 이 플러그인을 사용할 수 없거나 컴파일이 실패 또는 시간 초과되면 AutoJs6가 같은 JAR를 내장 컴파일러로 한 번 다시 시도합니다. 스크립트를 직접 중지한 경우에는 대체하지 않습니다.
- **결과 캐시**: 컴파일 결과는 AutoJs6가 검증한 뒤 캐시하므로 같은 JAR를 다시 불러올 때는 다시 컴파일하지 않습니다.

### 스크립트에서 사용하기

이 플러그인은 전역 객체를 추가하지 않으며, 스크립트 작성 방법은 내장 컴파일러를 쓸 때와 같습니다. jsoup을 예로 들어 JAR를 불러온 뒤 그 클래스를 가져옵니다:

```js
runtime.loadJar("./libs/jsoup.jar");
importClass(org.jsoup.Jsoup);

let document = Jsoup.parse("<p>AutoJs6</p>");
console.log(document.text());
```

JAR가 컴파일 시 자신에게 없는 클래스 (예: 일부 API의 스텁) 를 참조하면 `runtime.loadJarWithClasspath()`로 컴파일 시 classpath를 전달합니다:

```js
runtime.loadJarWithClasspath("./libs/program.jar", "./libs/compile-api-stubs.jar");
```

- classpath의 JAR는 컴파일 중 참조를 해석하는 데만 쓰이며 불러오지 않습니다. 실행 시 사용하는 클래스는 Android 또는 AutoJs6가 이미 제공해야 합니다.
- `.aar`, `.dex` 파일과 `runtime.loadJarWithR8()`는 이 플러그인을 거치지 않습니다. 이 플러그인은 D8 컴파일만 하며 R8처럼 축소나 난독화를 하지 않습니다.

### 요구 사항

- Android 7.0 이상, AutoJs6 6.8.0 이상.
- AutoJs6와 이 플러그인은 서명이 같아야 합니다. 서명이 다르면 선택 목록에 이 플러그인이 표시되지 않습니다.
- 이 플러그인은 저장소와 네트워크 권한이 필요 없으며 AutoJs6가 넘겨준 JAR만 읽습니다.

### 자주 묻는 질문

**설치 후에도 스크립트 동작이 달라지지 않는 이유**

이 플러그인은 기본적으로 적용되지 않습니다. 개발자 옵션의 "Raw JAR 컴파일러 provider"에서 이 플러그인을 선택해야 `runtime.loadJar()`의 컴파일이 이 플러그인으로 넘어갑니다.

**이 플러그인을 끄는 방법**

"Raw JAR 컴파일러 provider"에서 "내장 D8/dx (실험 꺼짐; AAR는 항상 내장)"을 선택하고 확인한 뒤 AutoJs6를 다시 시작합니다. AutoJs6를 제거하거나 데이터를 지울 필요는 없습니다.

**선택 목록에 이 플러그인이 없는 이유**

목록에는 AutoJs6와 서명이 같고 플러그인 센터에서 활성화된 플러그인만 표시됩니다. 두 앱이 같은 배포처에서 왔는지, 이 플러그인이 꺼져 있지 않은지 확인하십시오.

메서드의 전체 설명은 [AutoJs6 문서 > 런타임 (Runtime)](https://supermonster003.github.io/AutoJs6-Documentation/#/runtime)을, 그 밖의 정보는 [프로젝트 페이지](https://github.com/SuperMonster003/AutoJs6-Plugin-DEX-Compiler)를 참고하십시오.
