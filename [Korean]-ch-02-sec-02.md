**2.2 무비렌즈 데이터셋**

무비렌즈(MovieLens) 데이터셋은 미국 미네소타 대학의 GroupLens 연구 그룹이 운영하고 있는 영화 추천 서비스인 MovieLens 사이트에서 수집한 데이터셋입니다.

- MovieLens 사이트 -- <https://movielens.org/>
- MovieLens Latest Datasets -- <https://grouplens.org/datasets/movielens/latest/>

2018년 9월26일에 작성된 무비렌즈 최신 데이터셋(ml-latest)은 1995년 1월 9일부터 2018년 9월 26일까지 최소 1편의 영화를 평가한 283,228명의 익명 사용자가 58,098편의 영화에 대하여 평가한 1부터 5 사이의 평점 27,753,444개와 태깅된 텍스트 1,108,997개가 포함되어 있는 다음 3개의 파일을 포함하고 있습니다.

- movies.csv -- 영화 데이터

- ratings.csv -- 평점 데이터

- tags.csv -- 태그 데이터

**2.2.1 데이터셋 살펴보기**

여기에서는 데이터셋을 가져오기 위해 사용하는 각 CSV 파일의 구조 및 속성에 대해 살펴봅니다.

**2.2.1.1 영화 데이터**

영화 데이터를 포함하는 movies.csv 파일의 구조에 대해 살펴봅니다. movies.csv 파일은 일반적인 CSV 파일로 쉼표(Comma)로 각 속성을 구분하고 있으며 식별자인 영화 ID(movieId), 제목(title), 장르(genres)의 3개 속성 정보를 포함하는 58,098행으로 구성되어 있습니다. CSV 파일의 첫 번째 행은 평점 데이터의 속성을 나타내는 헤더 행이고, 헤더 행 다음의 각 행은 한 편의 영화를 나타내고 있습니다.

다음은 movies.csv 파일의 일부를 보여주고 있습니다.

```csv
movieId,title,genres
1,Toy Story (1995),Adventure|Animation|Children|Comedy|Fantasy
2,Jumanji (1995),Adventure|Children|Fantasy
3,Grumpier Old Men (1995),Comedy|Romance
4,Waiting to Exhale (1995),Comedy|Drama|Romance
5,Father of the Bride Part II (1995),Comedy
```

영화 데이터의 모든 속성에 대한 품질 진단

| 명칭   | 속성    | 유형      | 결측치(n) | 결측치(%) | 고유치(n) | 고유치(n/N) |
|--------|---------|-----------|-----------|-----------|-----------|-------------|
| 영화ID | movieId | integer   | 0         | 0         | 58,098    | 1           |
| 제목   | title   | character | 0         | 0         | 58,020    | 1           |
| 장르   | genres  | character | 0         | 0         | 1,643     | 0.03        |

**2.2.1.2 평점 데이터**

평점 데이터를 포함하는 ratings.csv 파일의 구조에 대해 살펴봅니다. ratings.csv 파일은 일반적인 CSV 파일로 쉼표(Comma)로 각 속성을 구분하고 있으며 식별자인 사용자ID(userId)와 영화ID(movieId), 평점(rating[),]{.mark} [1970년 1월 1일 0시부터 경과 시간을 초로 환산해 나타낸 타임스탬프(timestamp)]{.mark}의 4개 속성 정보를 포함하는 27,753,444행으로 구성되어 있습니다. CSV 파일의 첫 번째 행은 평점 데이터의 속성을 나타내는 헤더 행이고, 헤더 행 다음의 각 행은 한 명의 사용자가 한 편의 영화에 매긴 평점을 나타내고 있습니다.

다음은 ratings.csv 파일의 일부를 보여주고 있습니다.


```csv
userId,movieId,rating,timestamp
1,307,3.5,1256677221
1,481,3.5,1256677456
1,1091,1.5,1256677471
1,1257,4.5,1256677460
1,1449,4.5,1256677264
```

