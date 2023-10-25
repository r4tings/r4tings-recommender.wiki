**2.3 예제 데이터셋**

예제 데이터셋은 설명을 위해 사용되는 데이터셋입니다. 예제 데이터셋(r4tings)은 5명의 사용자가 10개의 아이템에 대하여 평가한 1부터 5 사이의 평점 30개와 태깅된 텍스트 30개가 포함되어 있는 다음 3개의 파일을 포함하고 있습니다.

- items.csv -- 아이템 데이터

- ratings.csv -- 평점 데이터

- keywords.csv -- 용어 데이터

**2.3.1 데이터셋 살펴보기**

여기에서는 데이터셋을 가져오기 위해 사용하는 각 CSV 파일의 구조 및 속성에 대해 살펴봅니다.

**2.3.1.1 아이템 데이터**

아이템 데이터를 포함하는 items.csv 파일의 구조에 대해 살펴봅니다. items.csv 파일은 일반적인 CSV 파일로 쉼표(Comma)로 각 속성을 구분하고 있으며 식별자인 아이템(item), 라벨(label)의 2개 속성 정보를 포함하는 10행으로 구성되어 있습니다. CSV 파일의 첫 번째 행은 아이템 데이터의 속성을 나타내는 헤더 행이고, 헤더 행 다음의 각 행은 하나의 아이템을 나타내고 있습니다.

다음은 items.csv 파일을 보여주고 있습니다.

```csv
item,  label
  i1, Item A
  i2, Item B
  i3, Item C
  i4, Item D
  i5, Item E
  i6, Item F
  i7, Item G
  i8, Item H
  i9, Item I
 i10, Item J
```

아이템 데이터의 모든 속성에 대한 품질 진단 결과, 특이 사항은 없습니다.

표2-8. 아이템 데이터의 모든 속성에 대한 품질 진단

| 명칭   | 속성  | 유형      | 결측치(n) | 결측치(%) | 고유치(n) | 고유치(n/N) |
|--------|-------|-----------|-----------|-----------|-----------|-------------|
| 아이템 | item  | character | 0         | 0         | 10        | 1           |
| 라벨   | label | character | 0         | 0         | 10        | 1           |


**2.3.1.2 평점 데이터**

평점 데이터를 포함하는 ratings.csv 파일의 구조에 대해 살펴봅니다. ratings.csv 파일은 일반적인 CSV 파일로 쉼표(Comma)로 각 속성을 구분하고 있으며 식별자인 사용자(user)와 아이템(item), 평점(rating), 1970년 1월 1일 0시부터 경과 시간을 초로 환산해 나타낸 타임스탬프(timestamp)의 3개 속성 정보를 포함하는 30행으로 구성되어 있습니다. CSV 파일의 첫 번째 행은 평점 데이터의 속성을 나타내는 헤더 행이고, 헤더 행 다음의 각 행은 한 명의 사용자가 하나의 아이템에 매긴 평점을 나타내고 있습니다. 또한 사용자는 하나의 영화에만 평점을 매길 수 있습니다.

다음은 ratings.csv 파일의 일부를 보여주고 있습니다.

```csv
user, item, rating,  timestamp
  u1,   i1,    0.5, 1546300800
  u1,  i10,    2.5, 1546300800
  u1,   i2,      5, 1546300800
  u1,   i3,      1, 1546300800
  u1,   i6,      3, 1546300800
```

평점 데이터의 모든 속성에 대한 품질 진단 결과, 특이 사항은 없습니다.

표2-9. 평점 데이터의 모든 속성에 대한 품질 진단

| 명칭       | 속성      | 유형      | 결측치(n) | 결측치(%) | 고유치(n) | 고유치(n/N) |
|------------|-----------|-----------|-----------|-----------|-----------|-------------|
| 사용자     | user      | character | 0         | 0         | 5         | 0.17        |
| 아이템     | item      | character | 0         | 0         | 10        | 0.33        |
| 평점       | rating    | numeric   | 0         | 0         | 9         | 0.30        |
| 타임스탬프 | timestamp | integer   | 0         | 0         | 7         | 0.23        |


