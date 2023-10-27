**2.3 예제 데이터셋**

예제 데이터셋은 설명을 위해 사용되는 데이터셋입니다. 예제 데이터셋(r4tings)은 5명의 사용자가 10개의 아이템에 대하여 평가한 1부터 5 사이의 평점 30개와 태깅된 텍스트 30개가 포함되어 있는 다음 3개의 파일을 포함하고 있습니다.

- items.csv -- 아이템 데이터

- ratings.csv -- 평점 데이터

- tags.csv -- 태그 데이터

- terms.csv -- 단어 데이터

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

**2.3.1.3 태그 데이터**

태그 데이터를 포함하는 tag.csv 파일의 구조에 대해 살펴봅니다. tag.csv 파일은 일반적인 CSV 파일로 쉼표(Comma)로 각 속성을 구분하고 있으며 사용자(user)와 아이템(item), 태그(tag), 타임스탬프(timestamp)의 4개 속성 정보를 포함하는 30행으로 구성되어 있습니다. CSV 파일의 첫 번째 행은 태그데이터의 속성을 나타내는 헤더 행이고, 헤더 행 다음의 각 행은 한 명의 사용자가 하나의 아이템에 남긴 태그를 나타내고 있습니다. 또한, 사용자는 동일 아이템에 태그를 여러 번 등록할 수 있습니다.

다음은 tag.csv 파일의 일부를 보여주고 있습니다.

```csv
item, user, tag	      ,timestamp
  i1,   u1, Thriller  ,1546300800
  i1,   u2, Mystery   ,1546300800
  i1,   u2, Sci-Fi    ,1546300800
  i1,   u3, Adventure ,1546300800
  i1,   u5, Adventure ,1546300800
```

태그 데이터의 모든 속성에 대한 품질 진단 결과, 특이 사항은 없습니다.

표2-11. 태그 데이터의 모든 속성에 대한 품질 진단

| 명칭       | 속성      | 유형      | 결측치(n) | 결측치(%) | 고유치(n) | 고유치(n/N) |
|------------|-----------|-----------|-----------|-----------|-----------|-------------|
| 아이템     | item      | character | 0         | 0         | 10        | 0.33        |
| 사용자     | user      | character | 0         | 0         | 5         | 0.17        |
| 태그       | tag       | character | 0         | 0         | 10        | 0.33        |
| 타임스탬프 | timestamp | integer   | 0         | 0         | 5         | 0.17        |

태그 속성은 10개의 고유 값을 가지는 데이터입니다.

태그 비율

| 범주        | 빈도 | 비율(%) | 순위 |
|-------------|------|---------|------|
| Sci-Fi	| 7	| 23.33 | 1
| Crime 	| 5	| 16.67 | 2
| Adventure	| 3	| 10    | 3
| Fantasy	| 3	| 10    | 3
| Mystery	| 3	| 10    | 3
| Thriller	| 3	| 10    | 3
| Action	| 2	| 6.67	| 7
| Comedy	| 2	| 6.67	| 7
| Drama  	| 1	| 3.33	| 9
| Horror	| 1	| 3.33	| 9

**2.3.1.4 단어 데이터**

단어 데이터를 포함하는 terms.csv 파일의 구조에 대해 살펴봅니다. terms.csv 파일은 일반적인 CSV 파일로 쉼표(Comma)로 각 속성을 구분하고 있으며 사용자(user)와 아이템(item), 단어(term), 타임스탬프(timestamp)의 4개 속성 정보를 포함하는 30행으로 구성되어 있습니다. CSV 파일의 첫 번째 행은 태그데이터의 속성을 나타내는 헤더 행이고, 헤더 행 다음의 각 행은 한 명의 사용자가 하나의 아이템에 남긴 키워드를 나타내고 있습니다. 또한, 사용자는 동일 아이템에 키워드를 여러 번 등록할 수 있습니다.

다음은 terms.csv 파일의 일부를 보여주고 있습니다.

```csv
user, item,        term,  timestamp
  u1,   i1,  enthusiasm, 1546300800
  u2,   i1,   excellent, 1546300800
  u2,   i1,  optimistic, 1546300800
  u3,   i1,    superior, 1546300800
  u5,   i1,    superior, 1546300800
```

단어 데이터의 모든 속성에 대한 품질 진단 결과, 특이 사항은 없습니다.

표2-11. 도서 데이터의 모든 속성에 대한 품질 진단