평점 데이터의 모든 속성에 대한 품질 진단 결과, 특이 사항은 없습니다. 여기에서는 결측치(Missing Value)에 대한 확인만 진행하며 데이터의 품질을 향상하기 위한 데이터 전처리(Data Preprocessing)는 진행하지 않습니다.

평점 데이터의 모든 속성에 대한 품질 진단

| 명칭       | 속성      | 유형    | 결측치(n) | 결측치(%) | 고유치(n)  | 고유치(n/N) |
|------------|-----------|---------|-----------|-----------|------------|-------------|
| 사용자ID   | userId    | integer | 0         | 0         | 283,228    | 0.01        |
| 영화ID     | movieId   | integer | 0         | 0         | 53,889     | 0           |
| 평점       | rating    | numeric | 0         | 0         | 10         | 0           |
| 타임스탬프 | timestamp | integer | 0         | 0         | 22,131,556 | 0.8         |

평점 속성은 0부터 5까지의 0.5점 단위로 증가하는 값을 가지는 데이터로 27,753,444개입니다.

0.5부터 5사이의 평점 비율

| 범주 | 빈도      | 비율(%) | 순위 |
|------|-----------|---------|------|
| 4    | 7,394,710 | 26.64   | 1    |
| 3    | 5,515,668 | 19.87   | 2    |
| 5    | 4,071,135 | 14.67   | 3    |
| 3.5  | 3,404,360 | 12.27   | 4    |
| 4.5  | 2,373,550 | 8.55    | 5    |
| 2    | 1,850,627 | 6.67    | 6    |
| 2.5  | 1,373,419 | 4.95    | 7    |
| 1    | 886,233   | 3.19    | 8    |
| 0.5  | 442,388   | 1.59    | 9    |
| 1.5  | 441,354   | 1.59    | 10   |

**2.2.1.3 태그 데이터**

태그 데이터를 포함하는 tags.csv 파일 구조에 대해 살펴봅니다. tags.csv 파일은 일반적인 CSV 파일로 쉼표(Comma)로 각 속성을 구분하고 결측치는 "NA" 문자열로 나타내고 있으며 사용자ID(userId)와 영화ID(movieId), 태그(tag), 타임스탬프(timestamp)의 4개 속성 정보를 포함하는 1,108,997행으로 구성되어 있습니다. CSV 파일의 첫 번째 행은 태그 데이터 속성을 나타내는 헤더 행이고, 헤더 행 다음의 각 행은 한 명의 사용자가 한 편의 영화에 남긴 태그를 나타내고 있습니다. 또한, 사용자는 영화에 태그를 여러 번 남길 수 있습니다

다음은 tags.csv 파일의 일부를 보여주고 있습니다.

```
userId,movieId,tag,timestamp
14,110,epic,1443148538
14,110,Medieval,1443148532
14,260,sci-fi,1442169410
14,260,space action,1442169421
14,318,imdb top 250,1442615195
```

태그 데이터의 모든 속성에 대한 품질 진단 결과, 태그(tag) 속성에 대한 결측 데이터는 16건인 것이 특이 사항으로 파악되어 결측치를 처리할 필요가 있습니다. 여기에서는 결측치(Missing Value)에 대한 확인만 진행하며 데이터의 품질을 향상하기 위한 데이터 전처리(Data Preprocessing)는 진행하지 않습니다.

표2-7. 도서 데이터의 모든 속성에 대한 품질 진단

| 명칭       | 속성      | 유형      | 결측치(n) | 결측치(%) | 고유치(n) | 고유치(n/N) |
|------------|-----------|-----------|-----------|-----------|-----------|-------------|
| 출판사     | userId    | integer   | 0         | 0         | 19325     | 0.017       |
| 사용자ID   | movieId   | integer   | 0         | 0         | 45981     | 0.041       |
| 태그       | tag       | character | 16        | 0         | 74712     | 0.067       |
| 타임스탬프 | timestamp | integer   | 0         | 0         | 911869    | 0.822       |


