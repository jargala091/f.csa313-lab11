# Лаб 11 — Mutation testing (PIT)

**F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест **

- **Овог нэр:** О.Оюунжаргал
- **Оюутны код:** B232270019

## Орчин

```
$ java -version
openjdk version "21.0.11" 2026-04-21
OpenJDK Runtime Environment Homebrew (build 21.0.11)
OpenJDK 64-Bit Server VM Homebrew (build 21.0.11, mixed mode, sharing)

$ mvn -version
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: /opt/homebrew/Cellar/maven/3.9.16/libexec
Java version: 21.0.11, vendor: Homebrew
Default locale: en_MN, platform encoding: UTF-8
OS name: "mac os x", version: "26.6", arch: "x86_64", family: "mac"
```

---

## Алхам 1: Эхний хэмжилт (starter тестүүд)

### JaCoCo — хамралт

![JaCoCo starter](images/jacoco-start.png)

| Хэмжүүр | Утга | Эх файл |
|---|---|---|
| Line coverage | **25/25 (100%)** | [`results/jacoco-start.csv`](results/jacoco-start.csv) |
| Branch coverage | **38/41 (92%)** | [`results/jacoco-start.csv`](results/jacoco-start.csv) |
| Тестийн тоо | 6, бүгд PASS | [`results/mvn-verify-start.txt`](results/mvn-verify-start.txt) |

Алгассан 3 салаа бүгд `scholarship()`-ийн `&&` нөхцөлүүдэд байна. Тухайлбал "голч өндөр ч кредит хүрэлцэхгүй" гэсэн хослолыг ямар ч тест шалгадаггүй.

### PIT — mutation score

[`results/pit-start.txt`](results/pit-start.txt)-ийн эцсийн мөрүүд:

```
>> Line Coverage (for mutated classes only): 25/25 (100%)
>> Generated 63 mutations Killed 17 (27%)
>> Mutations with no coverage 0. Test strength 27%
```

Мутацийн оператор тус бүрээр:

| Оператор | Үүссэн | Алагдсан | Амьд |
|---|---:|---:|---:|
| ConditionalsBoundary | 14 | 1 | 13 |
| RemoveConditional ORDER_IF | 14 | 4 | 10 |
| RemoveConditional ORDER_ELSE | 14 | 5 | 9 |
| EmptyObjectReturnVals (`""`) | 5 | 0 | 5 |
| PrimitiveReturns | 4 | 0 | 4 |
| Math | 5 | 3 | 2 |
| RemoveConditional EQUAL_IF | 3 | 2 | 1 |
| RemoveConditional EQUAL_ELSE | 3 | 2 | 1 |
| Switch (experimental) | 1 | 0 | 1 |
| **Нийт** | **63** | **17** | **46** |

### Эхний ажиглалт

Line coverage 100% байхад mutation coverage ердөө 27% байна. Энэ нь тестүүд кодын мөр бүрийг *ажиллуулж* байгаа ч гарсан үр дүнг бараг *шалгахгүй* байгааг харуулж байна: `assertNotNull`, `assertTrue(0 <= x <= 100)` гэх мэт сул шалгалт нь кодыг эвдсэн 63 өөрчлөлтийн 46-д нь өөрчлөгдөөгүй PASS гаргасан. Хамралт нь "аль кодыг ажиллуулсан бэ" гэдгийг, mutation score нь "алдааг барих чадвартай юу" гэдгийг хэмждэг. Тиймээс 100% хамралт тестийн чанарын баталгаа болж чадахгүй.

---

## Хэсэг A: Амьд мутантуудын ангилал

Эх сурвалж: эхний хэмжилтийн PIT тайлан (`target/pit-reports/`, мөн `mutations.xml`). Амьд мутант **46**. Мөрийн дугаар нь `ScholarshipCalculator.java`-ийнх.