평점 속성은 0부터 5까지의 0.5점 단위로 증가하는 값을 가지는 데이터로 30개이나 1.5에 해당하는 평점은 존재하지 않습니다.

0.5부터 5사이의 평점 비율

| 범주 | 빈도 | 비율(%) | 순위 |
|------|------|---------|------|
| 3.5  | 7    | 23.33   | 1    |
| 4    | 5    | 16.67   | 2    |
| 1    | 4    | 13.33   | 3    |
| 3    | 4    | 13.33   | 3    |
| 5    | 3    | 10      | 5    |
| 0.5  | 2    | 6.67    | 6    |
| 2    | 2    | 6.67    | 6    |
| 2.5  | 2    | 6.67    | 6    |
| 4.5  | 1    | 3.33    | 9    |

**2.3.1.3 키워드 데이터**

키워드 데이터를 포함하는 keywords.csv 파일의 구조에 대해 살펴봅니다. keywords.csv 파일은 일반적인 CSV 파일로 쉼표(Comma)로 각 속성을 구분하고 있으며 사용자(user)와 아이템(item), 키워드(keyword), 타임스탬프(timestamp)의 4개 속성 정보를 포함하는 30행으로 구성되어 있습니다. CSV 파일의 첫 번째 행은 태그데이터의 속성을 나타내는 헤더 행이고, 헤더 행 다음의 각 행은 한 명의 사용자가 하나의 아이템에 남긴 키워드를 나타내고 있습니다. 또한, 사용자는 동일 아이템에 키워드를 여러 번 등록할 수 있습니다.

다음은 keywords.csv 파일의 일부를 보여주고 있습니다.

```csv
user, item,     keyword,  timestamp
  u1,   i1,  enthusiasm, 1546300800
  u2,   i1,   excellent, 1546300800
  u2,   i1,  optimistic, 1546300800
  u3,   i1,    superior, 1546300800
  u5,   i1,    superior, 1546300800
```

키워드 데이터의 모든 속성에 대한 품질 진단 결과, 특이 사항은 없습니다.

표2-11. 도서 데이터의 모든 속성에 대한 품질 진단

| 명칭       | 속성      | 유형      | 결측치(n) | 결측치(%) | 고유치(n) | 고유치(n/N) |
|------------|-----------|-----------|-----------|-----------|-----------|-------------|
| 사용자     | user      | character | 0         | 0         | 5         | 0.17        |
| 아이템     | item      | character | 0         | 0         | 10        | 0.33        |
| 키워드     | keyword   | character | 0         | 0         | 10        | 0.33        |
| 타임스탬프 | timestamp | integer   | 0         | 0         | 7         | 0.23        |

키워드 속성은 감성을 나타내는 긍정과 부정 단어 각각 5개씩 10개의 값을 가지는 데이터입니다.

키워드 비율

| 범주        | 빈도 | 비율(%) | 순위 |
|-------------|------|---------|------|
| excellent   | 7    | 23.33   | 1    |
| sadness     | 5    | 16.67   | 2    |
| enthusiasm  | 3    | 10      | 3    |
| optimistic  | 3    | 10      | 3    |
| superior    | 3    | 10      | 3    |
| wonderful   | 3    | 10      | 3    |
| concern     | 2    | 6.67    | 7    |
| hesitation  | 2    | 6.67    | 7    |
| bad         | 1    | 3.33    | 9    |
| complainant | 1    | 3.33    | 9    |

**2.3.2 예제 코드 실행해보기**

앞서 "데이터셋 살펴보기"에서는 각 데이터 파일의 구조 및 속성에 대해 살펴보았습니다. 이제부터는 데이터 파일과 예제 코드를 사용하여 각 데이터 파일의 구조 및 속성에 대해 한번 더 확인해 볼 것입니다.

**2.3.2.1 예제 코드 살펴보기**

