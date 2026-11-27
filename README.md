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