| Мөр | Мутаци (PIT-ийн тайлбар) | Тоо | Ангилал | Үндэслэл | Арга хэмжээ |
|---|---|---:|---|---|---|
| 20 | changed conditional boundary (`score < 0` → `<= 0`, `score > 100` → `>= 100`) | 2 | Тест дутуу | 0 ба 100 оноо хүчинтэй байх ёстой ч мутант тэдгээрт exception шиддэг. Starter-т 0, 100 оноотой тест байхгүй. | `letterGrade(0)="F"`, `letterGrade(100)="A"` (B2) |
| 23, 24, 25, 26 | changed conditional boundary (`>=` → `>`) | 4 | Тест дутуу | 90, 80, 70, 60 оноонд үсэг нэг шатаар буурдаг (жишээ нь 90 → "B"). Энэ бол бодит алдаа ч зааг утгын тест байхгүй. | 90/89.99, 80/79.99, 70/69.99, 60/59.99 тест (B2) |
| 23, 24, 25, 26 | removed conditional — comparison replaced with **true** | 4 | Тест дутуу | Үсэг буруу гардаг (жишээ нь 85 → "A") ч `assertNotNull` үсэг ямар байгааг шалгадаггүй. | Яг утгын `assertEquals` (B1) |
| 23, 24, 25, 26 | removed conditional — comparison replaced with **false** | 4 | Тест дутуу | Тухайн үсэг огт гарахгүй болдог (жишээ нь 95 → "B") ч `assertNotNull` барихгүй. | Яг утгын `assertEquals` (B1) |
| 23–27 | replaced return value with `""` | 5 | Тест дутуу | Хоосон мөр `null` биш тул `assertNotNull` давдаг. `gpa`-ийн муж шалгалт ч үүнийг барихгүй. | Яг утгын `assertEquals` (B1) |
| 36 | Changed switch default to be first case | 1 | Тест дутуу | "F" дүн +4 оноо болж хувирдаг (`gpa({40})` 0 → 4). 4.0 ч гэсэн 0–4 мужид багтдаг тул тест барихгүй. | `assertEquals(0.0, gpa({40}))` (B1), үсэг бүрээр тусдаа (B2) |
| 38, 40 | Replaced double addition with subtraction (B: `-= 3`, D: `-= 1`) | 2 | Тест дутуу | `gpa({95,85})` 3.5 → 0.5, `gpa({75,65})` 1.5 → 0.5 болдог. Хоёулаа 0–4 мужид багтдаг. | Яг утгын `assertEquals` (B1) |
| 44 | replaced double return with 0.0d | 1 | Тест дутуу | Голч үргэлж 0 болох нь илт алдаа ч муж шалгалтад тэнцдэг. | Яг утгын `assertEquals` (B1) |
| 48 | changed conditional boundary (`gpa < 0` → `<= 0`, `credits < 0` → `<= 0`) | 2 | Тест дутуу | Хүчинтэй хязгаар болох gpa = 0, credits = 0 дээр exception шиддэг. Энэ хязгаарт тест байхгүй. | `scholarship(0.0, 0, false)=0`, `scholarship(4.0, 0, false)=50` (B2) |
| 48 | removed conditional — comparison replaced with true (`gpa < 0` шалгалт идэвхгүй болсон) | 1 | Тест дутуу | Сөрөг голч exception-гүй давж гардаг. Starter зөвхөн 4.1 болон кредит −1-ийг шалгадаг, сөрөг голчийг шалгадаггүй. | `scholarship(-0.01, …)` throw (B2) |
| 51 | removed conditional — equality check replaced with true / false (`hasViolation`) | 2 | Тест дутуу | Зөрчилтэй оюутан 100% авах, эсвэл бүх оюутан 0% авах болдог. Хоёулаа 0–100 мужид багтдаг. | Яг утгын `assertEquals` (B1), зөрчлийн тусдаа тест (B2) |
| 52, 53 | changed conditional boundary (`gpa >= 3.8/3.4`, `credits >= 15/12` → `>`) | 4 | Тест дутуу | Голч 3.8/кредит 15, голч 3.4/кредит 12 зааг дээр тэтгэлэг нэг шатаар буурдаг. Зааг утгын тест байхгүй. | 3.8/15, 3.4/12 тест (B2) |
| 54 | changed conditional boundary (`gpa >= 3.0` → `>`) | 1 | Тест дутуу | Голч яг 3.0 байхад 50 биш 0 гардаг. | `scholarship(3.0, 0, false)=50` (B2) |
| 52, 53, 54 | removed conditional — comparison replaced with true | 5 | Тест дутуу | `&&`-ийн нэг тал үргэлж үнэн болдог (жишээ нь голч 3.79, кредит 15 → 100). Тест үүнийг мужаар шалгадаг бөгөөд "нэг нөхцөл хангасан, нөгөө нь хангаагүй" хослол ч байхгүй. | Яг утга (B1) + 3.79/15, 3.8/14, 3.39/12, 3.4/11 (B2) |
| 52, 53, 54 | removed conditional — comparison replaced with false | 5 | Тест дутуу | Тэтгэлгийн шат огт хүрэгдэхгүй болдог (3.9/16 → 70 гэх мэт). Муж шалгалт барихгүй. | Яг утгын `assertEquals` (B1) |
| 52, 53, 54 | replaced int return with 0 | 3 | Тест дутуу | 100, 70, 50-ийн оронд 0 гардаг. 0 ч мужид багтдаг. | Яг утгын `assertEquals` (B1) |
| | **Нийт** | **46** | **46 тест дутуу, 0 equivalent** | | |