여기에서는 데이터 파일을 읽어 들여 확인하기 위해 JUnit으로 작성된 예제 클래스의 소스 코드를 살펴봅니다. 다음은 예제 데이터셋을 확인하기 위한 DatasetPrepareTest 테스트 클래스의 r4tingsLoadAndSave 테스트 메서드입니다.

DatasetPrepareTest.java

```java
01:	package com.r4tings.recommender.examples.ch02;
02:	
03:	⋮
04:	- 생략 - 
05:	⋮
06:	
07:	@Slf4j
08:	public class DatasetPrepareTest extends AbstractSparkTests {
09:	
10:	⋮
11:	- 생략 - 
12:	⋮
13:	
14:	  @ParameterizedTest
15:	  @CsvSource({
16:	    "dataset/r4tings/items.csv   , true",
17:	    "dataset/r4tings/ratings.csv , true",
18:	    "dataset/r4tings/keywords.csv, true",
19:	  })
20:	  public void r4tingsLoadAndSave(String csvPath, Boolean parquetSave) {
21:	
22:	    Map<String, String> options =
23:	        Stream.of(
24:	                new SimpleEntry<>("header", "true"),
25:	                new SimpleEntry<>("inferSchema", "true"),
26:	                new SimpleEntry<>("ignoreLeadingWhiteSpace", "true"),
27:	                new SimpleEntry<>("ignoreTrailingWhiteSpace", "true"))
28:	            .collect(Collectors.toMap(SimpleEntry::getKey, SimpleEntry::getValue));
29:	
30:	    Dataset<Row> csvDS = spark.read().options(options).csv(csvPath);
31:	
32:	    log.info("count: {}", csvDS.count());
33:	    csvDS.schema().printTreeString();
34:	    csvDS.show();
35:	
36:	    String parquetPath = csvPath.replace("csv", "parquet");
37:	    if (parquetSave) {
38:	      csvDS.repartition(1).write().mode(SaveMode.Ignore).parquet(parquetPath);
39:	
40:	      assertEquals(0, csvDS.except(spark.read().load(parquetPath)).count());
41:	    }
42:	  }
43:	
44:	}
```

소스 코드에서 볼 수 있듯이 대부분 코드는 테스트를 처리하기 위한 것으로 기본 흐름은 매우 단순합니다. 먼저 ❶ 매개변수를 바꿔가면서 실행하고 결과를 확인하기 위한 CSV 형식의 인자 목록을 설정합니다(10\~14행). 반복 실행되는 r4tingsLoadAndSave 메서드에서는 테스트 인자들을 매개변수로 받습니다. 다음으로 ❷ CSV 형식의 파일을 읽어 들이기 위한 옵션을 설정하고(17\~23행) ❸ Dataset\<Row\> 유형으로 CSV 파일을 읽어 들입니다(25행).

다음으로 ❹ 읽어 들인 Dataset의 기본 정보들을 출력합니다(27\~29행) ❺ parquetSave 매개변수가 true인 경우 읽어 들인 데이터를 Parquet 파일로 저장합니다(33행). 마지막으로 ❻ CSV 파일을 읽어 들인 Dataset과 저장된 Parquet 파일을 읽어 들인 Dataset의 차집합한 결과의 수가 0인지 비교 확인합니다(35행).

**2.3.2.2 실행 결과 확인하기**

여기에서는 앞서 살펴본 테스트 클래스인 DatasetPrepareTest 클래스의 테스트 메서드인 r4tingsLoadAndSave 실행 결과를 살펴봅니다. 다음과 같이 명령 줄 인터페이스(CLI, Command line interface)에서 빌드 도구인 Gradle Wrapper로 DatasetPrepareTest 클래스의 테스트 메서드인 r4tingsLoadAndSave를 실행해 봅니다.

```
C:\\GitHub\\r4tings-recommender-examples\>gradlew clean test \--tests com.r4tings.recommender.examples.ch02.DatasetPrepareTest.r4tingsLoadAndSave
```

테스트 메서드가 실행되면 직접 계산하기에서 다룬 결과를 확인하기 위해 설정한 테스트 인자 목록을 테스트 메서드의 매개변수에 대입해가며 반복 실행되어 결과가 출력됩니다.