| 명칭       | 속성      | 유형      | 결측치(n) | 결측치(%) | 고유치(n) | 고유치(n/N) |
|------------|-----------|-----------|-----------|-----------|-----------|-------------|
| 사용자     | user      | character | 0         | 0         | 5         | 0.17        |
| 아이템     | item      | character | 0         | 0         | 10        | 0.33        |
| 단어       | term      | character | 0         | 0         | 10        | 0.33        |
| 타임스탬프 | timestamp | integer   | 0         | 0         | 7         | 0.2         |

단어 속성은 감성을 나타내는 긍정과 부정 단어 각각 5개씩 10개의 값을 가지는 데이터입니다.

단어 비율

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

여기에서는 데이터 파일을 읽어 들여 확인하기 위해 JUnit으로 작성된 예제 클래스의 소스 코드를 살펴봅니다. 다음은 예제 데이터셋을 확인하기 위한 DatasetPrepareTest 테스트 클래스의 r4tingsDataset 테스트 메서드입니다.

DatasetPrepareTest.java

```java
01:	package com.r4tings.recommender.examples.ch02;
02:	⋮
03:	- 생략 - 
04:	⋮
05:	@Slf4j
06:	public class DatasetPrepareTest extends AbstractSparkTests {
07:	⋮
08:	- 생략 - 
09:	⋮
10:	  // @Disabled
11:	  @ParameterizedTest
12:	  @CsvSource({
13:	    "dataset/r4tings/items.csv   , true",
14:	    "dataset/r4tings/ratings.csv , true",
15:	    "dataset/r4tings/terms.csv   , true",
16:	    "dataset/r4tings/tags.csv    , true",
17:	  })
18:	  public void r4tingsDataset(@ConvertPathString String path, Boolean parquetSave) {
19:	
20:	    Map<String, String> options =
21:	        Stream.of(
22:	                new SimpleEntry<>("header", "true"),
23:	                new SimpleEntry<>("inferSchema", "true"),
24:	                new SimpleEntry<>("ignoreLeadingWhiteSpace", "true"),
25:	                new SimpleEntry<>("ignoreTrailingWhiteSpace", "true"))
26:	            .collect(Collectors.toMap(SimpleEntry::getKey, SimpleEntry::getValue));
27:	
28:	    Dataset<Row> csvDS = spark.read().options(options).csv(path);
29:	
30:	    log.info("count: {}", csvDS.count());
31:	    csvDS.schema().printTreeString();
32:	    csvDS.show();
33:	
34:	    if (parquetSave) {
35:	      String parquetPath = path.replace("csv", "parquet");
36:	      csvDS.repartition(1).write().mode(SaveMode.Overwrite).parquet(parquetPath);
37:	      assertEquals(0, csvDS.except(spark.read().load(parquetPath)).count());
38:	    }
39:	  }
40:	⋮
41:	- 생략 - 
42:	⋮
43:	}
```

소스 코드에서 볼 수 있듯이 대부분 코드는 테스트를 처리하기 위한 것으로 기본 흐름은 매우 단순합니다. 먼저 ❶ 매개변수를 바꿔가면서 실행하고 결과를 확인하기 위한 CSV 형식의 인자 목록을 설정합니다(10\~14행). 반복 실행되는 r4tingsDataset 메서드에서는 테스트 인자들을 매개변수로 받습니다. 다음으로 ❷ CSV 형식의 파일을 읽어 들이기 위한 옵션을 설정하고(17\~23행) ❸ Dataset\<Row\> 유형으로 CSV 파일을 읽어 들입니다(25행).

다음으로 ❹ 읽어 들인 Dataset의 기본 정보들을 출력합니다(27\~29행) ❺ parquetSave 매개변수가 true인 경우 읽어 들인 데이터를 Parquet 파일로 저장합니다(33행). 마지막으로 ❻ CSV 파일을 읽어 들인 Dataset과 저장된 Parquet 파일을 읽어 들인 Dataset의 차집합한 결과의 수가 0인지 비교 확인합니다(35행).

**2.3.2.2 실행 결과 확인하기**

여기에서는 앞서 살펴본 테스트 클래스인 DatasetPrepareTest 클래스의 테스트 메서드인 r4tingsDataset 실행 결과를 살펴봅니다. 다음과 같이 명령 줄 인터페이스(CLI, Command line interface)에서 빌드 도구인 Gradle Wrapper로 DatasetPrepareTest 클래스의 테스트 메서드인 r4tingsDataset를 실행해 봅니다.

```
./gradlew :recommender-examples:test --tests com.r4tings.recommender.examples.ch02.DatasetPrepareTest.r4tingsDataset
```