**Дүгнэлт:** Амьд мутант бүр спецификацад заасан зан төлөвийг (үсэг, голч, тэтгэлгийн хувь, хүчинтэй/хүчингүй оролт) бодитоор өөрчилдөг. Тиймээс тэдгээрийн аль нь ч equivalent биш, бүгд тест дутуугаас үүдэлтэй. Хоёр төрлийн дутагдал байна:
- **Сул assertion** (`""`, return 0, `-=`, switch, `true`/`false` нөхцөл, 27 мутант). Тест кодыг ажиллуулдаг ч үр дүнг нь шалгадаггүй. **B1**-ээр засна.
- **Зааг утга, хослолын тест дутуу** (boundary, `&&`-ийн нэг тал, хязгаарын оролт, 19 мутант). Тест зааг дээрх оролтыг огт өгдөггүй. **B2**-оор засна.

---

## Хэсэг B: Тестүүдийг хүчтэй болгох

### B1 — Assertion-уудыг яг утгатай болгох

Оролтуудыг starter-тэй **яг ижлээр** үлдээж, зөвхөн шалгалтуудыг солисон:

| Starter (сул) | B1 (хүчтэй) |
|---|---|
| `assertNotNull(calc.letterGrade(95))` | `assertEquals("A", calc.letterGrade(95))` |
| `assertTrue(g1 >= 0 && g1 <= 4)` | `assertEquals(3.5, calc.gpa(new double[]{95, 85}), EPS)` |
| `assertTrue(s1 >= 0 && s1 <= 100)` | `assertEquals(100, calc.scholarship(3.9, 16, false))` |

[`results/pit-B1.txt`](results/pit-B1.txt):

```
>> Line Coverage (for mutated classes only): 25/25 (100%)
>> Generated 63 mutations Killed 45 (71%)
>> Mutations with no coverage 0. Test strength 71%
```

| Оператор | Эхлэл: алагдсан/үүссэн | B1: алагдсан/үүссэн |
|---|---:|---:|
| ConditionalsBoundary | 1/14 | 1/14 |
| RemoveConditional ORDER_IF | 4/14 | 9/14 |
| RemoveConditional ORDER_ELSE | 5/14 | 14/14 |
| EmptyObjectReturnVals | 0/5 | 5/5 |
| PrimitiveReturns | 0/4 | 4/4 |
| Math | 3/5 | 5/5 |
| RemoveConditional EQUAL_IF | 2/3 | 3/3 |
| RemoveConditional EQUAL_ELSE | 2/3 | 3/3 |
| Switch | 0/1 | 1/1 |
| **Нийт** | **17/63 (27%)** | **45/63 (71%)** |

**Ажиглалт:** Шинэ оролт нэмэлгүй, зөвхөн assertion-ыг хүчтэй болгоход score 27%-аас 71% болж өссөн. Return value, math, switch, `hasViolation` төрлийн мутантууд бүгд алагдсан. Амьд үлдсэн 18 мутант хоёр бүлэгт хуваагдана:
- **13 ConditionalsBoundary.** `>=` ба `>` хоёр зөвхөн яг зааг утга дээр ялгаатай үр дүн өгдөг. Харин оролтууд (95, 85, 3.9/16 …) зааг утгаас хол байгаа тул эдгээр мутантыг барьж чадахгүй.
- **5 ORDER_IF.** `&&`-ийн нэг тал үргэлж үнэн болсон тохиолдол. Үүнийг барихын тулд "голч хүрэлцээтэй ч кредит хүрэлцэхгүй" гэх мэт хослол хэрэгтэй. Мөн сөрөг голч бүхий хүчингүй оролт тест дутуу байна.