```java
@ParameterizedTest
@CsvSource({
  "dataset/r4tings/items.csv   , true",
  "dataset/r4tings/ratings.csv , true",
  "dataset/r4tings/keywords.csv, true",
})
```

다음은 반복 실행 테스트를 위한 테스트 인자 목록입니다

테스트 인자 목록

| CSV파일 경로                 | Parquet 저장 여부 |
|------------------------------|-------------------|
| dataset/r4tings/items.csv    | true              |
| dataset/r4tings/ratings.csv  | true              |
| dataset/r4tings/keywords.csv | true              |

예제 코드를 실행 후 출력된 결과 중 주요 부분은 다음과 같습니다.

```
01:	C:\GitHub\r4tings-workbook>gradlew clean test --tests com.r4tings.recommender.workbook.ch02.DatasetPrepareTest.r4tingsLoadAndSave
02:	⋮
03:	- 생략 - 
04:	⋮
05:	DatasetPrepareTest > [1] dataset/r4tings/items.csv, false STANDARD_OUT
06:	    [INFO ] c.r.r.workbook.ch02.DatasetPrepareTest.r4tingsLoadAndSave 131 count: 10
07:	    root
08:	     |-- item: string (nullable = true)
09:	     |-- label: string (nullable = true)
10:	
11:	    +----+------+
12:	    |item| label|
13:	    +----+------+
14:	    |  i1|Item A|
15:	    |  i2|Item B|
16:	    |  i3|Item C|
17:	    |  i4|Item D|
18:	    |  i5|Item E|
19:	    |  i6|Item F|
20:	    |  i7|Item G|
21:	    |  i8|Item H|
22:	    |  i9|Item I|
23:	    | i10|Item J|
24:	    +----+------+
25:	
26:	
27:	DatasetPrepareTest > [1] dataset/r4tings/items.csv, false PASSED
28:	
29:	DatasetPrepareTest > [2] dataset/r4tings/ratings.csv, false STANDARD_OUT
30:	    [INFO ] c.r.r.workbook.AbstractSparkTests.setUp 59 [2] dataset/r4tings/ratings.csv, false
31:	    [INFO ] c.r.r.workbook.ch02.DatasetPrepareTest.r4tingsLoadAndSave 131 count: 30
32:	    root
33:	     |-- user: string (nullable = true)
34:	     |-- item: string (nullable = true)
35:	     |-- rating: double (nullable = true)
36:	     |-- timestamp: integer (nullable = true)
37:	
38:	    +----+----+------+----------+
39:	    |user|item|rating| timestamp|
40:	    +----+----+------+----------+
41:	    |  u1|  i1|   0.5|1546300800|
42:	    |  u1|  i2|   5.0|1546300800|
43:	    |  u1|  i3|   1.0|1546300800|
44:	    |  u1|  i6|   3.0|1546300800|
45:	    |  u1|  i7|   3.5|1577836799|
46:	    |  u1|  i9|   5.0|1577836799|
47:	    |  u1| i10|   2.5|1546300800|
48:	    |  u2|  i1|   3.0|1577836799|
49:	    |  u2|  i2|   2.0|1577836799|
50:	    |  u2|  i3|   3.5|1577836800|
51:	    |  u2|  i4|   2.0|1577836800|
52:	    |  u2|  i5|   4.0|1577836800|
53:	    |  u2|  i7|   4.0|1577836800|
54:	    |  u2| i10|   1.0|1577836799|
55:	    |  u3|  i2|   3.5|1577836800|
56:	    |  u3|  i3|   1.0|1609459199|
57:	    |  u3|  i4|   3.5|1609459199|
58:	    |  u3|  i5|   4.0|1609459199|
59:	    |  u3|  i6|   1.0|1609459199|
60:	    |  u3|  i9|   3.5|1609459199|
61:	    +----+----+------+----------+
62:	    only showing top 20 rows
63:	
64:	
65:	DatasetPrepareTest > [2] dataset/r4tings/ratings.csv, false PASSED
66:	
67:	DatasetPrepareTest > [3] dataset/r4tings/keywords.csv, false STANDARD_OUT
68:	    [INFO ] c.r.r.workbook.AbstractSparkTests.setUp 59 [3] dataset/r4tings/keywords.csv, false
69:	    [INFO ] c.r.r.workbook.ch02.DatasetPrepareTest.r4tingsLoadAndSave 131 count: 30
70:	    root
71:	     |-- user: string (nullable = true)
72:	     |-- item: string (nullable = true)
73:	     |-- keyword: string (nullable = true)
74:	     |-- timestamp: integer (nullable = true)
75:	
76:	    +----+----+-----------+----------+
77:	    |user|item|    keyword| timestamp|
78:	    +----+----+-----------+----------+
79:	    |  u1|  i1| enthusiasm|1546300800|
80:	    |  u1|  i3|  excellent|1609459199|
81:	    |  u1|  i8|  excellent|1577836799|
82:	    |  u2|  i1|  excellent|1546300800|
83:	    |  u2|  i1| optimistic|1546300800|
84:	    |  u2|  i2|   superior|1577836799|
85:	    |  u2|  i3| enthusiasm|1609459200|
86:	    |  u2|  i3|  excellent|1609459200|
87:	    |  u2|  i5|    concern|1577836800|
88:	    |  u2|  i6| hesitation|1577836800|
89:	    |  u2|  i7| enthusiasm|1577836800|
90:	    |  u2|  i7|  excellent|1609459199|
91:	    |  u2|  i7|    sadness|1609459199|
92:	    |  u2| i10|        bad|1625097599|
93:	    |  u2| i10|  excellent|1625097599|
94:	    |  u2| i10| hesitation|1609459200|
95:	    |  u2| i10|    sadness|1625097599|
96:	    |  u3|  i1|   superior|1546300800|
97:	    |  u3|  i2|  wonderful|1577836799|
98:	    |  u3|  i3|complainant|1609459200|
99:	    +----+----+-----------+----------+
100:	    only showing top 20 rows
101:	
102:	
103:	DatasetPrepareTest > [3] dataset/r4tings/keywords.csv, false PASSED
104:	⋮
105:	- 생략 - 
106:	⋮
```

