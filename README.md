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