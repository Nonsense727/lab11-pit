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
| 36 | `Changed switch default to be first case` | Тест дутуу | `F` үед `default` салбар 0 нэмэх ёстойг `gpa({40}) == 0.0` тестээр шалгана |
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
зааг, салааны нөхцөл эсвэл `switch`-ийн `default` салбарыг өөрчилдөг
тул бодит зан төлөвийг өөрчилнө — иймээс бүгд «тест дутуу» гэж
ангилагдав. Мөр 36-ын мутант нь `default`-ыг эхэнд зөөхдөө эхний
`case "A"`-ийн биеийг `default`-д хуулдаг тул `F` үед 0 биш 4 нэмэгдэж,
`gpa({40})` нь 0.0 биш 4.0 болно. Эхний measurement-д яг ийм оролт
байгаагүй тул мутант амьд үлдсэн.

> Энэ хүснэгт нь эхний хэмжилтийн 46 survived мутантыг бүрэн
> хамарна; дараагийн B1/B2 алхмуудад эдгээрийг агнана.

---

## B1. Assertion-уудыг хүчтэй болгох

Эхний тестүүд `assertNotNull`, муж шалгах `assertTrue`, `assertTrue(gpa >= 0)`
зэрэг сул assertion ашигладаг байсан. B1-д өмнөх тестийн оролтуудыг яг
утгаар нь шалгаж, `gpa`-гийн `{85}`, `{65}` гэсэн нэгж оролтыг нэмэв:

- `letterGrade`: `95 → "A"`, `85 → "B"`, `75 → "C"`, `65 → "D"`, `30 → "F"`.
- `gpa`: `{95,85} → 3.5`, `{75,65} → 1.5`, `{40} → 0.0`, `{85} → 3.0`,
  `{65} → 1.0`.
- `scholarship`: `3.9/16 → 100`, `3.5/13 → 70`, `3.1/5 → 50`,
  `2.0/1 → 0`, `4.0/20/hasViolation → 0`.

`mvn test` — **6 тест бүгд PASS**. `mvn clean verify`-ийн JaCoCo
(`results/jacoco-B1.csv`) хэвээр **25/25 мөр, 38/41 салаа** байна: тестийн
тоо, хамралт өөрчлөгдөөгүй, зөвхөн assertion-ууд хүчтэй болсон.

`results/pit-B1.txt`:

```
>> Line Coverage (for mutated classes only): 25/25 (100%)
>> Generated 63 mutations Killed 45 (71%)
>> Mutations with no coverage 0. Test strength 71%
```

![PIT B1](images/pit-B1.png)

**17 → 45 killed (27% → 71%).** Амьд үлдсэн 18 мутант
(`results/pit-B1-survivors.txt`):

| Мөр | Тоо | Мутаци | Яагаад амьд үлдсэн |
|---|---|---|---|
| 20 | 2 | `changed conditional boundary` (`< 0`, `> 100`) | `0` ба `100` заагт тест байхгүй |
| 23 | 1 | `changed conditional boundary` (`>= 90`) | `90`, `89.99` заагт тест байхгүй |
| 24 | 1 | `changed conditional boundary` (`>= 80`) | `80`, `79.99` заагт тест байхгүй |
| 25 | 1 | `changed conditional boundary` (`>= 70`) | `70`, `69.99` заагт тест байхгүй |
| 26 | 1 | `changed conditional boundary` (`>= 60`) | `60`, `59.99` заагт тест байхгүй |
| 48 | 3 | boundary ×2, `ORDER_IF` ×1 | `gpa=0`, `gpa=4`, `credits=0` заагт тест байхгүй |
| 52 | 4 | boundary ×2, `ORDER_IF` ×2 | `3.8/15`, `3.8/14`, `3.79/15` заагт тест байхгүй |
| 53 | 4 | boundary ×2, `ORDER_IF` ×2 | `3.4/12`, `3.4/11`, `3.39/12` заагт тест байхгүй |
| 54 | 1 | `changed conditional boundary` (`>= 3.0`) | `3.0`, `2.99` заагт тест байхгүй |