이 실행 결과에서 볼 수 있듯이 설정한 테스트 인자 목록에 따라 예상대로 테스트 케이스가 성공적으로 종료(PASSED)되었음을 확인할 수 있습니다. 또한 실행 결과는 예제 데이터셋을 쉽게 확인하기 위해 처리 과정에서 파생된 상세 출력 정보도 함께 보여주고 있습니다.

**2.3.2.3 R 패키지로 확인해보기**

다음은 R 패키지를 이용하여 데이터 파일을 읽어들여 확인하기 위해 작성된 R 스크립트입니다.

**DatasetPrepareTest.R**

```r
01:	⋮
02:	- 생략 - 
03:	⋮
04:	###################
05:	# r4tings dataset # 
06:	###################
07:	
08:	system.time(
09:	  r4_items.dt <- 
10:	    fread(
11:	      "r4tings/items.csv", 
12:	      verbose = FALSE, 
13:	      encoding = "UTF-8")
14:	)
15:	
16:	r4_items.dt
17:	
18:	dlookr::diagnose(r4_items.dt)
19:	
20:	# r4_items.dt %>% diagnose_report(output_format = "html")
21:	
22:	system.time(
23:	  r4_ratings.dt <-
24:	    fread(
25:	      "r4tings/ratings.csv",
26:	      verbose = FALSE,
27:	      encoding = "UTF-8"
28:	    )
29:	)
30:	
31:	r4_ratings.dt
32:	
33:	dlookr::diagnose(r4_ratings.dt)
34:	
35:	# r4_ratings.dt %>% diagnose_report(output_format = "html")
36:	
37:	system.time(
38:	  r4_keywords.dt <-
39:	    fread(
40:	      "r4tings/keywords.csv",
41:	      verbose = FALSE,
42:	      encoding = "UTF-8"
43:	      )
44:	)
45:	
46:	r4_keywords.dt
47:	
48:	dlookr::diagnose(r4_keywords.dt)
49:	
50:	# r4_keywords.dt %>% diagnose_report(output_format = "html")
```

