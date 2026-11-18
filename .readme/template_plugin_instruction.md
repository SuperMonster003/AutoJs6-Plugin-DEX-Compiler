{{ instruction_p_what }}

### {{ instruction_h3_start }}

{{ placeholder_instruction_start_steps }}

### {{ instruction_h3_features }}

{{ placeholder_instruction_features }}

### {{ instruction_h3_script }}

{{ instruction_p_script }}

```js
runtime.loadJar("./libs/jsoup.jar");
importClass(org.jsoup.Jsoup);

let document = Jsoup.parse("<p>AutoJs6</p>");
console.log(document.text());
```

{{ instruction_p_script_classpath }}

```js
runtime.loadJarWithClasspath("./libs/program.jar", "./libs/compile-api-stubs.jar");
```

{{ placeholder_instruction_script_notes }}

### {{ instruction_h3_requirements }}

{{ placeholder_instruction_requirements }}

### {{ instruction_h3_faq }}

{{ placeholder_instruction_faq }}

{{ instruction_p_more }}