Үлдсэн бүх мутант нь **зааг утгын** мутант (эсвэл түүнтэй холбоотой
`ORDER_IF`) учир дараагийн B2 алхамд яг зааг дээрх утгуудыг тестлэхэд
арилна.

---

## B2. Зааг утгын тестүүд

B1-ийн дараа үлдсэн 18 мутант бүгд `>=`, `<`, `>` харьцуулалтын заагийг
өөрчилдөг байв. B2-д зааг бүрийн **яг утга** болон түүний **нэг алхам
доорх** утгыг хоёуланг нь шалгав:

| Функц | Нэмсэн зааг утгууд |
|---|---|
| `letterGrade` | `100/90 → A`, `89.99/80 → B`, `79.99/70 → C`, `69.99/60 → D`, `59.99/0 → F` |
| `letterGrade` (алдаа) | `-0.01`, `100.01`, `-1`, `101` → `IllegalArgumentException` |
| `gpa` | `{100,85,75,65,30} → 2.0` (A+B+C+D+F = 10 / 5) |
| `scholarship` (GPA) | `3.8/15 → 100`, `3.79/15 → 70`, `3.4/12 → 70`, `3.39/12 → 50`, `3.0/0 → 50`, `2.99/15 → 0`, `0.0/0 → 0`, `4.0/0 → 50` |
| `scholarship` (кредит) | `3.8/14 → 70`, `3.8/15 → 100`, `3.4/11 → 50`, `3.4/12 → 70`, `3.0/15 → 50`, `2.99/20 → 0` |
| `scholarship` (алдаа) | `-0.01`, `4.01`, `credits=-1` → `IllegalArgumentException` |

`mvn clean verify` — **10 тест бүгд PASS**. Эцсийн JaCoCo
(`results/jacoco-final.csv`):

| Class | Line | Branch |
|---|---|---|
| `ScholarshipCalculator` | **25 / 25 (100%)** | **41 / 41 (100%)** |

![JaCoCo эцсийн хэмжилт](images/jacoco-final.png)

`results/pit-B2.txt`:

```
>> Line Coverage (for mutated classes only): 25/25 (100%)
>> Generated 63 mutations Killed 63 (100%)
>> Mutations with no coverage 0. Test strength 100%
```

![PIT B2 — 100%](images/pit-B2.png)

**Дүн: 63/63 killed, mutation score 100%, test strength 100%.** B1-ийн дараа
үлдсэн 18 зааг утгын мутант бүгд аглагдсан. Анхаарах нь: 100% гэдэг нь
«бүх боломжит мутант байхгүй» гэсэн үг биш — зөвхөн PIT-ийн үүсгэсэн
63 мутант бүгд баригдсан гэсэн үг. Эквивалент мутантын жишээг доорх
C хэсэгт гараар үзүүлэв.

| Хэмжилт | Тест | Killed / Generated | Mutation score |
|---|---|---|---|
| Эхний | 6 | 17 / 63 | 27% |
| B1 | 6 | 45 / 63 | 71% |
| B2 | 10 | **63 / 63** | **100%** |

---

## C. Гараар мутант үүсгэх

### C.1. Мутант 1 — баригдсан (killed)

`scholarship()`-ийн эхний нөхцөлийг түр `>=`-ээс `>` болгов:

```diff
-        if (gpa >= 3.8 && credits >= 15) return 100;
+        if (gpa > 3.8 && credits >= 15) return 100;
```

`mvn test` (`results/mvn-test-manual-mutant.txt`):

```
Tests run: 10, Failures: 2, Errors: 0, Skipped: 0
scholarship_gpaBoundaries:90  expected: <100> but was: <70>
scholarship_creditBoundaries:104 expected: <100> but was: <70>
BUILD FAILURE
```

`3.8/15` яг зааг дээр байх ёстой `100`-ыг тест хүлээж, мутант `70`
буцаасан тул хоёр тест бүртгэв. Дараа нь `git restore
src/main/java/mn/edu/must/sqat/ScholarshipCalculator.java`-оор эх кодыг
сэргээв.

