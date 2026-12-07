# Лаборатори №11 — Mutation testing: PIT-ээр тестийн чанараа хэмжих

**Оюутан:** Т. Амармэнд  
**Оюутны код:** B232270036  
**Хичээл:** F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест (2026)  
**Репозитор:** https://github.com/Nonsense727/lab11-pit

---

## 0. Ажлын орчин

```
$ export JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home
$ export PATH="$JAVA_HOME/bin:$PATH"

$ java -version
openjdk version "21.0.12.1" 2026-08-18
OpenJDK Runtime Environment Homebrew (build 21.0.12.1)
OpenJDK 64-Bit Server VM Homebrew (build 21.0.12.1, mixed mode, sharing)

$ mvn -version
Apache Maven 3.10.0 (c43a36b8d67be7e0805a411bc0898af1a51f5472)
Maven home: /opt/homebrew/Cellar/maven/3.10.0/libexec
Java version: 21.0.12.1, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk@21/21.0.12.1/libexec/openjdk.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8, time zone: Asia/Ulaanbaatar
OS name: "mac os x", version: "27.2.1", arch: "aarch64", family: "mac"
```

`pom.xml` нь `maven.compiler.release=17`, JaCoCo 0.8.12, PIT 1.16.1
(`STRONGER` mutators, JUnit 5 plugin)-тай. Бүх `mvn` команд дээр дээрх
`JAVA_HOME`-ыг экспортолсон.

---

## 1. Эхний хэмжилт: JaCoCo vs PIT

`mvn clean verify 2>&1 | tee results/mvn-verify-start.txt`:

```
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

JaCoCo (`results/jacoco-start.csv`):

| Class | Line | Branch |
|---|---|---|
| `ScholarshipCalculator` | **25 / 25 (100%)** | **38 / 41** |

![JaCoCo эхний хэмжилт](images/jacoco-start.png)

`mvn test-compile org.pitest:pitest-maven:mutationCoverage 2>&1 | tee results/pit-start.txt`:

```
>> Line Coverage (for mutated classes only): 25/25 (100%)
>> Generated 63 mutations Killed 17 (27%)
>> Mutations with no coverage 0. Test strength 27%
```

![PIT эхний хэмжилт](images/pit-start.png)

**Ажиглалт:** Line coverage 100% байгаа нь бүх мөр ажилласан гэсэн үг
боловч тестийн assertion-ууд сул тул мутацуудын зөвхөн 27% нь баригдсан.
Өөрөөр хэлбэл хамралт нь «код ажиллуулсан»-ыг, mutation score нь
«үр дүнг зөв шалгасан»-ыг хэмждэг — хоёр өөр чанар юм.