이 R 스크립트는 데이터 파일을 읽어 들이고 데이터를 확인하기 위한 방법을 설명합니다. 소스 코드에서 볼 수 있듯이 기본 흐름은 매우 단순합니다. 먼저 ❶ data.table 패키지의 fread 함수를 이용하여 CSV 유형의 도서 데이터를 읽어 들이고 (08행) ❷ 읽어 들인 평점 데이터를 출력합니다(16행). 다음으로 ❸ 아이템 데이터를 전달하여 dlookr 패키지의 diagnose 함수를 사용하여 변수의 타입, 결측값, 고유값을 출력합니다(18행). 평점 데이터(❹❺❻) 와 키워드 데이터(❼❽❾)도 같은 방식으로 결과를 확인합니다.

R 스크립트를 실행 후 출력된 결과는 다음과 같습니다.

```r
01:	>
02:	> ###################
03:	> # r4tings dataset # 
04:	> ###################
05:	>
06:	> system.time(
07:	+   r4_items.dt <-
08:	+     fread(
09:	+       "r4tings/items.csv",
10:	+       verbose = FALSE,
11:	+       encoding = "UTF-8")
12:	+ )
13:	 사용자  시스템 elapsed
14:	      0       0       0
15:	>
16:	> r4_items.dt
17:	    item  label
18:	 1:   i1 Item A
19:	 2:   i2 Item B
20:	 3:   i3 Item C
21:	 4:   i4 Item D
22:	 5:   i5 Item E
23:	 6:   i6 Item F
24:	 7:   i7 Item G
25:	 8:   i8 Item H
26:	 9:   i9 Item I
27:	10:  i10 Item J
28:	>
29:	> dlookr::diagnose(r4_items.dt)
30:	# A tibble: 2 x 6
31:	  variables types     missing_count missing_percent unique_count unique_rate
32:	  <chr>     <chr>             <int>           <dbl>        <int>       <dbl>
33:	1 item      character             0               0           10           1
34:	2 label     character             0               0           10           1
35:	>
36:	> # r4_items.dt %>% diagnose_report(output_format = "html")
37:	>
38:	> system.time(
39:	+   r4_ratings.dt <-
40:	+     fread(
41:	+       "r4tings/ratings.csv",
42:	+       verbose = FALSE,
43:	+       encoding = "UTF-8"
44:	+     )
45:	+ )
46:	 사용자  시스템 elapsed
47:	      0       0       0
48:	>
49:	> r4_ratings.dt
50:	    user item rating  timestamp
51:	 1:   u1   i1    0.5 1546300800
52:	 2:   u1   i2    5.0 1546300800
53:	 3:   u1   i3    1.0 1546300800
54:	 4:   u1   i6    3.0 1546300800
55:	 5:   u1   i7    3.5 1577836799
56:	 6:   u1   i9    5.0 1577836799
57:	 7:   u1  i10    2.5 1546300800
58:	 8:   u2   i1    3.0 1577836799
59:	 9:   u2   i2    2.0 1577836799
60:	10:   u2   i3    3.5 1577836800
61:	11:   u2   i4    2.0 1577836800
62:	12:   u2   i5    4.0 1577836800
63:	13:   u2   i7    4.0 1577836800
64:	14:   u2  i10    1.0 1577836799
65:	15:   u3   i2    3.5 1577836800
66:	16:   u3   i3    1.0 1609459199
67:	17:   u3   i4    3.5 1609459199
68:	18:   u3   i5    4.0 1609459199
69:	19:   u3   i6    1.0 1609459199
70:	20:   u3   i9    3.5 1609459199
71:	21:   u4   i1    3.0 1609459200
72:	22:   u4   i2    5.0 1609459200
73:	23:   u4   i4    0.5 1609459200
74:	24:   u4   i6    3.5 1609459200
75:	25:   u4   i8    3.5 1609459200
76:	26:   u4   i9    4.5 1625097599
77:	27:   u5   i2    3.0 1625097599
78:	28:   u5   i3    4.0 1625097599
79:	29:   u5   i6    2.5 1625097599
80:	30:   u5   i7    4.0 1625097599
81:	    user item rating  timestamp
82:	>
83:	> dlookr::diagnose(r4_ratings.dt)
84:	# A tibble: 4 x 6
85:	  variables types     missing_count missing_percent unique_count unique_rate
86:	  <chr>     <chr>             <int>           <dbl>        <int>       <dbl>
87:	1 user      character             0               0            5       0.167
88:	2 item      character             0               0           10       0.333
89:	3 rating    numeric               0               0            9       0.3
90:	4 timestamp integer               0               0            6       0.2
91:	>
92:	> # r4_ratings.dt %>% diagnose_report(output_format = "html")
93:	>
94:	> system.time(
95:	+   r4_keywords.dt <-
96:	+     fread(
97:	+       "r4tings/keywords.csv",
98:	+       verbose = FALSE,
99:	+       encoding = "UTF-8"
100:	+       )
101:	+ )
102:	 사용자  시스템 elapsed
103:	      0       0       0
104:	>
105:	> r4_keywords.dt
106:	    user item     keyword  timestamp
107:	 1:   u1   i1  enthusiasm 1546300800
108:	 2:   u1   i3   excellent 1609459199
109:	 3:   u1   i8   excellent 1577836799
110:	 4:   u2   i1   excellent 1546300800
111:	 5:   u2   i1  optimistic 1546300800
112:	 6:   u2   i2    superior 1577836799
113:	 7:   u2   i3  enthusiasm 1609459200
114:	 8:   u2   i3   excellent 1609459200
115:	 9:   u2   i5     concern 1577836800
116:	10:   u2   i6  hesitation 1577836800
117:	11:   u2   i7  enthusiasm 1577836800
118:	12:   u2   i7   excellent 1609459199
119:	13:   u2   i7     sadness 1609459199
120:	14:   u2  i10         bad 1625097599
121:	15:   u2  i10   excellent 1625097599
122:	16:   u2  i10  hesitation 1609459200
123:	17:   u2  i10     sadness 1625097599
124:	18:   u3   i1    superior 1546300800
125:	19:   u3   i2   wonderful 1577836799
126:	20:   u3   i3 complainant 1609459200
127:	21:   u3   i4     concern 1577836799
128:	22:   u3   i4   excellent 1577836799
129:	23:   u3   i7     sadness 1609459199
130:	24:   u3   i7   wonderful 1609459199
131:	25:   u3  i10     sadness 1625097599
132:	26:   u4   i5   wonderful 1577836800
133:	27:   u4   i9  optimistic 1609459200
134:	28:   u5   i1    superior 1546300800
135:	29:   u5   i6  optimistic 1577836800
136:	30:   u5  i10     sadness 1625097599
137:	    user item     keyword  timestamp
138:	>
139:	> dlookr::diagnose(r4_keywords.dt)
140:	# A tibble: 4 x 6
141:	  variables types     missing_count missing_percent unique_count unique_rate
142:	  <chr>     <chr>             <int>           <dbl>        <int>       <dbl>
143:	1 user      character             0               0            5       0.167
144:	2 item      character             0               0           10       0.333
145:	3 keyword   character             0               0           10       0.333
146:	4 timestamp integer               0               0            6       0.2
147:	>
148:	> # r4_keywords.dt %>% diagnose_report(output_format = "html")
149:	>
```

이 실행 결과에서 볼 수 있듯이 ❶ CSV 유형의 아이템 데이터를 읽어 들인 경과시간, ❷ 읽어 들인 아이템 데이터의 출력 결과, ❸ 아이템 데이터의 품질 진단 결과를 확인할 수 있습니다. 평점 데이터(❹❺❻) 와 키워드 데이터(❼❽❾)도 같은 방식으로 확인합니다.