### C.2. Мутант 2 — эквивалент (equivalent, баригдахгүй)

`letterGrade()`-ийн эхний шалгалтыг түр `score < 0`-ээс `0 > score` болгов:

```diff
-        if (score < 0 || score > 100) {
+        if (0 > score || score > 100) {
```

`mvn test` (`results/mvn-test-equivalent.txt`): **10 тест бүгд PASS,
BUILD SUCCESS**. Учир нь `score < 0` ба `0 > score` нь математикийн хувьд
яг ижил утга буцаана — ямар ч оролт дээр зан төлөв өөрчлөгдөхгүй. Ийм
мутантыг ямар ч тестээр «алж» болохгүй; үүнийг **эквивалент мутант**
гэнэ. Энэ нь mutation score 100% байсан ч эквивалент мутант бүрэн
байхгүй гэдгийг батлахгүйг харуулж байна. Мутантыг мөн `git restore`-оор
буцаав.

### C.3. Эцсийн байдал

`src/main` нь эх starter кодтой яг ижил (`git diff 06994a8 -- src/main`
хоосон). Эцсийн `mvn clean verify`: **10/10 тест PASS**, JaCoCo
**25/25 мөр, 41/41 салаа**. Эцсийн PIT: **63/63 killed (100%)**.

**Шинэ clone-оор баталгаажуулав:** репог тусдаа хавтсанд `git clone`
хийж, `mvn clean verify` (10/10 PASS) болон PIT (63/63 killed, 100%)
командуудыг дахин ажиллуулахад үр дүн дээрхтэй яг ижил гарсан.

---

## Дүгнэлт

1. **Line coverage 100% нь тестийн чанарыг батлахгүй.** Эхний тестүүд бүх
   мөрийг ажиллуулж 25/25 line, 38/41 branch хүрсэн ч мутацуудын ердөө
   27% -ийг л барьсан. Шалтгаан нь assertion-ууд сул байсан.
2. **Mutation score нь assertion-ийн чанарыг хэмждэг.** Ижил оролтууд дээр
   `assertEquals` ашиглахад (B1) score 27% → 71% болсон; хамралт өөрчлөгдөөгүй.
3. **Зааг утгын тестүүд үлдсэн мутантуудыг агнав.** `>=`/`>` заагийг
   шалгах `100/90/80/70/60`, `3.8/3.4/3.0`, `15/12` зэрэг утгуудыг нэмснээр
   B2-д 63/63 (100%) хүрсэн.
4. **Эквивалент мутант тестээр баригдахгүй.** `score < 0` → `0 > score`
   солилт нь зан төлөвийг өөрчлөхгүй тул бүх тест PASS хэвээр байв. Ийм
   мутантыг score-оос хасах эсвэл «equivalent» гэж үндэслэлтэй тэмдэглэх
   шаардлагатай.
5. **PIT нь JaCoCo-той хамт хэрэглэгдэх ёстой.** JaCoCo «код ажилласан уу»,
   PIT «үр дүн зөв шалгагдсан уу» гэсэн хоёр өөр асуултад хариулдаг.

---

## Хавтасны бүтэц

```
lab11-pit/
├── pom.xml
├── README.md
├── src/
│   ├── main/java/mn/edu/must/sqat/ScholarshipCalculator.java
│   └── test/java/mn/edu/must/sqat/ScholarshipCalculatorTest.java
├── results/
│   ├── mvn-verify-start.txt
│   ├── jacoco-start.csv
│   ├── pit-start.txt
│   ├── jacoco-B1.csv
│   ├── pit-B1.txt
│   ├── pit-B1-survivors.txt
│   ├── jacoco-final.csv
│   ├── pit-B2.txt
│   ├── mutations-final.xml
│   ├── mvn-test-manual-mutant.txt
│   └── mvn-test-equivalent.txt
└── images/
    ├── jacoco-start.png
    ├── pit-start.png
    ├── pit-B1.png
    ├── jacoco-final.png
    └── pit-B2.png
```

Дахин ажиллуулах:

```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home
export PATH="$JAVA_HOME/bin:$PATH"
mvn clean verify
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```