Эдгээрийг assertion-ы хүчээр алах боломжгүй, **шинэ оролт** шаардлагатай. Тиймээс B2-оор засна.

### B2 — Зааг утгын тестүүд нэмэх

B1-ийн бүх тестийг хэвээр үлдээгээд дараах тестүүдийг нэмсэн (нийт 6 → 18 тест):

| Метод | Нэмсэн тест | Алах мутант |
|---|---|---|
| `letterGrade` | 90/89.99, 80/79.99, 70/69.99, 60/59.99 | Мөр 23–26-ийн boundary |
| `letterGrade` | 0 → "F", 100 → "A", −0.01 ба 100.01 → throw | Мөр 20-ийн boundary |
| `gpa` | Үсэг бүрээр тусдаа: {95}=4, {85}=3, {75}=2, {65}=1, {30}=0, мөн холимог {95,85,75,65,30}=2.0 | Switch-ийн салаа бүр |
| `scholarship` | 3.8/15 → 100, 3.79/15 → 70, 3.8/14 → 70 | Мөр 52-ын boundary ба `&&`-ийн хослол |
| `scholarship` | 3.4/12 → 70, 3.39/12 → 50, 3.4/11 → 50 | Мөр 53-ын boundary ба `&&`-ийн хослол |
| `scholarship` | 3.0/0 → 50, 2.99/0 → 0 | Мөр 54-ийн boundary |
| `scholarship` | gpa 0 / credits 0 → 0, gpa 4/15 → 100, gpa 4/0 → 50 | Мөр 48-ын boundary (оролтын хязгаар) |
| `scholarship` | Зөрчилтэй үед 3 өөр оролт → 0; −0.01, 4.01, кредит −1 → throw | Мөр 48, 51 |

[`results/pit-B2.txt`](results/pit-B2.txt) (эцсийн):

```
>> Line Coverage (for mutated classes only): 25/25 (100%)
>> Generated 63 mutations Killed 63 (100%)
>> Mutations with no coverage 0. Test strength 100%
```

![PIT эцсийн тайлан](images/pit-final.png)

### Хэмжилтийн явц

| Хэмжилт | Тест | Line coverage | Алагдсан / үүссэн | Mutation coverage | Эх файл |
|---|---:|---:|---:|---:|---|
| Эхлэл (starter) | 6 | 100% | 17 / 63 | **27%** | [`pit-start.txt`](results/pit-start.txt) |
| B1-ийн дараа | 6 | 100% | 45 / 63 | **71%** | [`pit-B1.txt`](results/pit-B1.txt) |
| B2-ын дараа | 18 | 100% | 63 / 63 | **100%** | [`pit-B2.txt`](results/pit-B2.txt) |

Line coverage гурван хэмжилтэд 100% хэвээр байхад mutation coverage 27% → 71% → 100% болж өссөн. Хэсэг A-д бүх амьд мутантыг "тест дутуу" гэж ангилсан нь зөв байсныг эцсийн 100% баталж байна: equivalent мутант нэг ч байгаагүй тул Mutation coverage = Test strength = 100%.

> **Тэмдэглэл:** PIT-ийг үргэлж `mvn clean test-compile …` командаар ажиллуулсан. IDE (VS Code/IntelliJ) `target/classes`-ийг өөрийн compiler-ээр дахин compile хийсэн үед string switch-ийн bytecode өөр болж, PIT-ийн "String switch filter" түүнийг шүүж чаддаггүй. Үүний улмаас 63-ын оронд 71 мутант үүссэн удаа гарсан. `clean` нэмснээр Maven-ий javac-аар дахин compile хийгдэж, тоо 63 болж тогтворжсон.

---

## Хэсэг C: Гараар нэг мутант — PIT-гүйгээр

