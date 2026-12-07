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
---

## A. Амьд үлдсэн мутантуудын ангилал

`results/pit-start.txt`-ийн дагуу **63 мутантаас 17 нь killed, 46 нь
survived**. Доорх хүснэгтэд мөр, PIT-ийн тайлбар, ангилал, арга хэмжээг
нэгтгэв. Ижил мөр, ижил шалтгаантай мутантуудыг нэг мөрөнд
нэгтгэсэн.

| Мөр | Мутаци (PIT-ийн тайлбар) | Ангилал | Арга хэмжээ |
|---|---|---|---|
| 20 | `changed conditional boundary` (`< 0`, `> 100`) | Тест дутуу | `0`, `100` хязгаарын тест нэмнэ |
| 23 | `changed conditional boundary` (`>= 90`) | Тест дутуу | `90`, `89.99` тест нэмнэ |
| 23 | `removed conditional - replaced comparison check with true/false` | Тест дутуу | `95 → A`, `85 → B` яг утгаар шалгана |
| 23 | `replaced return value with ""` | Тест дутуу | `95`-ийн хариуг `"A"` гэж шалгана |
| 24 | `changed conditional boundary` (`>= 80`) | Тест дутуу | `80`, `79.99` тест нэмнэ |
| 24 | `removed conditional - replaced comparison check with true/false` | Тест дутуу | `85 → B`, `75 → C` яг утгаар шалгана |
| 24 | `replaced return value with ""` | Тест дутуу | `85`-ийн хариуг `"B"` гэж шалгана |
| 25 | `changed conditional boundary` (`>= 70`) | Тест дутуу | `70`, `69.99` тест нэмнэ |
| 25 | `removed conditional - replaced comparison check with true/false` | Тест дутуу | `75 → C`, `65 → D` яг утгаар шалгана |
| 25 | `replaced return value with ""` | Тест дутуу | `75`-ийн хариуг `"C"` гэж шалгана |
| 26 | `changed conditional boundary` (`>= 60`) | Тест дутуу | `60`, `59.99` тест нэмнэ |
| 26 | `removed conditional - replaced comparison check with true/false` | Тест дутуу | `65 → D`, `30 → F` яг утгаар шалгана |
| 26 | `replaced return value with ""` | Тест дутуу | `65`-ийн хариуг `"D"` гэж шалгана |
| 27 | `replaced return value with ""` | Тест дутуу | `30`-ийн хариуг `"F"` гэж шалгана |
| 36 | `Changed switch default to be first case` | **Equivalent** | `default`-ыг эхэнд зөөхөд `A/B/C/D` салбаруудын зан төлөв ижил, `F` үед default ижил `break` хийнэ |
| 38 | `Replaced double addition with subtraction` (`B: +3`) | Тест дутуу | `gpa({85}) == 3.0` яг утгаар шалгана |
| 40 | `Replaced double addition with subtraction` (`D: +1`) | Тест дутуу | `gpa({65}) == 1.0` яг утгаар шалгана |
| 44 | `replaced double return with 0.0d` | Тест дутуу | `gpa`-ийн яг утгыг `assertEquals`-ээр шалгана |
| 48 | `changed conditional boundary` (`gpa < 0`, `gpa > 4`, `credits < 0`) | Тест дутуу | `gpa=0`, `gpa=4`, `credits=0` хязгаарын тест нэмнэ |
| 48 | `removed conditional - replaced comparison check with true` | Тест дутуу | Хүчинтэй `gpa=0` оролт тест нэмнэ |
| 51 | `removed conditional - replaced equality check with false/true` (`hasViolation`) | Тест дутуу | `hasViolation=true` ба `false` хоёуланг яг утгаар шалгана |
| 52 | `changed conditional boundary` (`gpa >= 3.8`, `credits >= 15`) | Тест дутуу | `3.8/15`, `3.8/14`, `3.79/15` тест нэмнэ |
| 52 | `removed conditional - replaced comparison check with true/false` | Тест дутуу | `gpa` ба `credits`-ийн аль нэг нь хангагдахгүй тохиолдлыг шалгана |
| 52 | `replaced int return with 0` | Тест дутуу | `3.8/15 → 100` яг утгаар шалгана |
| 53 | `changed conditional boundary` (`gpa >= 3.4`, `credits >= 12`) | Тест дутуу | `3.4/12`, `3.4/11`, `3.39/12` тест нэмнэ |
| 53 | `removed conditional - replaced comparison check with true/false` | Тест дутуу | `3.0/12`, `3.4/12` зэрэг хослолуудыг шалгана |
| 53 | `replaced int return with 0` | Тест дутуу | `3.4/12 → 70` яг утгаар шалгана |
| 54 | `changed conditional boundary` (`gpa >= 3.0`) | Тест дутуу | `3.0`, `2.99` тест нэмнэ |
| 54 | `removed conditional - replaced comparison check with true/false` | Тест дутуу | `2.99/15 → 0`, `3.0/0 → 50` тест нэмнэ |
| 54 | `replaced int return with 0` | Тест дутуу | `3.0/0 → 50` яг утгаар шалгана |

**Ангиллын үндэслэл:** Дээрх бүх мутант нь буцаах утга, харьцуулалтын
зааг эсвэл салааны нөхцөлийг өөрчилдөг тул бодит зан төлөвийг
өөрчилнө — иймээс «тест дутуу» гэж ангилав. Зөвхөн мөр 36-ын
`switch default`-ыг эхэнд зөөх мутант нь зан төлөвийг өөрчлөхгүй
(equivalent), учир нь `default` нь `A/B/C/D`-тэй хэзээ ч таарахгүй,
`F` үед ижил `break` хийнэ.

> Энэ хүснэгт нь эхний хэмжилтийн 46 survived мутантыг бүрэн
> хамарна; дараагийн B1/B2 алхмуудад эдгээрийг агнана.