**2.2.2 예제 코드 실행해보기**

앞서 "데이터셋 살펴보기"에서는 각 데이터 파일의 구조 및 속성에 대해 살펴보았습니다. 이제부터는 데이터 파일과 예제 코드를 사용하여 각 데이터 파일의 구조 및 속성에 대해 한번 더 확인해 볼 것입니다.

**2.2.2.1 예제 코드 살펴보기**

여기에서는 데이터 파일을 읽어 들여 확인하기 위해 JUnit으로 작성된 예제 클래스의 소스 코드를 살펴봅니다. 다음은 예제 데이터셋을 확인하기 위한 DatasetPrepareTest 테스트 클래스의 movieLensDataset 테스트 메서드입니다.

DatasetPrepareTest**.java**

```java
01:	package  com.r4tings.recommender.examples.ch02;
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
14:	@ParameterizedTest
15:	  @CsvSource({
16:	    "dataset/MovieLens/ml-latest/movies.csv , true",
17:	    "dataset/MovieLens/ml-latest/ratings.csv, true",
18:	    "dataset/MovieLens/ml-latest/tags.csv   , true",
19:	  })
20:	  public void movieLensDataset(String csvPath, Boolean parquetSave) {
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

소스 코드에서 볼 수 있듯이 대부분의 코드는 테스트 처리를 위한 것으로 기본 흐름은 매우 단순합니다. 먼저 ❶ 매개변수를 바꿔가면서 실행하고 결과를 확인하기 위한 CSV 형식의 인자 목록을 설정합니다(10\~14행). 반복 실행되는 r4tingsDataset 메서드에서는 테스트 인자들을 매개변수로 받습니다.

다음으로 ❷ CSV 형식의 파일을 읽어 들이기 위한 옵션을 설정하고(17\~23행) ❸ Dataset\<Row\> 유형으로 CSV 파일을 읽어 들입니다(25행). 다음으로 ❹ 읽어 들인 Dataset의 기본 정보들을 출력합니다(27\~29행) ❺ parquetSave 매개변수가 true인 경우 읽어들인 데이터를 Parquet 파일로 저장합니다(33행). 마지막으로 ❻ CSV 파일을 읽어 들인 Dataset과 저장된 Parquet 파일을 읽어 들인 Dataset의 차집합한 결과의 수가 0인지 비교 확인합니다(35행).

**2.2.2.2 실행 결과 확인하기**

여기에서는 앞서 살펴본 테스트 클래스인 DatasetPrepareTest 클래스의 테스트 메서드인 movieLensDataset 실행 결과를 살펴봅니다. 다음과 같이 명령 줄 인터페이스(CLI, Command line interface)에서 빌드 도구인 Gradle Wrapper로 DatasetPrepareTest 클래스의 테스트 메서드인 movieLensDataset를 실행해 봅니다.

```
C:\\GitHub\\r4tings-recommender-examples\>gradlew clean test \--tests com.r4tings.recommender.examples.ch02.DatasetPrepareTest.movieLensDataset
```

테스트 메서드가 실행되면 직접 계산하기에서 다룬 결과를 확인하기 위해 설정한 테스트 인자 목록을 테스트 메서드의 매개변수에 대입해가며 반복 실행되어 결과가 출력됩니다.

```
@ParameterizedTest
@CsvSource({
  "dataset/MovieLens/ml-latest/movies.csv , true",
  "dataset/MovieLens/ml-latest/ratings.csv, true",
  "dataset/MovieLens/ml-latest/tags.csv   , true",
})
```

다음은 반복 실행 테스트를 위한 테스트 인자 목록입니다.

테스트 인자 목록

| CSV 파일 경로                           | Parquet 저장 여부 |
|-----------------------------------------|-------------------|
| dataset/MovieLens/ml-latest/movies.csv  | true              |
| dataset/MovieLens/ml-latest/ratings.csv | true              |
| dataset/MovieLens/ml-latest/tags.csv    | true              |


예제 코드를 실행 후 출력된 결과 중 주요 부분은 다음과 같습니다.

```
01:	PS C:\r4tings\r4tings-recommender> ./gradlew :recommender-examples:test --tests com.r4tings.recommender.examples.ch02.DatasetPrepareTest.movieLensDataset
02:	⋮
03:	- 생략 - 
04:	⋮
05:	DatasetPrepareTest > [1] dataset/MovieLens/ml-latest/movies.csv, false STANDARD_OUT
06:	    [INFO ] c.r.r.examples.ch02.DatasetPrepareTest.movieLensDataset 99 count: 58098
07:	    root
08:	     |-- movieId: integer (nullable = true)
09:	     |-- title: string (nullable = true)
10:	     |-- genres: string (nullable = true)
11:	
12:	    +-------+--------------------+--------------------+
13:	    |movieId|               title|              genres|
14:	    +-------+--------------------+--------------------+
15:	    |      1|    Toy Story (1995)|Adventure|Animati...|
16:	    |      2|      Jumanji (1995)|Adventure|Childre...|
17:	    |      3|Grumpier Old Men ...|      Comedy|Romance|
18:	    |      4|Waiting to Exhale...|Comedy|Drama|Romance|
19:	    |      5|Father of the Bri...|              Comedy|
20:	    |      6|         Heat (1995)|Action|Crime|Thri...|
21:	    |      7|      Sabrina (1995)|      Comedy|Romance|
22:	    |      8| Tom and Huck (1995)|  Adventure|Children|
23:	    |      9| Sudden Death (1995)|              Action|
24:	    |     10|    GoldenEye (1995)|Action|Adventure|...|
25:	    |     11|American Presiden...|Comedy|Drama|Romance|
26:	    |     12|Dracula: Dead and...|       Comedy|Horror|
27:	    |     13|        Balto (1995)|Adventure|Animati...|
28:	    |     14|        Nixon (1995)|               Drama|
29:	    |     15|Cutthroat Island ...|Action|Adventure|...|
30:	    |     16|       Casino (1995)|         Crime|Drama|
31:	    |     17|Sense and Sensibi...|       Drama|Romance|
32:	    |     18|   Four Rooms (1995)|              Comedy|
33:	    |     19|Ace Ventura: When...|              Comedy|
34:	    |     20|  Money Train (1995)|Action|Comedy|Cri...|
35:	    +-------+--------------------+--------------------+
36:	    only showing top 20 rows
37:	
38:	
39:	DatasetPrepareTest > [1] dataset/MovieLens/ml-latest/movies.csv, false PASSED
40:	
41:	DatasetPrepareTest > [2] dataset/MovieLens/ml-latest/ratings.csv, false STANDARD_OUT
42:	    [INFO ] c.r.r.examples.AbstractSparkTests.setUp 59 [2] dataset/MovieLens/ml-latest/ratings.csv, false
43:	    [INFO ] c.r.r.examples.ch02.DatasetPrepareTest.movieLensDataset 99 count: 27753444
44:	    root
45:	     |-- userId: integer (nullable = true)
46:	     |-- movieId: integer (nullable = true)
47:	     |-- rating: double (nullable = true)
48:	     |-- timestamp: integer (nullable = true)
49:	
50:	    +------+-------+------+----------+
51:	    |userId|movieId|rating| timestamp|
52:	    +------+-------+------+----------+
53:	    |     1|    307|   3.5|1256677221|
54:	    |     1|    481|   3.5|1256677456|
55:	    |     1|   1091|   1.5|1256677471|
56:	    |     1|   1257|   4.5|1256677460|
57:	    |     1|   1449|   4.5|1256677264|
58:	    |     1|   1590|   2.5|1256677236|
59:	    |     1|   1591|   1.5|1256677475|
60:	    |     1|   2134|   4.5|1256677464|
61:	    |     1|   2478|   4.0|1256677239|
62:	    |     1|   2840|   3.0|1256677500|
63:	    |     1|   2986|   2.5|1256677496|
64:	    |     1|   3020|   4.0|1256677260|
65:	    |     1|   3424|   4.5|1256677444|
66:	    |     1|   3698|   3.5|1256677243|
67:	    |     1|   3826|   2.0|1256677210|
68:	    |     1|   3893|   3.5|1256677486|
69:	    |     2|    170|   3.5|1192913581|
70:	    |     2|    849|   3.5|1192913537|
71:	    |     2|   1186|   3.5|1192913611|
72:	    |     2|   1235|   3.0|1192913585|
73:	    +------+-------+------+----------+
74:	    only showing top 20 rows
75:	
76:	
77:	DatasetPrepareTest > [2] dataset/MovieLens/ml-latest/ratings.csv, false PASSED
78:	
79:	DatasetPrepareTest > [3] dataset/MovieLens/ml-latest/tags.csv, false STANDARD_OUT
80:	    [INFO ] c.r.r.examples.AbstractSparkTests.setUp 59 [3] dataset/MovieLens/ml-latest/tags.csv, false
81:	    [INFO ] c.r.r.examples.ch02.DatasetPrepareTest.movieLensDataset 99 count: 1108997
82:	    root
83:	     |-- userId: integer (nullable = true)
84:	     |-- movieId: integer (nullable = true)
85:	     |-- tag: string (nullable = true)
86:	     |-- timestamp: string (nullable = true)
87:	
88:	    +------+-------+--------------+----------+
89:	    |userId|movieId|           tag| timestamp|
90:	    +------+-------+--------------+----------+
91:	    |    14|    110|          epic|1443148538|
92:	    |    14|    110|      Medieval|1443148532|
93:	    |    14|    260|        sci-fi|1442169410|
94:	    |    14|    260|  space action|1442169421|
95:	    |    14|    318|  imdb top 250|1442615195|
96:	    |    14|    318|       justice|1442615192|
97:	    |    14|    480|     Dinosaurs|1443148563|
98:	    |    14|    593|psychothriller|1444014286|
99:	    |    14|   1682|    philosophy|1442615158|
100:	    |    14|   1682|  surveillance|1442615167|
101:	    |    14|   7458|          Epic|1443148675|
102:	    |    14|  95311|         Pixar|1443148494|
103:	    |    14| 117529|     dinosaurs|1443148646|
104:	    |    27|    260|classic sci-fi|1440448113|
105:	    |    27|    260| Harrison Ford|1440448123|
106:	    |    27|    260|      must see|1440448132|
107:	    |    27|    260|        sci-fi|1440448094|
108:	    |    42|  37733| disappointing|1264106059|
109:	    |    42|  37733|     overrated|1264106052|
110:	    |    42|  37733|        stupid|1264106067|
111:	    +------+-------+--------------+----------+
112:	    only showing top 20 rows
113:	
114:	
115:	DatasetPrepareTest > [3] dataset/MovieLens/ml-latest/tags.csv, false PASSED
116:	⋮
117:	- 생략 - 
118:	⋮
```

이 실행 결과에서 볼 수 있듯이 설정한 테스트 인자 목록에 따라 테스트 케이스가 성공적으로 종료(PASSED)되었음을 확인할 수 있습니다. 또한, 실행 결과는 무비렌즈 데이터셋을 쉽게 확인하기 위해 처리 과정에서 파생된 상세 출력 정보도 함께 보여주고 있습니다.

**2.2.2.3 R 패키지로 확인해보기**

다음은 R 패키지를 이용하여 데이터 파일을 읽어 들여 확인하기 위해 작성된 R 스크립트입니다.

DatasetPrepareTest.R

```r
01:	⋮
02:	- 생략 - 
03:	⋮
04:	#####################
05:	# MovieLens dataset #
06:	#####################
07:	
08:	system.time(
09:	  ml_movies.dt <-
10:	    fread(
11:	      "MovieLens/ml-latest/movies.csv",
12:	      verbose = FALSE,
13:	      encoding = "UTF-8"
14:	    )
15:	) 
16:	
17:	ml_movies.dt
18:	
19:	dlookr::diagnose(ml_movies.dt)
20:	
21:	# ml_movies.dt %>% diagnose_report(output_format = "html")
22:	
23:	system.time(
24:	  ml_ratings.dt <-
25:	    fread(
26:	      "MovieLens/ml-latest/ratings.csv",
27:	      verbose = FALSE,
28:	      encoding = "UTF-8"
29:	    )
30:	)
31:	
32:	ml_ratings.dt
33:	
34:	dlookr::diagnose(ml_ratings.dt)
35:	
36:	# ml_ratings.dt %>% diagnose_report(output_format = "html")
37:	
38:	system.time(
39:	  ml_tags.dt <-
40:	    fread(
41:	      "MovieLens/ml-latest/tags.csv",
42:	      verbose = FALSE,
43:	      encoding = "UTF-8"
44:	    )
45:	) 
46:	
47:	ml_tags.dt
48:	
49:	dlookr::diagnose(ml_tags.dt)
50:	
51:	# ml_tags.dt %>% diagnose_report(output_format = "html")
```

이 R 스크립트는 데이터 파일을 읽어 들이고 데이터를 확인하기 위한 방법을 설명합니다. 소스 코드에서 볼 수 있듯이 기본 흐름은 매우 단순합니다. 먼저 ❶ data.table 패키지의 fread 함수를 이용하여 CSV 유형의 도서 데이터를 읽어 들이고(08행) ❷ 읽어 들인 평점 데이터를 출력합니다(16행). 다음으로 ❸ 아이템 데이터를 전달하여 dlookr 패키지의 diagnose 함수를 사용하여 변수의 타입, 결측값, 고유값을 출력합니다(18행). 평점 데이터(❹❺❻) 와 태그 데이터(❼❽❾)도 같은 방식으로 결과를 확인합니다.

R 스크립트를 실행 후 출력된 결과는 다음과 같습니다.

```r
01:	>
02:	> #####################
03:	> # MovieLens dataset # 
04:	> #####################
05:	>
06:	> system.time(
07:	+   ml_movies.dt <-
08:	+     fread(
09:	+       "MovieLens/ml-latest/movies.csv",
10:	+       verbose = FALSE,
11:	+       encoding = "UTF-8"
12:	+     )
13:	+ )
14:	 사용자  시스템 elapsed
15:	   0.03    0.01    0.01
16:	>
17:	> ml_movies.dt
18:	       movieId                                   title                                      genres
19:	    1:       1                        Toy Story (1995) Adventure|Animation|Children|Comedy|Fantasy
20:	    2:       2                          Jumanji (1995)                  Adventure|Children|Fantasy
21:	    3:       3                 Grumpier Old Men (1995)                              Comedy|Romance
22:	    4:       4                Waiting to Exhale (1995)                        Comedy|Drama|Romance
23:	    5:       5      Father of the Bride Part II (1995)                                      Comedy
24:	   ---
25:	58094:  193876                 The Great Glinka (1946)                          (no genres listed)
26:	58095:  193878 Les tribulations d'une caissiere (2011)                                      Comedy
27:	58096:  193880                Her Name Was Mumu (2016)                                       Drama
28:	58097:  193882                            Flora (2017)               Adventure|Drama|Horror|Sci-Fi
29:	58098:  193886                             Leal (2018)                          Action|Crime|Drama
30:	> 
31:	> dlookr::diagnose(ml_movies.dt)
32:	# A tibble: 3 x 6
33:	  variables types     missing_count missing_percent unique_count unique_rate
34:	  <chr>     <chr>             <int>           <dbl>        <int>       <dbl>
35:	1 movieId   integer               0               0        58098      1     
36:	2 title     character             0               0        58020      0.999 
37:	3 genres    character             0               0         1643      0.0283
38:	> 
39:	> # ml_movies.dt %>% diagnose_report(output_format = "html")
40:	> 
41:	> system.time(
42:	+   ml_ratings.dt <-
43:	+     fread(
44:	+       "MovieLens/ml-latest/ratings.csv",
45:	+       verbose = FALSE,
46:	+       encoding = "UTF-8"
47:	+     )
48:	+ )
49:	 사용자  시스템 elapsed 
50:	   1.27    0.49    0.49 
51:	> 
52:	> ml_ratings.dt
53:	          userId movieId rating  timestamp
54:	       1:      1     307    3.5 1256677221
55:	       2:      1     481    3.5 1256677456
56:	       3:      1    1091    1.5 1256677471
57:	       4:      1    1257    4.5 1256677460
58:	       5:      1    1449    4.5 1256677264
59:	      ---                                 
60:	27753440: 283228    8542    4.5 1379882795
61:	27753441: 283228    8712    4.5 1379882751
62:	27753442: 283228   34405    4.5 1379882889
63:	27753443: 283228   44761    4.5 1354159524
64:	27753444: 283228   54286    4.5 1354159718
65:	> 
66:	> dlookr::diagnose(ml_movies.dt)
67:	# A tibble: 3 x 6
68:	  variables types     missing_count missing_percent unique_count unique_rate
69:	  <chr>     <chr>             <int>           <dbl>        <int>       <dbl>
70:	1 movieId   integer               0               0        58098      1     
71:	2 title     character             0               0        58020      0.999 
72:	3 genres    character             0               0         1643      0.0283
73:	> 
74:	> # ml_movies.dt %>% diagnose_report(output_format = "html")
75:	> 
76:	> system.time(
77:	+   ml_tags.dt <-
78:	+     fread(
79:	+       "MovieLens/ml-latest/tags.csv",
80:	+       verbose = FALSE,
81:	+       encoding = "UTF-8"
82:	+     )
83:	+ )
84:	 사용자  시스템 elapsed 
85:	   0.12    0.02    0.10 
86:	> 
87:	> ml_tags.dt
88:	         userId movieId                tag  timestamp
89:	      1:     14     110               epic 1443148538
90:	      2:     14     110           Medieval 1443148532
91:	      3:     14     260             sci-fi 1442169410
92:	      4:     14     260       space action 1442169421
93:	      5:     14     318       imdb top 250 1442615195
94:	     ---                                             
95:	1108993: 283206   73017                fun 1264379059
96:	1108994: 283206   73017 homoerotic subtext 1264379058
97:	1108995: 283206   73017             pacing 1264379058
98:	1108996: 283206   73017               plot 1264379058
99:	1108997: 283221   49651 Sylvester Stallone 1168346830
100:	> 
101:	> dlookr::diagnose(ml_tags.dt)
102:	# A tibble: 4 x 6
103:	  variables types     missing_count missing_percent unique_count unique_rate
104:	  <chr>     <chr>             <int>           <dbl>        <int>       <dbl>
105:	1 userId    integer               0         0              19325      0.0174
106:	2 movieId   integer               0         0              45981      0.0415
107:	3 tag       character            16         0.00144        74712      0.0674
108:	4 timestamp integer               0         0             911869      0.822 
109:	> 
110:	> # ml_tags.dt %>% diagnose_report(output_format = "html")
111:	>  
```

이 실행 결과에서 볼 수 있듯이 ❶ CSV 유형의 아이템 데이터를 읽어 들인 경과시간, ❷ 읽어 들인 아이템 데이터의 출력 결과, ❸ 아이템 데이터의 품질 진단 결과를 확인할 수 있습니다. 평점 데이터(❹❺❻)와 태그 데이터(❼❽❾)도 같은 방식으로 확인합니다.
