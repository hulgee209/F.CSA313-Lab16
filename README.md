# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

**Нэр:** Э.Батхүлэг
**Оюутны код:** B232270040

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

## Орчин (`results/versions.txt`)

```
java version "23.0.2" 2025-01-21
Java(TM) SE Runtime Environment (build 23.0.2+7-58)
Java HotSpot(TM) 64-Bit Server VM (build 23.0.2+7-58, mixed mode, sharing)
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: D:\apache-maven-3.9.16-bin\apache-maven-3.9.16
Java version: 23.0.2, vendor: Oracle Corporation, runtime: D:\java
Default locale: en_US, platform encoding: UTF-8
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

Кино театрын тасалбарын үнийн логик (`TicketPricing`). Спецификаци нь классын Javadoc-д бий, хэрэгжүүлэлтэд нь 3 алдаа нуугдсан байсныг тестээр илрүүлж зассан.

```bash
mvn verify                                                  # 3 хаалга: Checkstyle, тест, хамралт >= 80%
mvn test-compile org.pitest:pitest-maven:mutationCoverage   # PIT, тайлан: target/pit-reports/index.html
```

## Эхлэлийн төлөв

| Хэмжүүр | Утга | Эх сурвалж |
|---|---|---|
| Тест | 8, бүгд ногоон | `results/mvn-verify-start.txt` |
| Мөрийн хамралт | 18/18 = 100% (LINE_MISSED = 0) | `results/jacoco-start.csv` |
| Mutation score | Generated 31, Killed 23 (74%) | `results/pit-start.txt` |

## Хэсэг 1. Тест дизайн

[test-design.md](test-design.md): EP ангиуд (`basePrice` E1–E6, `finalPrice` F1–F6), BVA зааг утгууд, тестийн төлөвлөгөө T1–T22. Хүлээгдэх үр дүнг зөвхөн спецификациас тооцсон. Тестүүдээс өмнө тусдаа commit (`db4e3f1`) хийсэн, тестүүд дараа нь `0d045b8` commit-оор орсон.

## Хэсэг 2. Хамгаалагдсан `main`

Ruleset `protect-main` (Active, Bypass list хоосон): Require a pull request (approvals 0, ганцаарчилсан ажил), Require status checks `build` (branch шинэчлэгдсэн байх), Block force pushes, Restrict deletions. Шууд push хийхэд татгалзсан (`results/direct-push-rejected.txt`):

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## Хэсэг 3. PR #1 — тестүүд алдааг илчилсэн

[PR #1](https://github.com/hulgee209/F.CSA313-Lab16/pull/1), merge commit-оор нэгтгэсэн тул commit бүрийн улаан → ногоон түүх хадгалагдсан.

| Commit | Өөрчилсөн | Тест | CI | Лог |
|---|---|---|---|---|
| `0d045b8` зааг тестүүд | тест | 29-өөс 7 унасан | улаан | `results/mvn-test-red.txt` |
| `57c0cb8` bug #1 | зөвхөн `src/main` | 29-өөс 6 унасан | улаан | `results/mvn-test-fix1.txt` |
| `232d618` bug #2 | зөвхөн `src/main` | 29-өөс 5 унасан | улаан | `results/mvn-test-fix2.txt` |
| `d2297a3` bug #3 | зөвхөн `src/main` | 29, бүгд ногоон | ногоон | `results/mvn-verify-fixed.txt` |

### Алдааны хүснэгт

| Алдаа № | Мөр / код | Спецификаци юу гэдэг | Тест яаж барив (`results/mvn-test-red.txt`) | Төрөл |
|---|---|---|---|---|
| 1 | `TicketPricing.java:36`, `age <= 6` → `age <= 5` | 0–5 нас үнэгүй, 6–17 нас 5000 | `basePriceAtBoundaries[3]` (T4, 6 нас): `expected: <5000> but was: <0>` | Зааг (off-by-one) |
| 2 | `TicketPricing.java:42`, `age > 65` → `age >= 65` | 65–120 нас 4000 | `basePriceAtBoundaries[7]` (T8, 65 нас): `expected: <4000> but was: <10000>` | Зааг (`>` ба `>=` андуурсан) |
| 3 | `TicketPricing.java:55`, `price + price / 20` → `price * 120 / 100` | Амралтын өдөр 20% нэмэгдэл | `finalPriceMatchesSpec[2]` (T12): `expected: <12000> but was: <10500>`; `[3]` (T13): `expected: <6000> but was: <5250>`; `[4]` (T14): `expected: <4800> but was: <4200>`; `[8]` (T18): `expected: <10200> but was: <8925>` | Тогтмол (20%-ийн оронд 5%) |

Үлдсэн нэг улаан тест `finalPriceMatchesSpec[10]` (T22, 65 нас, амралтын өдөр, 10 хүн: `expected: <4080> but was: <8925>`) нь алдаа 2 ба 3 хоёрын нийлбэрээс унасан. Тиймээс 7 унасан тест = 3 алдаа.

### Self-review (`review-checklist.md`)

| Олдвор | Checklist-ийн чиглэл | Хариу |
|---|---|---|
| `TicketPricingTest.java:120`: `finalPrice`-ийн хүчингүй насыг зөвхөн `-1`-ээр шалгасан | 2. Тестүүд | Зөвшөөрсөн, PR #2-т `121` ба сөрөг `groupSize` нэмсэн |
| `TicketPricing.java:55`: бүхэл тоон таслалт 20%-ийг гажуудуулах уу | 1. Зөв байдал | Өөрчлөөгүй: суурь үнүүд 20%-д үлдэгдэлгүй, спецификаци int тооцоо шаарддаг |
| `TicketPricing.java:42`: насны заагууд нэргүй тоогоор бичигдсэн | 3. Уншигдах байдал | Санал зөв, засварыг нэг мөрөөр хязгаарлахын тулд энэ PR-т хийгээгүй |

## Хэсэг 4. PR #2 — mutation score

[PR #2](https://github.com/hulgee209/F.CSA313-Lab16/pull/2)

| Хэмжилт | Тест | Generated | Killed | Score | Лог |
|---|---|---|---|---|---|
| Starter | 8 | 31 | 23 | 74% | `results/pit-start.txt` |
| Өмнө (PR #1-ийн дараа) | 29 | 31 | 31 | 100% | `results/pit-before.txt` |
| Дараа (PR #2) | 35 | 31 | 31 | 100% | `results/pit-after.txt` |

**Яагаад PR #2-ын өмнө амьд мутант үлдээгүй вэ?** Starter дээр амьд байсан 8 мутант бүгд заагийн нөхцөл эсвэл тооцооны хэмжээтэй холбоотой байсан. PR #1-ийн тестүүд яг эдгээрийг шалгадаг тул PIT ажиллуулахаас өмнө бүгд үхсэн:

| Starter дээр амьд байсан мутант | Алсан тест |
|---|---|
| Мөр 33: `age < 0` → `age <= 0` | T2 `basePrice(0)` |
| Мөр 33: `age > 120` → `age >= 120` | T9 `basePrice(120)` |
| Мөр 33: `age > 120` шалгалтыг хассан | T10 `basePrice(121)` |
| Мөр 36: `<=` → `<` | T3 `basePrice(5)` |
| Мөр 39: `<=` → `<` | T5 `basePrice(17)` |
| Мөр 42: 65-ын заагийг зөөсөн | T8 `basePrice(65)` |
| Мөр 55: хуваахыг үржих болгосон | T13 `finalPrice(12, true, 1)` |
| Мөр 57: `groupSize >= 10` шалгалтыг үргэлж үнэн болгосон | T13 `finalPrice(12, true, 1)` |

**PR #2-т нэмсэн тестүүд.** Score 100% байсан тул эдгээр нь тоог өсгөөгүй, харин PIT харуулдаггүй цоорхойг нөхсөн: self-review-ээр олдсон хүчингүй оролтын хослолууд (`finalPriceInvalidInputThrows`, 5 мөр) болон 2 шинж чанарын тест. Нийт 35 тест ногоон (`results/mvn-verify-mutation.txt`).

### Нэмэлт даалгавар (б): шинж чанарын тест

0–120 бүх нас, 1–20 хүний бүлэг, ажлын ба амралтын өдөр бүрийг шалгасан. Муж жижиг тул санамсаргүй түүвэр биш, бүх хослолыг гүйлгэсэн:

1. Үнэ хэзээ ч сөрөг биш, бүлгийн үнэ 1 хүнийхээс их биш (`groupPriceNeverNegativeNorAboveSinglePrice`).
2. Амралтын өдрийн үнэ ажлын өдрийнхөөс яг 20% их (`weekendPriceIsExactlyTwentyPercentHigher`).

2-р шинж нь алдаа 3-ыг тодорхой жишээ үнэ мэдэхгүйгээр барих чадвартай. Харин насны заагийн алдаа 1, 2-ыг аль нь ч барихгүй, учир нь буруу ангид орсон үнэ ч энэ хоёр шинжийг хангана. Тиймээс шинж чанарын тест BVA-г орлохгүй, нөхнө.

## Дүгнэлт

Алдаа 1, 2-ыг зааг утгын шинжилгээ (BVA) барьсан: 6 ба 65 нас нь яг ангийн ирмэг дээр байрладаг. Алдаа 3-ыг амралтын өдрийн ангиас (EP) авсан утгыг спецификациар тооцсон яг үнэтэй тулгаснаар олсон. Starter-ийн 8 тест ногоон байсан нь 3, 12, 30, 70 гэсэн ангийн дундах насыг л шалгаж, амралтын үнийг зөвхөн «илүү их» гэж шалгадаг байсантай холбоотой, 5%-ийн нэмэгдэл ч энэ шалгалтыг давна. Мөрийн хамралт тэр үед аль хэдийн 100% байсан, учир нь хамралт мөр ажилласныг л хэлдэг, үр дүн нь зөв эсэхийг хэлдэггүй. Mutation score харин 74% байж, тестүүд өөрчлөлтийг мэдрэхгүй 8 газрыг зааж өгсөн. Зааг тестүүдийн дараа хамралт 100% хэвээр атал score 100% болсон нь хоёр хэмжүүрийн ялгааг тод харуулсан. Гэхдээ score 100% болсон ч self-review `finalPrice`-ийн хүчингүй оролтын дутуу тестийг олсон тул ганц тоонд найдаж болохгүй. Мөн CI-ийн гурван хаалга starter-ийн алдаатай кодыг ногоон гэж өнгөрөөсөн, өөрөөр хэлбэл CI нь тестүүд хэр сайн байна, төдий л сайн. Бодит ажилд би шаардлагаас EP/BVA хүснэгт гаргаж, улаан тестийг засвараас өмнө commit хийж, алдаа бүрийг тусад нь засаж, хамгаалагдсан `main` руу PR-аар оруулна. PIT-ийг үнэ, төлбөр зэрэг чухал логик дээр ажиллуулж, тестийн сохор цэгийг хайхад ашиглана.