테스트 메서드가 실행되면 직접 계산하기에서 다룬 결과를 확인하기 위해 설정한 테스트 인자 목록을 테스트 메서드의 매개변수에 대입해가며 반복 실행되어 결과가 출력됩니다.

```java
@ParameterizedTest
@CsvSource({
  "dataset/r4tings/items.csv   , true",
  "dataset/r4tings/ratings.csv , true",
  "dataset/r4tings/terms.csv   , true",
  "dataset/r4tings/tags.csv    , true",
})
```

다음은 반복 실행 테스트를 위한 테스트 인자 목록입니다

테스트 인자 목록

| CSV파일 경로                 | Parquet 저장 여부 |
|------------------------------|-------------------|
| dataset/r4tings/items.csv    | true              |
| dataset/r4tings/ratings.csv  | true              |
| dataset/r4tings/tag.csv | true              |

예제 코드를 실행 후 출력된 결과 중 주요 부분은 다음과 같습니다.

```
PS C:\DEV\SCM\GitHub\r4tings-recommender> ./gradlew :recommender-examples:test --tests com.r4tings.recommender.examples.ch02.DatasetPrepareTest.r4tingsDataset
⋮     
 생략 -
⋮    
DatasetPrepareTest > r4tingsDataset(String, Boolean) > [1] dataset/r4tings/items.csv, true STANDARD_OUT
⋮     
 생략 -
⋮    
    [INFO ] c.r.r.test.AbstractSparkTests.setUp 130 spark.version: 3.5.0 core: 8 02.DatasetPrepareTest
    [INFO ] c.r.r.e.ch02.DatasetPrepareTest.r4tingsDataset 57 count: 10
    root
     |-- item: string (nullable = true)
     |-- label: string (nullable = true)

    +----+------+
    |item| label|
    +----+------+
    |  i1|Item A|
    |  i2|Item B|
    |  i3|Item C|
    |  i4|Item D|
    |  i5|Item E|
    |  i6|Item F|
    |  i7|Item G|
    |  i8|Item H|
    |  i9|Item I|
    | i10|Item J|
    +----+------+


DatasetPrepareTest > r4tingsDataset(String, Boolean) > [1] dataset/r4tings/items.csv, true PASSED

DatasetPrepareTest > r4tingsDataset(String, Boolean) > [2] dataset/r4tings/ratings.csv, true STANDARD_OUT
⋮     
 생략 -
⋮    
    [INFO ] c.r.r.test.AbstractSparkTests.setUp 130 spark.version: 3.5.0 core: 8
    [INFO ] c.r.r.e.ch02.DatasetPrepareTest.r4tingsDataset 57 count: 30
    root
     |-- item: string (nullable = true)
     |-- user: string (nullable = true)
     |-- tag: string (nullable = true)
     |-- timestamp: integer (nullable = true)

    +----+----+---------+----------+
    |item|user|      tag| timestamp|
    +----+----+---------+----------+
    |  i1|  u1| Thriller|1546300800|
    |  i1|  u2|  Mystery|1546300800|
    |  i1|  u2|   Sci-Fi|1546300800|
    |  i1|  u3|Adventure|1546300800|
    |  i1|  u5|Adventure|1546300800|
    |  i2|  u2|Adventure|1546300800|
    |  i2|  u3|  Fantasy|1577836799|
    |  i3|  u1|   Sci-Fi|1577836799|
    |  i3|  u2|   Sci-Fi|1577836799|
    |  i3|  u2| Thriller|1577836799|
    |  i3|  u3|   Horror|1577836799|
    |  i4|  u3|   Comedy|1577836799|
    |  i4|  u3|   Sci-Fi|1577836799|
    |  i5|  u2|   Comedy|1577836799|
    |  i5|  u4|  Fantasy|1609459199|
    |  i6|  u2|   Action|1609459199|
    |  i6|  u5|  Mystery|1609459199|
    |  i7|  u2|    Crime|1609459199|
    |  i7|  u2|   Sci-Fi|1609459199|
    |  i7|  u2| Thriller|1609459199|
    +----+----+---------+----------+
    only showing top 20 rows


DatasetPrepareTest > r4tingsDataset(String, Boolean) > [2] dataset/r4tings/ratings.csv, true PASSED

DatasetPrepareTest > r4tingsDataset(String, Boolean) > [3] dataset/r4tings/terms.csv, true STANDARD_OUT
⋮     
 생략 -
⋮    
    [INFO ] c.r.r.test.AbstractSparkTests.setUp 130 spark.version: 3.5.0 core: 8
    [INFO ] c.r.r.e.ch02.DatasetPrepareTest.r4tingsDataset 57 count: 30
    root
     |-- user: string (nullable = true)
     |-- item: string (nullable = true)
     |-- term: string (nullable = true)
     |-- timestamp: integer (nullable = true)

    +----+----+-----------+----------+
    |user|item|       term| timestamp|
    +----+----+-----------+----------+
    |  u1|  i1| enthusiasm|1546300800|
    |  u1|  i3|  excellent|1609459199|
    |  u1|  i8|  excellent|1577836799|
    |  u2|  i1|  excellent|1546300800|
    |  u2|  i1| optimistic|1546300800|
    |  u2|  i2|   superior|1577836799|
    |  u2|  i3| enthusiasm|1609459200|
    |  u2|  i3|  excellent|1609459200|
    |  u2|  i5|    concern|1577836800|
    |  u2|  i6| hesitation|1577836800|
    |  u2|  i7| enthusiasm|1577836800|
    |  u2|  i7|  excellent|1609459199|
    |  u2|  i7|    sadness|1609459199|
    |  u2| i10|        bad|1625097599|
    |  u2| i10|  excellent|1625097599|
    |  u2| i10| hesitation|1609459200|
    |  u2| i10|    sadness|1625097599|
    |  u3|  i1|   superior|1546300800|
    |  u3|  i2|  wonderful|1577836799|
    |  u3|  i3|complainant|1609459200|
    +----+----+-----------+----------+
    only showing top 20 rows


DatasetPrepareTest > r4tingsDataset(String, Boolean) > [3] dataset/r4tings/terms.csv, true PASSED

DatasetPrepareTest > r4tingsDataset(String, Boolean) > [4] dataset/r4tings/tags.csv, true STANDARD_OUT
⋮     
 생략 -
⋮    
    [INFO ] c.r.r.test.AbstractSparkTests.setUp 130 spark.version: 3.5.0 core: 8
    [INFO ] c.r.r.e.ch02.DatasetPrepareTest.r4tingsDataset 57 count: 30
    root
     |-- item: string (nullable = true)
     |-- user: string (nullable = true)
     |-- tag: string (nullable = true)

    +----+----+---------+
    |item|user|      tag|
    +----+----+---------+
    |  i1|  u1| Thriller|
    |  i1|  u2|  Mystery|
    |  i1|  u2|   Sci-Fi|
    |  i1|  u3|Adventure|
    |  i1|  u5|Adventure|
    |  i2|  u2|Adventure|
    |  i2|  u3|  Fantasy|
    |  i3|  u1|   Sci-Fi|
    |  i3|  u2|   Sci-Fi|
    |  i3|  u2| Thriller|
    |  i3|  u3|   Horror|
    |  i4|  u3|   Comedy|
    |  i4|  u3|   Sci-Fi|
    |  i5|  u2|   Comedy|
    |  i5|  u4|  Fantasy|
    |  i6|  u2|   Action|
    |  i6|  u5|  Mystery|
    |  i7|  u2|    Crime|
    |  i7|  u2|   Sci-Fi|
    |  i7|  u2| Thriller|
    +----+----+---------+
    only showing top 20 rows


DatasetPrepareTest > r4tingsDataset(String, Boolean) > [4] dataset/r4tings/tags.csv, true PASSED
⋮     
 생략 -
⋮    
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
38:	  r4_tags.dt <-
39:	    fread(
40:	      "r4tings/tags.csv",
41:	      verbose = FALSE,
42:	      encoding = "UTF-8"
43:	    )
44:	)
45:	
46:	r4_tags.dt
47:	
48:	dlookr::diagnose(r4_tags.dt)
49:	
50:	# r4_tags.dt %>% diagnose_report(output_format = "html")
51:	
52:	system.time(
53:	  r4_terms.dt <-
54:	    fread(
55:	      "r4tings/terms.csv",
56:	      verbose = FALSE,
57:	      encoding = "UTF-8"
58:	    )
59:	)
60:	
61:	r4_terms.dt
62:	
63:	dlookr::diagnose(r4_terms.dt)
64:	
65:	# r4_terms.dt %>% diagnose_report(output_format = "html")
66:	⋮
67:	- 생략 - 
68:	⋮
```