### C1. `gpa >= 3.8` → `gpa > 3.8`

`scholarship()`-ийн 52-р мөрийг гараар өөрчилсөн:

```diff
-        if (gpa >= 3.8 && credits >= 15) return 100;
+        if (gpa > 3.8 && credits >= 15) return 100;
```

`mvn clean test` → [`results/mvn-test-manual-mutant.txt`](results/mvn-test-manual-mutant.txt):

```
[ERROR] Tests run: 18, Failures: 1, Errors: 0, Skipped: 0
[ERROR]   ScholarshipCalculatorTest.scholarship_boundary_100:114 expected: <100> but was: <70>
[INFO] BUILD FAILURE
```

- **Унасан тест:** `scholarship_boundary_100`
- **Алдааны мөр:** `ScholarshipCalculatorTest.java:114`, өөрөөр хэлбэл `assertEquals(100, calc.scholarship(3.8, 15, false))`. Мутантад голч яг 3.8 байхад тэтгэлгийн дээд шат хүрэгдэхгүй болж 70% гарсан.
- Starter багц энэ мутантыг барьж чадахгүй. Тэнд хамгийн ойрын оролт нь 3.9/16 бөгөөд тэр утга дээр `>=` ба `>` ижил үр дүн өгдөг. B2-ын зааг утгын тест л үүнийг барьсан.
- Шалгасны дараа өөрчлөлтийг `git restore src/main` командаар буцаасан. Мутацитай код commit-д ороогүй.

### C2. Өөрийн зохиосон equivalent мутант

`gpa()`-ийн switch доторх `case "D"`-ийн ард байгаа `break`-ийг устгасан:

```diff
-                case "D": total += 1; break;
+                case "D": total += 1;
                 default:  break;
```

`mvn clean test` → [`results/mvn-test-equivalent-mutant.txt`](results/mvn-test-equivalent-mutant.txt): **18 тест бүгд PASS** болсон.

**Яагаад ямар ч тест барихгүй вэ:** `break` устгагдсаны дараа "D" дүн дараагийн `default:` салаа руу үргэлжлэн ордог. Гэвч `default` салаа зөвхөн `break;` агуулдаг тул `total` өөрчлөгдөхгүй бөгөөд ямар ч оролт дээр үр дүн нь анхны кодтой яг ижил гарна. Гаралт ялгарах оролт байхгүй тул энэ мутантыг алах тест бичих боломжгүй. Тиймээс энэ нь жинхэнэ **equivalent** мутант бөгөөд mutation score-ийг тооцохдоо хасах ёстой.

---

## Дүгнэлт

Code coverage нь тест кодын аль мөр, аль салааг *ажиллуулсныг* хэмждэг бол mutation score нь тест кодын алдааг *барьж чадах эсэхийг* хэмждэг. Энэ лабын starter багц 100% line coverage-тэй байсан ч mutation coverage нь ердөө 27% байсан. Өөрөөр хэлбэл кодыг эвдсэн 63 өөрчлөлтийн 46-г нь тест анзаараагүй. Хэсэг B1-д зөвхөн assertion-уудыг яг утгатай болгоход score 71% хүрсэн нь хамгийн том дутагдал *сул oracle* байсныг харуулж байна. Үлдсэн 18 мутант нь зааг утга болон `&&`-ийн хослолоос үүдэлтэй байсан бөгөөд B2-ын шинэ оролтуудаар бүгд алагдаж 100% хүрсэн. Гурван хэмжилтийн туршид line coverage 100% хэвээр байсан нь хамралт тестийн чанарыг ялгаж чаддаггүйг шууд нотолж байна. AI-аар тест бичүүлэхэд тест ихэвчлэн кодыг бүрэн ажиллуулдаг, хамралт нь өндөр харагддаг. Гэвч `assertNotNull`, муж шалгах зэрэг сул assertion-уудтай, зааг утгын тест дутуу байх нь элбэг бөгөөд энэ нь starter багцтай яг ижил асуудал юм. Тиймээс AI-ийн бичсэн тестийг coverage-аар биш mutation score-оор шалгаж, амьд мутант бүрийг "тест дутуу эсвэл equivalent" гэж ангилан нягталснаар л тестэд үнэхээр итгэж болно.