이 R 스크립트는 데이터 파일을 읽어 들이고 데이터를 확인하기 위한 방법을 설명합니다. 소스 코드에서 볼 수 있듯이 기본 흐름은 매우 단순합니다. 먼저 ❶ data.table 패키지의 fread 함수를 이용하여 CSV 유형의 도서 데이터를 읽어 들이고 (08행) ❷ 읽어 들인 평점 데이터를 출력합니다(16행). 다음으로 ❸ 아이템 데이터를 전달하여 dlookr 패키지의 diagnose 함수를 사용하여 변수의 타입, 결측값, 고유값을 출력합니다(18행). 평점 데이터(❹❺❻) 와 태그 데이터(❼❽❾)도 같은 방식으로 결과를 확인합니다.

R 스크립트를 실행 후 출력된 결과는 다음과 같습니다.

```r
> ###################
> # r4tings dataset # 
> ###################
> 
> system.time(
+   r4_items.dt <-
+     fread(
+       "r4tings/items.csv",
+       verbose = FALSE,
+       encoding = "UTF-8")
+ )
 사용자  시스템 elapsed 
      0       0       0 
> 
> r4_items.dt
    item  label
 1:   i1 Item A
 2:   i2 Item B
 3:   i3 Item C
 4:   i4 Item D
 5:   i5 Item E
 6:   i6 Item F
 7:   i7 Item G
 8:   i8 Item H
 9:   i9 Item I
10:  i10 Item J
> 
> dlookr::diagnose(r4_items.dt)
# A tibble: 2 x 6
  variables types     missing_count missing_percent unique_count unique_rate
  <chr>     <chr>             <int>           <dbl>        <int>       <dbl>
1 item      character             0               0           10           1
2 label     character             0               0           10           1
> 
> # r4_items.dt %>% diagnose_report(output_format = "html")
> 
> system.time(
+   r4_ratings.dt <-
+     fread(
+       "r4tings/ratings.csv",
+       verbose = FALSE,
+       encoding = "UTF-8"
+     )
+ )
 사용자  시스템 elapsed 
      0       0       0 
> 
> r4_ratings.dt
    user item rating  timestamp
 1:   u1   i1    0.5 1546300800
 2:   u1   i2    5.0 1546300800
 3:   u1   i3    1.0 1546300800
 4:   u1   i6    3.0 1546300800
 5:   u1   i7    3.5 1577836799
 6:   u1   i9    5.0 1577836799
 7:   u1  i10    2.5 1546300800
 8:   u2   i1    3.0 1577836799
 9:   u2   i2    2.0 1577836799
10:   u2   i3    3.5 1577836800
11:   u2   i4    2.0 1577836800
12:   u2   i5    4.0 1577836800
13:   u2   i7    4.0 1577836800
14:   u2  i10    1.0 1577836799
15:   u3   i2    3.5 1577836800
16:   u3   i3    1.0 1609459199
17:   u3   i4    3.5 1609459199
18:   u3   i5    4.0 1609459199
19:   u3   i6    1.0 1609459199
20:   u3   i9    3.5 1609459199
21:   u4   i1    3.0 1609459200
22:   u4   i2    5.0 1609459200
23:   u4   i4    0.5 1609459200
24:   u4   i6    3.5 1609459200
25:   u4   i8    3.5 1609459200
26:   u4   i9    4.5 1625097599
27:   u5   i2    3.0 1625097599
28:   u5   i3    4.0 1625097599
29:   u5   i6    2.5 1625097599
30:   u5   i7    4.0 1625097599
    user item rating  timestamp
> 
> dlookr::diagnose(r4_ratings.dt)
# A tibble: 4 x 6
  variables types     missing_count missing_percent unique_count unique_rate
  <chr>     <chr>             <int>           <dbl>        <int>       <dbl>
1 user      character             0               0            5       0.167
2 item      character             0               0           10       0.333
3 rating    numeric               0               0            9       0.3  
4 timestamp integer               0               0            6       0.2  
> 
> # r4_ratings.dt %>% diagnose_report(output_format = "html")
> 
> system.time(
+   r4_tags.dt <-
+     fread(
+       "r4tings/tags.csv",
+       verbose = FALSE,
+       encoding = "UTF-8"
+     )
+ )
 사용자  시스템 elapsed 
   0.00    0.01    0.01 
> 
> r4_tags.dt
    item user     tag\t  timestamp
 1:   i1   u1  Thriller 1546300800
 2:   i1   u2   Mystery 1546300800
 3:   i1   u2    Sci-Fi 1546300800
 4:   i1   u3 Adventure 1546300800
 5:   i1   u5 Adventure 1546300800
 6:   i2   u2 Adventure 1546300800
 7:   i2   u3   Fantasy 1577836799
 8:   i3   u1    Sci-Fi 1577836799
 9:   i3   u2    Sci-Fi 1577836799
10:   i3   u2  Thriller 1577836799
11:   i3   u3    Horror 1577836799
12:   i4   u3    Comedy 1577836799
13:   i4   u3    Sci-Fi 1577836799
14:   i5   u2    Comedy 1577836799
15:   i5   u4   Fantasy 1609459199
16:   i6   u2    Action 1609459199
17:   i6   u5   Mystery 1609459199
18:   i7   u2   Crime\t 1609459199
19:   i7   u2    Sci-Fi 1609459199
20:   i7   u2  Thriller 1609459199
21:   i7   u3   Crime\t 1609459200
22:   i7   u3   Fantasy 1609459200
23:   i8   u1    Sci-Fi 1609459200
24:   i9   u4   Mystery 1609459200
25:  i10   u2    Action 1609459200
26:  i10   u2   Crime\t 1609459200
27:  i10   u2   Drama\t 1625097599
28:  i10   u2    Sci-Fi 1625097599
29:  i10   u3   Crime\t 1625097599
30:  i10   u5   Crime\t 1625097599
    item user     tag\t  timestamp
> 
> dlookr::diagnose(r4_tags.dt)
# A tibble: 4 x 6
  variables   types     missing_count missing_percent unique_count unique_rate
  <chr>       <chr>             <int>           <dbl>        <int>       <dbl>
1 "item"      character             0               0           10       0.333
2 "user"      character             0               0            5       0.167
3 "tag\t"     character             0               0           10       0.333
4 "timestamp" integer               0               0            5       0.167
> 
> # r4_tags.dt %>% diagnose_report(output_format = "html")
> 
> system.time(
+   r4_terms.dt <-
+     fread(
+       "r4tings/terms.csv",
+       verbose = FALSE,
+       encoding = "UTF-8"
+     )
+ )
 사용자  시스템 elapsed 
      0       0       0 
> 
> r4_terms.dt
    user item        term  timestamp
 1:   u1   i1  enthusiasm 1546300800
 2:   u1   i3   excellent 1609459199
 3:   u1   i8   excellent 1577836799
 4:   u2   i1   excellent 1546300800
 5:   u2   i1  optimistic 1546300800
 6:   u2   i2    superior 1577836799
 7:   u2   i3  enthusiasm 1609459200
 8:   u2   i3   excellent 1609459200
 9:   u2   i5     concern 1577836800
10:   u2   i6  hesitation 1577836800
11:   u2   i7  enthusiasm 1577836800
12:   u2   i7   excellent 1609459199
13:   u2   i7     sadness 1609459199
14:   u2  i10         bad 1625097599
15:   u2  i10   excellent 1625097599
16:   u2  i10  hesitation 1609459200
17:   u2  i10     sadness 1625097599
18:   u3   i1    superior 1546300800
19:   u3   i2   wonderful 1577836799
20:   u3   i3 complainant 1609459200
21:   u3   i4     concern 1577836799
22:   u3   i4   excellent 1577836799
23:   u3   i7     sadness 1609459199
24:   u3   i7   wonderful 1609459199
25:   u3  i10     sadness 1625097599
26:   u4   i5   wonderful 1577836800
27:   u4   i9  optimistic 1609459200
28:   u5   i1    superior 1546300800
29:   u5   i6  optimistic 1577836800
30:   u5  i10     sadness 1625097599
    user item        term  timestamp
> 
> dlookr::diagnose(r4_terms.dt)
# A tibble: 4 x 6
  variables types     missing_count missing_percent unique_count unique_rate
  <chr>     <chr>             <int>           <dbl>        <int>       <dbl>
1 user      character             0               0            5       0.167
2 item      character             0               0           10       0.333
3 term      character             0               0           10       0.333
4 timestamp integer               0               0            6       0.2  
> 
> # r4_terms.dt %>% diagnose_report(output_format = "html")
> 
```

이 실행 결과에서 볼 수 있듯이 ❶ CSV 유형의 아이템 데이터를 읽어 들인 경과시간, ❷ 읽어 들인 아이템 데이터의 출력 결과, ❸ 아이템 데이터의 품질 진단 결과를 확인할 수 있습니다. 평점 데이터(❹❺❻) 와 태그 데이터(❼❽❾)도 같은 방식으로 확인합니다.