**5.5 예제 코드 실행해보기**

앞서 "직접 계산하기"에서는 예제 데이터셋의 평점 데이터를 사용하여 계산해 보았습니다. 이제부터는 평점 데이터 파일과 예제 코드를 사용하여 "직접 계산하기"의 계산 결과에 대해 한번 더 확인해 볼 것입니다.

"직접 계산하기"의 결과

<table>
    <colgroup>
        <col/>
        <col/>
        <col/>
        <col/>
        <col/>
        <col/>
        <col/>
        <col/>
    </colgroup>
    <thead>
        <tr class="header">
            <th>구분</th>
            <th>평점 예측</th>
            <th>k값</th>
            <th>최소이웃</th>
            <th>사용자</th>
            <th>아이템</th>
            <th>랭크</th>
            <th>예측평점</th>
        </tr>
    </thead>
    <tbody>
        <tr class="odd">
            <td rowspan="3">사용자 기반 추천</td>
            <td>유사도 가중 평균</td>
            <td rowspan="6">3</td>
            <td rowspan="6">2</td>
            <td rowspan="6">${i_3}$</td>
            <td rowspan="3">${i_3}$</td>
            <td>3</td>
            <td>2.825149</td>
        </tr>
        <tr class="even">
            <td>평점 평균과 유사도 평균 중심 가중 평균</td>
            <td>3</td>
            <td>1.960004</td>
        </tr>
        <tr class="odd">
            <td>평점 평균과 유사도 Z점수 가중 평균</td>
            <td>3</td>
            <td>2.1836194</td>
        </tr>
        <tr class="even">
            <td rowspan="3">아이템 기반 추천</td>
            <td>유사도 가중 평균</td>
            <td rowspan="3">${u_4}$</td>
            <td>3</td>
            <td>3.6744673</td>
        </tr>
        <tr class="odd">
            <td>평점 평균과 유사도 평균 중심 가중 평균</td>
            <td>1</td>
            <td>3.1968382</td>
        </tr>
        <tr class="even">
            <td>평점 평균과 유사도 Z점수 가중 평균</td>
            <td>1</td>
            <td>3.3887394</td>
        </tr>
    </tbody>
</table>


**5.5.1 구현 클래스 살펴보기**

먼저 예제 코드에서 사용하는 이웃 기반 협업 필터링이 구현된 KNearestNeighborsParams 클래스와 KNearestNeighbors 클래스를 살펴봅니다. KNearestNeighborsParams 클래스는 Apache Spark ML 패키지의 추상 클래스인 JavaParams 클래스를 상속받는 CommonParams 클래스를 구현하고 있는 클래스로 KNearestNeighbors 클래스의 생성자에 매개변수를 전달합니다. KNearestNeighbors 클래스는 AbstractRecommender 클래스를 상속받아 평점 데이터(사용자/아이템/평점)를 사용자 기반 또는 아이템 기반의 추천 결과로 변환하는 recommend 메서드를 구현하고 있는 협업 필터링 추천을 처리하는 추천기(Recommender)입니다.

다음 그림은 UML 클래스 다이어그램 표기법을 사용하여 KNearestNeighborsParams 클래스와 KNearestNeighbors 클래스를 클래스 다이어그램으로 나타낸 것입니다.

![Download](https://github.com/r4tings/r4tings-recommender/raw/main/recommender-examples/src/test/puml/ch05/KNearestNeighbors_Class_Diagram.svg)

**[UML 클래스 다이어그램]**

KNearestNeighborsParams 클래스는 이웃 기반 협업 필터링 추천을 위해 필요한 매개변수의 설정이나 기본값 변경이 필요한 경우에는 필요에 따라 다음 코드와 같이 빌더 패턴을 사용하여 인스턴스를 생성할
수 있습니다.

```java
KNearestNeighborsParams params =
    new KNearestNeighborsParams()
        .setGroup(Group.USER)
        .setGroupCol("user")
        .setRatingNormalizer(new MeanCenteringNormalizer())
        .setSimilarityMeasurer(new CosineSimilarityMeasurer().setCriterion(Criterion.USER))
        .setWeightedAverage(WeightedAverage.SIMPLE)
        .setK(20)
        .setMinimumNeighbors(2)
        .setVerbose(false)
        .setUserCol("user")
        .setItemCol("item")
        .setRatingCol("rating")
        .setOutputCol("score");
```

KNearestNeighborsParams 클래스의 인스턴스에 설정 가능한 매개변수는 다음과 같습니다.

주요 매개변수

| 매개변수           | 유형                     | 필수여부 | 기본값                 | 설명                                                                                                                                                                                                    |
|--------------------|--------------------------|----------|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| group              | Enum                     | Ｘ       | Group.USER             | 유사도 계산 기준을 Group 열거형 유형으로 설정(Group.USER: 사용자, Group.ITEM: 아이템)                                                                                                                   |
| groupCol           | String                   | Ｘ       | user                   | 유사도 계산 기준을 문자열로 설정(“user”: 사용자, “item”:아이템).                                                                                                                                        |
| ratingNormalizer   | RatingNormalizer         | Ｘ       | \-                     | 평점 정규화를 처리하는 RatingNormalizer 객체                                                                                                                                                            |
| similarityMeasurer | RatingSimilarityMeasurer | O        | \-                     | 유사도 계산을 처리하는 RatingSimilarityMeasurer 객체                                                                                                                                                    |
| weightedAverage    | Enum                     | Ｘ       | WeightedAverage.SIMPLE | 평점 예측을 위한 가중평균 계산 방법을 WeightedAverage 열거형 유형(WeightedAverage.SIMPLE: 단순 가중 평균, WeightedAverage.MEAN_CENTERING: 평균 중심 가중 평균, WeightedAverage.Z_SCORE: Z점수 가중평균) |
| k                  |                          | Ｘ       | 20                     | 최근접 이웃의 수(기본값: 20).                                                                                                                                                                           |
| minimumNeighbors   | Integer                  | Ｘ       | 2                      | 최소 이웃의 수(기본값: 2).                                                                                                                                                                              |
| verbose            | boolean                  | Ｘ       | false                  | 처리과정에 대한 정보를 출력할 것인지 여부 체크(기본값: false).                                                                                                                                          |
| userCol            | String                   | Ｘ       | user                   | 평점 데이터의 사용자 컬럼명(기본값: “user”)                                                                                                                                                             |
| itemCol            | String                   | Ｘ       | item                   | 평점 데이터의 아이템 컬럼명(기본값: “item”)                                                                                                                                                             |
| ratingCol          | String                   | Ｘ       | rating                 | 평점 데이터의 평점 컬럼명(기본값: “rating”)                                                                                                                                                             |
| outputCol          | String                   | Ｘ       | “score”                | 출력 컬럼명(기본값: “score”)으로 정규화된 평점                                                                                                                                                          |


KNearestNeighbors 클래스는 다음 코드와 같이 생성된 KNearestNeighborsParams 클래스의 인스턴스를 생성자의 인자로 전달받아 인스턴스를 생성한 후 recommend 메서드를 사용하여 평점
데이터를 입력받아 예측 평점 높은 순의 Top-N 아이템 추천 데이터로 변환할 수 있습니다.

```java
KNearestNeighborsParams params =
    new KNearestNeighborsParams()
        .setGroup(Group.USER)
        .setGroupCol("user")
        .setRatingNormalizer(new MeanCenteringNormalizer())
        .setSimilarityMeasurer(new CosineSimilarityMeasurer().setCriterion(Criterion.USER))
        .setWeightedAverage(WeightedAverage.SIMPLE)
        .setK(20)
        .setMinimumNeighbors(2)
        .setVerbose(false)
        .setUserCol("user")
        .setItemCol("item")
        .setRatingCol("rating")
        .setOutputCol("score");

KNearestNeighbors recommender = new KNearestNeighbors(params);

Dataset<Row> recommendedItemDS = recommender.recommend(ratingDS, 10, “u4”);
```

KNearestNeighbors 클래스의 recommend 메서드에 설정 가능한 매개변수는 다음과 같습니다.

주요 매개변수

| 매개변수 | 유형           | 필수여부 | 기본값 | 설명                                        |
|----------|----------------|----------|--------|---------------------------------------------|
| ratings  | Dataset<Row> | O        | \-     | Spark의 Dataset<Row> 유형인 평점 데이터셋 |
| topN     | Integer        | O        | \-     | 추천 아이템 수                              |
| userId   | Object         | O        | \-     | 추천 받을 사용자 ID                         |


**5.5.2 예제 코드 살펴보기**

여기에서는 "직접 계산하기"의 계산 결과를 확인하기 위해 JUnit으로 작성된 예제 클래스의 소스 코드를 살펴봅니다. 다음은 r4tings-recommender 라이브러리에 포함된 이웃 기반 협업 필터링 추천을 위한 구현 클래스인 KNearestNeighbors 클래스를 이용하여 "직접 계산하기"의 계산 결과를 확인하기 위한 KNearestNeighborsTest 클래스의 kNearestNeighborsExamples 테스트 메서드입니다.

KNearestNeighborsTest.java

```java
01:	package com.r4tings.recommender.examples.ch05;
02:	
03:	import com.r4tings.recommender.common.ml.param.Group;
04:	import com.r4tings.recommender.data.normalize.RatingNormalizer;
05:	import com.r4tings.recommender.model.knn.KNearestNeighbors;
06:	import com.r4tings.recommender.model.knn.KNearestNeighborsParams;
07:	import com.r4tings.recommender.model.knn.WeightedAverage;
08:	import com.r4tings.recommender.model.measures.similarity.RatingSimilarityMeasurer;
09:	import com.r4tings.recommender.examples.AbstractSparkTests;
10:	import lombok.extern.slf4j.Slf4j;
11:	import org.apache.spark.sql.Dataset;
12:	import org.apache.spark.sql.Row;
13:	import org.junit.jupiter.params.ParameterizedTest;
14:	import org.junit.jupiter.params.provider.CsvSource;
15:	
16:	import static com.r4tings.recommender.common.Constants.COL;
17:	import static org.apache.spark.sql.functions.col;
18:	import static org.junit.jupiter.api.Assertions.assertEquals;
19:	
20:	@Slf4j
21:	public class KNearestNeighborsTest extends AbstractSparkTests {
22:	
23:	  @ParameterizedTest
24:	  @CsvSource({
25:	    "'dataset/r4tings, ratings.parquet',                              , 'USER, COSINE,  false, false', USER,         SIMPLE, 3, 2, 5, true, 'u4, i3, 3, 2.825149 '",
26:	    "'dataset/r4tings, ratings.parquet', 'USER, MEAN_CENTERING, false', 'USER, COSINE,  false, false', USER, MEAN_CENTERING, 3, 2, 5, true, 'u4, i3, 3, 1.960004 '",
27:	    "'dataset/r4tings, ratings.parquet', 'USER,        Z_SCORE, false', 'USER, COSINE,  false, false', USER,        Z_SCORE, 3, 2, 5, true, 'u4, i3, 3, 2.1836194'",
28:	    "'dataset/r4tings, ratings.parquet',                              , 'ITEM, COSINE,  false, false', ITEM,         SIMPLE, 3, 2, 5, true, 'u4, i3, 3, 3.6744673'",
29:	    "'dataset/r4tings, ratings.parquet', 'ITEM, MEAN_CENTERING, false', 'ITEM, COSINE,  false, false', ITEM, MEAN_CENTERING, 3, 2, 5, true, 'u4, i3, 1, 3.1968382'",
30:	    "'dataset/r4tings, ratings.parquet', 'ITEM,        Z_SCORE, false', 'ITEM, COSINE,  false, false', ITEM,        Z_SCORE, 3, 2, 5, true, 'u4, i3, 1, 3.3887394'",
31:	  })
32:	  void kNearestNeighborsExamples(
33:	      @ConvertPathString String path,
34:	      @ConvertRatingNormalizer RatingNormalizer normalizer,
35:	      @ConvertRatingSimilarityMeasurer RatingSimilarityMeasurer measurer,
36:	      Group group,
37:	      WeightedAverage weightedAverage,
38:	      Integer k,
39:	      Integer minimumNeighbors,
40:	      Integer topN,
41:	      Boolean verbose,
42:	      @ConvertStringArray String[] expectations) {
43:	
44:	    Dataset<Row> ratingDS = spark.read().load(path);
45:	
46:	    KNearestNeighborsParams params =
47:	        new KNearestNeighborsParams()
48:	            .setGroup(group)
49:	            .setWeightedAverage(weightedAverage)
50:	            .setK(k)
51:	            .setMinimumNeighbors(minimumNeighbors)
52:	            .setSimilarityMeasurer(measurer)
53:	            .setNormalizer(normalizer)
54:	            .setVerbose(verbose);
55:	
56:	    KNearestNeighbors recommender = new KNearestNeighbors(params);
57:	
58:	    Dataset<Row> recommendedItemDS = recommender.recommend(ratingDS, topN, expectations[0]);
59:	
60:	    double actual =
61:	        recommendedItemDS
62:	            .where(
63:	                col(params.getItemCol())
64:	                    .equalTo(expectations[1])
65:	                    .and(col(COL.RANK).equalTo(expectations[2])))
66:	            .head()
67:	            .getAs(params.getOutputCol());
68:	
69:	    log.info("actual {}", String.format("%,.7f [%s]", actual, actual));
70:	
71:	    assertEquals(Double.parseDouble(expectations[3]), actual, 1.0e-7);
72:	  }
73:	}
```

소스 코드에서 볼 수 있듯이 대부분 코드는 테스트를 처리하기 위한 것이지만 기본 흐름은 매우 단순합니다. 먼저 ❶ 매개변수를 바꿔가면서 실행하고 결과를 확인하기 위한 CSV 형식의 인자 목록을 설정합니다(
24\~31행). 반복 실행되는 kNearestNeighborsExamples 메서드에서는 테스트 인자들을 매개변수로 받습니다. 다음으로 ❷ Parquet 유형의 평점 데이터를 읽어 들이고(44행) ❸ 이웃 기반
협업 필터링 추천을 위해 필요한 매개변수를 설정합니다(46행\~54행). 다음으로 ❹ KNearestNeighbors 클래스의 인스턴스를 생성하고(56행) ❺ 평점 데이터와 추천 아이템 수, 추천받을 사용자 ID를
전달하여 아이템을 추천합니다(58행). 마지막으로 ❻ "직접 계산하기"에서 계산해 본 결과에 해당하는 기댓값(Expected)과 예제 코드의 실행 결과인 실제 값(Actual)의 소수 자릿수 7자리까지 비교합니다(
71행).

**5.5.3 실행 결과 확인하기**

여기에서는 앞서 살펴본 테스트 클래스인 KNearestNeighborsTest 클래스의 테스트 메서드인 kNearestNeighborsExamples 실행 결과를 살펴봅니다. 다음과 같이 명령줄 인터페이스(CLI,
Command line interface)에서 빌드 도구인 Gradle Wrapper로 KNearestNeighborsTest 클래스의 테스트 메서드인 kNearestNeighborsExamples 를 실행해
봅니다.

```
gradlew clean :test --tests com.r4tings.recommender.examples.ch05.KNearestNeighborsTest.kNearestNeighborsExamples
```

테스트 메서드가 실행되면 직접 계산하기에서 다룬 결과를 확인하기 위해 설정한 테스트 인자 목록을 테스트 메서드의 매개변수에 대입해가며 반복 실행되어 결과가 출력됩니다.

```java
@ParameterizedTest
@CsvSource({
  "'dataset/r4tings, ratings.parquet',                              , 'USER, COSINE,  false, false', USER,         SIMPLE, 3, 2, 5, true, 'u4, i3, 3, 2.825149 '",
  "'dataset/r4tings, ratings.parquet', 'USER, MEAN_CENTERING, false', 'USER, COSINE,  false, false', USER, MEAN_CENTERING, 3, 2, 5, true, 'u4, i3, 3, 1.960004 '",
  "'dataset/r4tings, ratings.parquet', 'USER,        Z_SCORE, false', 'USER, COSINE,  false, false', USER,        Z_SCORE, 3, 2, 5, true, 'u4, i3, 3, 2.1836194'",
  "'dataset/r4tings, ratings.parquet',                              , 'ITEM, COSINE,  false, false', ITEM,         SIMPLE, 3, 2, 5, true, 'u4, i3, 3, 3.6744673'",
  "'dataset/r4tings, ratings.parquet', 'ITEM, MEAN_CENTERING, false', 'ITEM, COSINE,  false, false', ITEM, MEAN_CENTERING, 3, 2, 5, true, 'u4, i3, 1, 3.1968382'",
  "'dataset/r4tings, ratings.parquet', 'ITEM,        Z_SCORE, false', 'ITEM, COSINE,  false, false', ITEM,        Z_SCORE, 3, 2, 5, true, 'u4, i3, 1, 3.3887394'",
})
```

다음은 반복 실행 테스트를 위한 테스트 인자 목록입니다

테스트 인자 목록

<table style="width: 100%;">
    <colgroup>
        <col />
        <col />
        <col />
        <col />
        <col />
        <col />
        <col />
        <col />
        <col />
        <col />
        <col />
        <col />
        <col />
        <col />
    </colgroup>
    <thead>
        <tr class="header">
            <th colspan="2">구분</th>
            <th>데이터 경로</th>
            <th>평점 정규화</th>
            <th>유사도 계산</th>
            <th>기준</th>
            <th>평점 예측</th>
            <th>k값</th>
            <th>최소이웃</th>
            <th>Top-N</th>
            <th>사용자</th>
            <th>아이템</th>
            <th>랭크</th>
            <th>예측평점</th>
        </tr>
    </thead>
    <tbody>
        <tr class="odd">
            <td rowspan="3">
                <p>사용자 기반</p>
                <p>추천</p>
            </td>
            <td>유사도 가중 평균</td>
            <td rowspan="6">dataset/r4tings/ratings.parquet</td>
            <td>-</td>
            <td rowspan="6">COSINE</td>
            <td rowspan="3">USER</td>
            <td>SIMPLE</td>
            <td rowspan="6">3</td>
            <td rowspan="6">2</td>
            <td rowspan="6">5</td>
            <td rowspan="6">u4</td>
            <td rowspan="6">i3</td>
            <td>3</td>
            <td>2.825149</td>
        </tr>
        <tr class="even">
            <td>평점 평균과 유사도 평균 중심 가중 평균</td>
            <td>MEAN_CENTERING</td>
            <td>MEAN_CENTERING</td>
            <td>3</td>
            <td>1.960004</td>
        </tr>
        <tr class="odd">
            <td>평점 평균과 유사도 Z점수 가중 평균</td>
            <td>Z_SCORE</td>
            <td>Z_SCORE</td>
            <td>3</td>
            <td>2.1836194</td>
        </tr>
        <tr class="even">
            <td rowspan="3">
                <p>아이템</p>
                <p>기반</p>
                <p>추천</p>
            </td>
            <td>유사도 가중 평균</td>
            <td>-</td>
            <td rowspan="3">ITEM</td>
            <td>SIMPLE</td>
            <td>3</td>
            <td>3.6744673</td>
        </tr>
        <tr class="odd">
            <td>평점 평균과 유사도 평균 중심 가중 평균</td>
            <td>MEAN_CENTERING</td>
            <td>MEAN_CENTERING</td>
            <td>1</td>
            <td>3.1968382</td>
        </tr>
        <tr class="even">
            <td>평점 평균과 유사도 Z점수 가중 평균</td>
            <td>Z_SCORE</td>
            <td>Z_SCORE</td>
            <td>1</td>
            <td>3.3887394</td>
        </tr>
    </tbody>
</table>


```
PS C:/r4tings/r4tings-recommender>./gradlew :recommender-examples:test --tests com.r4tings.recommender.examples.ch05.KNearestNeighborsTest.kNearestNeighborsExamples
⋮
- 생략 - 
⋮
KNearestNeighborsTest > [1] dataset/r4tings, ratings.parquet, null, USER, COSINE,  false, false, USER, SIMPLE, 3, 2, 5, true, u4, i3, 3, 2.825149  STANDARD_OUT
    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 29 params:
    group: group:[item, user] (default: user, current: user)
    itemCol: item column name  (default: item)
    k: The number of nearest neighbors to use for prediction. (default: 20, current: 3)
    minimumNeighbors: The number of minimum nearest neighbors. (default: 2, current: 2)
    ratingNormalizer: TODO (undefined)
    outputCol: output column name (default: score)
    ratingCol: rating column name (default: rating)
    RatingSimilarityMeasurer: The default value of the similarityMeasurer is the value returned when getSimilarityMeasurer() is called.[i.e. return new CosineSimilarityMeasurer().setGroup(getGroup())] (current: CosineSimilarityMeasurer_53fefbf05b09)
    userCol: user column name  (default: user)
    verbose: Enable verbose logging (default: false, current: true)
    weightedAverage: TODO (default: simple, current: simple)
⋮
- 생략 - 
⋮    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 43 ratingDS: 30
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|0.5000000|5.0000000|1.0000000|         |         |3.0000000|3.5000000|         |5.0000000|2.5000000|
    |  u2|3.0000000|2.0000000|3.5000000|2.0000000|4.0000000|         |4.0000000|         |         |1.0000000|
    |  u3|         |3.5000000|1.0000000|3.5000000|4.0000000|1.0000000|         |         |3.5000000|         |
    |  u4|3.0000000|5.0000000|         |0.5000000|         |3.5000000|         |3.5000000|4.5000000|         |
    |  u5|         |3.0000000|4.0000000|         |         |2.5000000|4.0000000|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 41 userRatedItems.count: 6
    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 291 neighborSimilarityDS.count: 4
    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 292 neighborSimilarityDS.schema: struct<lhs:string,rhs:string,similarity:double>
    +---+---------+---------+---------+---------+
    |lhs|       u1|       u2|       u3|       u5|
    +---+---------+---------+---------+---------+
    | u4|0.9478988|0.8288487|0.8245676|0.9964730|
    +---+---------+---------+---------+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 54 neighborSimilarityDS.count: 4
    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 55 neighborSimilarityDS.schema: struct<lhs:string,rhs:string,similarity:double> uting test com.r4tings.recommender.examples.ch05.KNearestNeighborsTest
    +---+---------+---------+---------+---------+
    |lhs|       u1|       u2|       u3|       u5|
    +---+---------+---------+---------+---------+
    | u4|0.9478988|0.8288487|0.8245676|0.9964730|
    +---+---------+---------+---------+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.debugUserBased 351 neighborsRatingDS.count: 11
    [INFO ] c.r.r.model.knn.KNearestNeighbors.debugUserBased 352 neighborsRatingDS.schema: struct<item:string,rhs:string,rating:double> ing test com.r4tings.recommender.examples.ch05.KNearestNeighborsTest
    +---+---+---+---+---+
    |rhs| i3| i5| i7|i10|
    +---+---+---+---+---+
    | u1|1.0|   |3.5|2.5|
    | u2|3.5|4.0|4.0|1.0|
    | u3|1.0|4.0|   |   |
    | u5|4.0|   |4.0|   |
    +---+---+---+---+---+

    +---+----+---+------------------+------+
    |lhs|item|rhs|        similarity|rating|
    +---+----+---+------------------+------+
    | u4|  i3| u5|0.9964730409245757|   4.0|
    | u4|  i3| u1|0.9478987831210758|   1.0|
    | u4|  i3| u2|0.8288486740756481|   3.5|
    | u4|  i3| u3|0.8245675835122609|   1.0|
    | u4|  i5| u2|0.8288486740756481|   4.0|
    | u4|  i5| u3|0.8245675835122609|   4.0|
    | u4|  i7| u5|0.9964730409245757|   4.0|
    | u4|  i7| u1|0.9478987831210758|   3.5|
    | u4|  i7| u2|0.8288486740756481|   4.0|
    | u4| i10| u1|0.9478987831210758|   2.5|
    | u4| i10| u2|0.8288486740756481|   1.0|
    +---+----+---+------------------+------+

    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 51 itemScoreDS: 4
    +----+---------+
    |item|    score|
    +----+---------+
    |  i5|      4.0|
    |  i3|2.8251491|
    |  i7|3.8290978|
    | i10|1.8002534|
    +----+---------+

    [INFO ] c.r.r.w.ch05.KNearestNeighborsTest.kNearestNeighborsExamples 69 actual 2.8251491 [2.825149068165245]

KNearestNeighborsTest > [1] dataset/r4tings, ratings.parquet, null, USER, COSINE,  false, false, USER, SIMPLE, 3, 2, 5, true, u4, i3, 3, 2.825149  PASSED

KNearestNeighborsTest > [2] dataset/r4tings, ratings.parquet, USER, MEAN_CENTERING, false, USER, COSINE,  false, false, USER, MEAN_CENTERING, 3, 2, 5, true, u4, i3, 3, 1.960004  STANDARD_OUT
    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 29 params:
    group: group:[item, user] (default: user, current: user)
    itemCol: item column name  (default: item)
    k: The number of nearest neighbors to use for prediction. (default: 20, current: 3)
    minimumNeighbors: The number of minimum nearest neighbors. (default: 2, current: 2)
    ratingNormalizer: TODO (current: MeanCenteringNormalizer_ab015f500438)
    outputCol: output column name (default: score)
    ratingCol: rating column name (default: rating)
    RatingSimilarityMeasurer: The default value of the similarityMeasurer is the value returned when getSimilarityMeasurer() is called.[i.e. return new CosineSimilarityMeasurer().setGroup(getGroup())] (current: CosineSimilarityMeasurer_5c23244fa2b6)
    userCol: user column name  (default: user)
    verbose: Enable verbose logging (default: false, current: true)
    weightedAverage: TODO (default: simple, current: mean-centering)
    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 43 ratingDS: 30
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|0.5000000|5.0000000|1.0000000|         |         |3.0000000|3.5000000|         |5.0000000|2.5000000|
    |  u2|3.0000000|2.0000000|3.5000000|2.0000000|4.0000000|         |4.0000000|         |         |1.0000000|
    |  u3|         |3.5000000|1.0000000|3.5000000|4.0000000|1.0000000|         |         |3.5000000|         |
    |  u4|3.0000000|5.0000000|         |0.5000000|         |3.5000000|         |3.5000000|4.5000000|         |
    |  u5|         |3.0000000|4.0000000|         |         |2.5000000|4.0000000|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 41 userRatedItems.count: 6
    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 238 ratingDS: 30
    +----+----------+----------+----------+----------+---------+----------+---------+---------+---------+----------+
    |user|        i1|        i2|        i3|        i4|       i5|        i6|       i7|       i8|       i9|       i10|
    +----+----------+----------+----------+----------+---------+----------+---------+---------+---------+----------+
    |  u1|-2.4285714| 2.0714286|-1.9285714|          |         | 0.0714286|0.5714286|         |2.0714286|-0.4285714|
    |  u2| 0.2142857|-0.7857143| 0.7142857|-0.7857143|1.2142857|          |1.2142857|         |         |-1.7857143|
    |  u3|          | 0.7500000|-1.7500000| 0.7500000|1.2500000|-1.7500000|         |         |0.7500000|          |
    |  u4|-0.3333333| 1.6666667|          |-2.8333333|         | 0.1666667|         |0.1666667|1.1666667|          |
    |  u5|          |-0.3750000| 0.6250000|          |         |-0.8750000|0.6250000|         |         |          |
    +----+----------+----------+----------+----------+---------+----------+---------+---------+---------+----------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 291 neighborSimilarityDS.count: 4
    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 292 neighborSimilarityDS.schema: struct<lhs:string,rhs:string,similarity:double> 4tings.recommender.examples.ch05.KNearestNeighborsTest
    +---+---------+---------+----------+----------+
    |lhs|       u1|       u2|        u3|        u5|
    +---+---------+---------+----------+----------+
    | u4|0.8499498|0.2260608|-0.0383230|-0.4834227|
    +---+---------+---------+----------+----------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 54 neighborSimilarityDS.count: 2
    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 55 neighborSimilarityDS.schema: struct<lhs:string,rhs:string,similarity:double> uting test com.r4tings.recommender.examples.ch05.KNearestNeighborsTest
    +---+---------+---------+
    |lhs|       u1|       u2|
    +---+---------+---------+
    | u4|0.8499498|0.2260608|
    +---+---------+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.debugUserBased 351 neighborsRatingDS.count: 11
    [INFO ] c.r.r.model.knn.KNearestNeighbors.debugUserBased 352 neighborsRatingDS.schema: struct<item:string,rhs:string,rating:double,rhs_mean:double,rhs_stddev:double> orkbook.ch05.KNearestNeighborsTest
    +---+---+---+---+---+
    |rhs| i3| i5| i7|i10|
    +---+---+---+---+---+
    | u1|1.0|   |3.5|2.5|
    | u2|3.5|4.0|4.0|1.0|
    | u3|1.0|4.0|   |   |
    | u5|4.0|   |4.0|   |
    +---+---+---+---+---+

    +---+------------------+------------------+----+---+-------------------+------+------------------+------------------+
    |lhs|          lhs_mean|        lhs_stddev|item|rhs|         similarity|rating|          rhs_mean|        rhs_stddev|
    +---+------------------+------------------+----+---+-------------------+------+------------------+------------------+
    | u4|3.3333333333333335|1.5705625319186327|  i3| u1| 0.8499497664403586|   1.0|2.9285714285714284|1.7660825629193044|
    | u4|3.3333333333333335|1.5705625319186327|  i3| u2|0.22606077533295316|   3.5|2.7857142857142856|  1.14953406710222|
    | u4|3.3333333333333335|1.5705625319186327|  i5| u2|0.22606077533295316|   4.0|2.7857142857142856|  1.14953406710222|
    | u4|3.3333333333333335|1.5705625319186327|  i7| u1| 0.8499497664403586|   3.5|2.9285714285714284|1.7660825629193044|
    | u4|3.3333333333333335|1.5705625319186327|  i7| u2|0.22606077533295316|   4.0|2.7857142857142856|  1.14953406710222|
    | u4|3.3333333333333335|1.5705625319186327| i10| u1| 0.8499497664403586|   2.5|2.9285714285714284|1.7660825629193044|
    | u4|3.3333333333333335|1.5705625319186327| i10| u2|0.22606077533295316|   1.0|2.7857142857142856|  1.14953406710222|
    +---+------------------+------------------+----+---+-------------------+------+------------------+------------------+

    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 51 itemScoreDS: 4
    +----+---------+
    |item|    score|
    +----+---------+
    |  i5|      NaN|
    |  i3| 1.960004|
    | i10|2.6196376|
    |  i7|4.0398208|
    +----+---------+

    [INFO ] c.r.r.w.ch05.KNearestNeighborsTest.kNearestNeighborsExamples 69 actual 1.9600040 [1.9600039880075781]

KNearestNeighborsTest > [2] dataset/r4tings, ratings.parquet, USER, MEAN_CENTERING, false, USER, COSINE,  false, false, USER, MEAN_CENTERING, 3, 2, 5, true, u4, i3, 3, 1.960004  PASSED

KNearestNeighborsTest > [3] dataset/r4tings, ratings.parquet, USER,        Z_SCORE, false, USER, COSINE,  false, false, USER, Z_SCORE, 3, 2, 5, true, u4, i3, 3, 2.1836194 STANDARD_OUT
    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 29 params:
    group: group:[item, user] (default: user, current: user)
    itemCol: item column name  (default: item)
    k: The number of nearest neighbors to use for prediction. (default: 20, current: 3)
    minimumNeighbors: The number of minimum nearest neighbors. (default: 2, current: 2)
    ratingNormalizer: TODO (current: ZScoreNormalizer_3363ef71e92e)
    outputCol: output column name (default: score)
    ratingCol: rating column name (default: rating)
    RatingSimilarityMeasurer: The default value of the similarityMeasurer is the value returned when getSimilarityMeasurer() is called.[i.e. return new CosineSimilarityMeasurer().setGroup(getGroup())] (current: CosineSimilarityMeasurer_06299d36dd05)
    userCol: user column name  (default: user)
    verbose: Enable verbose logging (default: false, current: true)
    weightedAverage: TODO (default: simple, current: z-score)
    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 43 ratingDS: 30
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|0.5000000|5.0000000|1.0000000|         |         |3.0000000|3.5000000|         |5.0000000|2.5000000|
    |  u2|3.0000000|2.0000000|3.5000000|2.0000000|4.0000000|         |4.0000000|         |         |1.0000000|
    |  u3|         |3.5000000|1.0000000|3.5000000|4.0000000|1.0000000|         |         |3.5000000|         |
    |  u4|3.0000000|5.0000000|         |0.5000000|         |3.5000000|         |3.5000000|4.5000000|         |
    |  u5|         |3.0000000|4.0000000|         |         |2.5000000|4.0000000|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 41 userRatedItems.count: 6
    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 238 ratingDS: 30
    +----+----------+----------+----------+----------+---------+----------+---------+---------+---------+----------+
    |user|        i1|        i2|        i3|        i4|       i5|        i6|       i7|       i8|       i9|       i10|
    +----+----------+----------+----------+----------+---------+----------+---------+---------+---------+----------+
    |  u1|-1.3751177| 1.1728945|-1.0920052|          |         | 0.0404446|0.3235571|         |1.1728945|-0.2426678|
    |  u2| 0.1864109|-0.6835067| 0.6213698|-0.6835067|1.0563286|          |1.0563286|         |         |-1.5534244|
    |  u3|          | 0.5477226|-1.2780193| 0.5477226|0.9128709|-1.2780193|         |         |0.5477226|          |
    |  u4|-0.2122382| 1.0611909|          |-1.8040245|         | 0.1061191|         |0.1061191|0.7428336|          |
    |  u5|          |-0.5000000| 0.8333333|          |         |-1.1666667|0.8333333|         |         |          |
    +----+----------+----------+----------+----------+---------+----------+---------+---------+---------+----------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 291 neighborSimilarityDS.count: 4
    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 292 neighborSimilarityDS.schema: struct<lhs:string,rhs:string,similarity:double> 4tings.recommender.examples.ch05.KNearestNeighborsTest
    +---+---------+---------+----------+----------+
    |lhs|       u1|       u2|        u3|        u5|
    +---+---------+---------+----------+----------+
    | u4|0.8499498|0.2260608|-0.0383230|-0.4834227|
    +---+---------+---------+----------+----------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 54 neighborSimilarityDS.count: 2
    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 55 neighborSimilarityDS.schema: struct<lhs:string,rhs:string,similarity:double> uting test com.r4tings.recommender.examples.ch05.KNearestNeighborsTest
    +---+---------+---------+
    |lhs|       u1|       u2|
    +---+---------+---------+
    | u4|0.8499498|0.2260608|
    +---+---------+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.debugUserBased 351 neighborsRatingDS.count: 11
    [INFO ] c.r.r.model.knn.KNearestNeighbors.debugUserBased 352 neighborsRatingDS.schema: struct<item:string,rhs:string,rating:double,rhs_mean:double,rhs_stddev:double> orkbook.ch05.KNearestNeighborsTest
    +---+---+---+---+---+
    |rhs| i3| i5| i7|i10|
    +---+---+---+---+---+
    | u1|1.0|   |3.5|2.5|
    | u2|3.5|4.0|4.0|1.0|
    | u3|1.0|4.0|   |   |
    | u5|4.0|   |4.0|   |
    +---+---+---+---+---+

    +---+------------------+------------------+----+---+-------------------+------+------------------+------------------+
    |lhs|          lhs_mean|        lhs_stddev|item|rhs|         similarity|rating|          rhs_mean|        rhs_stddev|
    +---+------------------+------------------+----+---+-------------------+------+------------------+------------------+
    | u4|3.3333333333333335|1.5705625319186327|  i3| u1| 0.8499497664403589|   1.0|2.9285714285714284|1.7660825629193044|
    | u4|3.3333333333333335|1.5705625319186327|  i3| u2|0.22606077533295324|   3.5|2.7857142857142856|  1.14953406710222|
    | u4|3.3333333333333335|1.5705625319186327|  i5| u2|0.22606077533295324|   4.0|2.7857142857142856|  1.14953406710222|
    | u4|3.3333333333333335|1.5705625319186327|  i7| u1| 0.8499497664403589|   3.5|2.9285714285714284|1.7660825629193044|
    | u4|3.3333333333333335|1.5705625319186327|  i7| u2|0.22606077533295324|   4.0|2.7857142857142856|  1.14953406710222|
    | u4|3.3333333333333335|1.5705625319186327| i10| u1| 0.8499497664403589|   2.5|2.9285714285714284|1.7660825629193044|
    | u4|3.3333333333333335|1.5705625319186327| i10| u2|0.22606077533295324|   1.0|2.7857142857142856|  1.14953406710222|
    +---+------------------+------------------+----+---+-------------------+------+------------------+------------------+

    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 51 itemScoreDS: 4
    +----+---------+
    |item|    score|
    +----+---------+
    |  i5|      NaN|
    |  i7|4.0832868|
    |  i3|2.1836194|
    | i10|2.5197085|
    +----+---------+

    [INFO ] c.r.r.w.ch05.KNearestNeighborsTest.kNearestNeighborsExamples 69 actual 2.1836194 [2.1836194408237954]

KNearestNeighborsTest > [3] dataset/r4tings, ratings.parquet, USER,        Z_SCORE, false, USER, COSINE,  false, false, USER, Z_SCORE, 3, 2, 5, true, u4, i3, 3, 2.1836194 PASSED

KNearestNeighborsTest > [4] dataset/r4tings, ratings.parquet, null, ITEM, COSINE,  false, false, ITEM, SIMPLE, 3, 2, 5, true, u4, i3, 3, 3.6744673 STANDARD_OUT
    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 29 params:
    group: group:[item, user] (default: user, current: item)
    itemCol: item column name  (default: item)
    k: The number of nearest neighbors to use for prediction. (default: 20, current: 3)
    minimumNeighbors: The number of minimum nearest neighbors. (default: 2, current: 2)
    ratingNormalizer: TODO (undefined)
    outputCol: output column name (default: score)
    ratingCol: rating column name (default: rating)
    RatingSimilarityMeasurer: The default value of the similarityMeasurer is the value returned when getSimilarityMeasurer() is called.[i.e. return new CosineSimilarityMeasurer().setGroup(getGroup())] (current: CosineSimilarityMeasurer_affb77ec30bd)
    userCol: user column name  (default: user)
    verbose: Enable verbose logging (default: false, current: true)
    weightedAverage: TODO (default: simple, current: simple)
    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 43 ratingDS: 30
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|0.5000000|5.0000000|1.0000000|         |         |3.0000000|3.5000000|         |5.0000000|2.5000000|
    |  u2|3.0000000|2.0000000|3.5000000|2.0000000|4.0000000|         |4.0000000|         |         |1.0000000|
    |  u3|         |3.5000000|1.0000000|3.5000000|4.0000000|1.0000000|         |         |3.5000000|         |
    |  u4|3.0000000|5.0000000|         |0.5000000|         |3.5000000|         |3.5000000|4.5000000|         |
    |  u5|         |3.0000000|4.0000000|         |         |2.5000000|4.0000000|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 41 userRatedItems.count: 6
    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 291 neighborSimilarityDS.count: 24
    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 292 neighborSimilarityDS.schema: struct<lhs:string,rhs:string,similarity:double> 4tings.recommender.examples.ch05.KNearestNeighborsTest
    +---+---------+---------+---------+---------+---+---------+
    |lhs|       i1|       i2|       i4|       i6| i8|       i9|
    +---+---------+---------+---------+---------+---+---------+
    | i3|0.9936053|0.7053456|0.7155742|0.8185875|NaN|0.9847836|
    | i5|      NaN|0.9647638|0.9647638|      NaN|NaN|      NaN|
    | i7|0.8505946|0.9144982|      NaN|0.9876651|NaN|      NaN|
    |i10|0.5189781|1.0000000|      NaN|      NaN|NaN|      NaN|
    +---+---------+---------+---------+---------+---+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 54 neighborSimilarityDS.count: 12
    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 55 neighborSimilarityDS.schema: struct<lhs:string,rhs:string,similarity:double> uting test com.r4tings.recommender.examples.ch05.KNearestNeighborsTest
    +---+---------+---------+---------+---------+---------+
    |lhs|       i1|       i2|       i4|       i6|       i9|
    +---+---------+---------+---------+---------+---------+
    | i3|0.9936053|0.7053456|0.7155742|0.8185875|0.9847836|
    | i5|         |0.9647638|0.9647638|         |         |
    | i7|0.8505946|0.9144982|         |0.9876651|         |
    |i10|0.5189781|1.0000000|         |         |         |
    +---+---------+---------+---------+---------+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.debugUserBased 351 neighborsRatingDS.count: 6
    [INFO ] c.r.r.model.knn.KNearestNeighbors.debugUserBased 352 neighborsRatingDS.schema: struct<rhs:string,user:string,rating:double> ing test com.r4tings.recommender.examples.ch05.KNearestNeighborsTest
    +---+---+
    |rhs| u4|
    +---+---+
    | i1|3.0|
    | i2|5.0|
    | i4|0.5|
    | i6|3.5|
    | i8|3.5|
    | i9|4.5|
    +---+---+

    +----+----+---+------------------+------+
    |item|user|rhs|        similarity|rating|
    +----+----+---+------------------+------+
    |  i3|  u4| i1|0.9936052547897188|   3.0|
    |  i3|  u4| i9|0.9847835588179369|   4.5|
    |  i3|  u4| i6|0.8185874846865607|   3.5|
    |  i3|  u4| i4|0.7155742058807849|   0.5|
    |  i3|  u4| i2|0.7053456158585982|   5.0|
    |  i5|  u4| i2|0.9647638212377322|   5.0|
    |  i5|  u4| i4|0.9647638212377322|   0.5|
    |  i7|  u4| i6|0.9876651119799223|   3.5|
    |  i7|  u4| i2|0.9144981513743389|   5.0|
    |  i7|  u4| i1|0.8505945695460383|   3.0|
    | i10|  u4| i2|1.0000000000000002|   5.0|
    | i10|  u4| i1|0.5189781342417641|   3.0|
    +----+----+---+------------------+------+

    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 51 itemScoreDS: 4
    +----+---------+
    |item|    score|
    +----+---------+
    |  i5|     2.75|
    | i10|4.3166746|
    |  i3|3.6744673|
    |  i7|3.8438188|
    +----+---------+

    [INFO ] c.r.r.w.ch05.KNearestNeighborsTest.kNearestNeighborsExamples 69 actual 3.6744673 [3.6744673101880347]

KNearestNeighborsTest > [4] dataset/r4tings, ratings.parquet, null, ITEM, COSINE,  false, false, ITEM, SIMPLE, 3, 2, 5, true, u4, i3, 3, 3.6744673 PASSED

KNearestNeighborsTest > [5] dataset/r4tings, ratings.parquet, ITEM, MEAN_CENTERING, false, ITEM, COSINE,  false, false, ITEM, MEAN_CENTERING, 3, 2, 5, true, u4, i3, 1, 3.1968382 STANDARD_OUT
    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 29 params:
    group: group:[item, user] (default: user, current: item)
    itemCol: item column name  (default: item)
    k: The number of nearest neighbors to use for prediction. (default: 20, current: 3)
    minimumNeighbors: The number of minimum nearest neighbors. (default: 2, current: 2)
    ratingNormalizer: TODO (current: MeanCenteringNormalizer_c8a67a29a220)
    outputCol: output column name (default: score)
    ratingCol: rating column name (default: rating)
    RatingSimilarityMeasurer: The default value of the similarityMeasurer is the value returned when getSimilarityMeasurer() is called.[i.e. return new CosineSimilarityMeasurer().setGroup(getGroup())] (current: CosineSimilarityMeasurer_54072f3fa231)
    userCol: user column name  (default: user)
    verbose: Enable verbose logging (default: false, current: true)
    weightedAverage: TODO (default: simple, current: mean-centering)
    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 43 ratingDS: 30
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|0.5000000|5.0000000|1.0000000|         |         |3.0000000|3.5000000|         |5.0000000|2.5000000|
    |  u2|3.0000000|2.0000000|3.5000000|2.0000000|4.0000000|         |4.0000000|         |         |1.0000000|
    |  u3|         |3.5000000|1.0000000|3.5000000|4.0000000|1.0000000|         |         |3.5000000|         |
    |  u4|3.0000000|5.0000000|         |0.5000000|         |3.5000000|         |3.5000000|4.5000000|         |
    |  u5|         |3.0000000|4.0000000|         |         |2.5000000|4.0000000|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 41 userRatedItems.count: 6
    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 238 ratingDS: 30
    +----+----------+----------+----------+----------+---------+----------+----------+---------+----------+----------+
    |user|        i1|        i2|        i3|        i4|       i5|        i6|        i7|       i8|        i9|       i10|
    +----+----------+----------+----------+----------+---------+----------+----------+---------+----------+----------+
    |  u1|-1.6666667| 1.3000000|-1.3750000|          |         | 0.5000000|-0.3333333|         | 0.6666667| 0.7500000|
    |  u2| 0.8333333|-1.7000000| 1.1250000| 0.0000000|0.0000000|          | 0.1666667|         |          |-0.7500000|
    |  u3|          |-0.2000000|-1.3750000| 1.5000000|0.0000000|-1.5000000|          |         |-0.8333333|          |
    |  u4| 0.8333333| 1.3000000|          |-1.5000000|         | 1.0000000|          |0.0000000| 0.1666667|          |
    |  u5|          |-0.7000000| 1.6250000|          |         | 0.0000000| 0.1666667|         |          |          |
    +----+----------+----------+----------+----------+---------+----------+----------+---------+----------+----------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 291 neighborSimilarityDS.count: 24
    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 292 neighborSimilarityDS.schema: struct<lhs:string,rhs:string,similarity:double> 4tings.recommender.examples.ch05.KNearestNeighborsTest
    +---+----------+----------+----------+----------+---+---------+
    |lhs|        i1|        i2|        i4|        i6| i8|       i9|
    +---+----------+----------+----------+----------+---+---------+
    | i3| 0.9754410|-0.7279472|-0.7739573| 0.3431640|NaN|0.1104315|
    | i5|       NaN| 0.0000000| 0.0000000|       NaN|NaN|      NaN|
    | i7| 1.0000000|-0.9065472|       NaN|-0.8944272|NaN|      NaN|
    |i10|-0.9486833| 0.9912279|       NaN|       NaN|NaN|      NaN|
    +---+----------+----------+----------+----------+---+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 54 neighborSimilarityDS.count: 5
    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 55 neighborSimilarityDS.schema: struct<lhs:string,rhs:string,similarity:double> uting test com.r4tings.recommender.examples.ch05.KNearestNeighborsTest
    +---+---------+---------+---------+---------+
    |lhs|       i1|       i2|       i6|       i9|
    +---+---------+---------+---------+---------+
    | i3|0.9754410|         |0.3431640|0.1104315|
    | i7|1.0000000|         |         |         |
    |i10|         |0.9912279|         |         |
    +---+---------+---------+---------+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.debugUserBased 351 neighborsRatingDS.count: 6
    [INFO ] c.r.r.model.knn.KNearestNeighbors.debugUserBased 352 neighborsRatingDS.schema: struct<rhs:string,user:string,rating:double,rhs_mean:double,rhs_stddev:double> orkbook.ch05.KNearestNeighborsTest
    +---+---+
    |rhs| u4|
    +---+---+
    | i1|3.0|
    | i2|5.0|
    | i4|0.5|
    | i6|3.5|
    | i8|3.5|
    | i9|4.5|
    +---+---+

    +----+------------------+------------------+----+---+-------------------+------+------------------+------------------+
    |item|          lhs_mean|        lhs_stddev|user|rhs|         similarity|rating|          rhs_mean|        rhs_stddev|
    +----+------------------+------------------+----+---+-------------------+------+------------------+------------------+
    | i10|              1.75|1.0606601717798212|  u4| i2| 0.9912279006826348|   5.0|               3.7|1.3038404810405297|
    |  i3|             2.375|1.6007810593582121|  u4| i1| 0.9754410020677067|   3.0|2.1666666666666665|1.4433756729740643|
    |  i3|             2.375|1.6007810593582121|  u4| i6|0.34316403829308156|   3.5|               2.5|1.0801234497346435|
    |  i3|             2.375|1.6007810593582121|  u4| i9| 0.1104315260748462|   4.5| 4.333333333333333|0.7637626158259734|
    |  i7|3.8333333333333335|0.2886751345948129|  u4| i1| 1.0000000000000002|   3.0|2.1666666666666665|1.4433756729740643|
    +----+------------------+------------------+----+---+-------------------+------+------------------+------------------+

    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 51 itemScoreDS: 3
    +----+---------+
    |item|    score|
    +----+---------+
    | i10|      NaN|
    |  i7|      NaN|
    |  i3|3.1968382|
    +----+---------+

    [INFO ] c.r.r.w.ch05.KNearestNeighborsTest.kNearestNeighborsExamples 69 actual 3.1968382 [3.196838168418118]

KNearestNeighborsTest > [5] dataset/r4tings, ratings.parquet, ITEM, MEAN_CENTERING, false, ITEM, COSINE,  false, false, ITEM, MEAN_CENTERING, 3, 2, 5, true, u4, i3, 1, 3.1968382 PASSED

KNearestNeighborsTest > [6] dataset/r4tings, ratings.parquet, ITEM,        Z_SCORE, false, ITEM, COSINE,  false, false, ITEM, Z_SCORE, 3, 2, 5, true, u4, i3, 1, 3.3887394 STANDARD_OUT
    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 29 params:
    group: group:[item, user] (default: user, current: item)
    itemCol: item column name  (default: item)
    k: The number of nearest neighbors to use for prediction. (default: 20, current: 3)
    minimumNeighbors: The number of minimum nearest neighbors. (default: 2, current: 2)
    ratingNormalizer: TODO (current: ZScoreNormalizer_1b1cd1b49478)
    outputCol: output column name (default: score)
    ratingCol: rating column name (default: rating)
    RatingSimilarityMeasurer: The default value of the similarityMeasurer is the value returned when getSimilarityMeasurer() is called.[i.e. return new CosineSimilarityMeasurer().setGroup(getGroup())] (current: CosineSimilarityMeasurer_6965ed50a3d7)
    userCol: user column name  (default: user)
    verbose: Enable verbose logging (default: false, current: true)
    weightedAverage: TODO (default: simple, current: z-score)
    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 43 ratingDS: 30
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|0.5000000|5.0000000|1.0000000|         |         |3.0000000|3.5000000|         |5.0000000|2.5000000|
    |  u2|3.0000000|2.0000000|3.5000000|2.0000000|4.0000000|         |4.0000000|         |         |1.0000000|
    |  u3|         |3.5000000|1.0000000|3.5000000|4.0000000|1.0000000|         |         |3.5000000|         |
    |  u4|3.0000000|5.0000000|         |0.5000000|         |3.5000000|         |3.5000000|4.5000000|         |
    |  u5|         |3.0000000|4.0000000|         |         |2.5000000|4.0000000|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 41 userRatedItems.count: 6
    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 238 ratingDS: 30
    +----+----------+----------+----------+----------+---+----------+----------+---+----------+----------+
    |user|        i1|        i2|        i3|        i4| i5|        i6|        i7| i8|        i9|       i10|
    +----+----------+----------+----------+----------+---+----------+----------+---+----------+----------+
    |  u1|-1.1547005| 0.9970545|-0.8589557|          |   | 0.4629100|-1.1547005|   | 0.8728716| 0.7071068|
    |  u2| 0.5773503|-1.3038405| 0.7027819| 0.0000000|NaN|          | 0.5773503|   |          |-0.7071068|
    |  u3|          |-0.1533930|-0.8589557| 1.0000000|NaN|-1.3887301|          |   |-1.0910895|          |
    |  u4| 0.5773503| 0.9970545|          |-1.0000000|   | 0.9258201|          |NaN| 0.2182179|          |
    |  u5|          |-0.5368755| 1.0151295|          |   | 0.0000000| 0.5773503|   |          |          |
    +----+----------+----------+----------+----------+---+----------+----------+---+----------+----------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 291 neighborSimilarityDS.count: 24
    [INFO ] c.r.r.model.knn.KNearestNeighbors.getNeighborsSimilarity 292 neighborSimilarityDS.schema: struct<lhs:string,rhs:string,similarity:double> 4tings.recommender.examples.ch05.KNearestNeighborsTest
    +---+----------+----------+----------+----------+---+---------+
    |lhs|        i1|        i2|        i4|        i6| i8|       i9|
    +---+----------+----------+----------+----------+---+---------+
    | i3| 0.9754410|-0.7279472|-0.7739573| 0.3431640|NaN|0.1104315|
    | i5|       NaN| 0.0000000| 0.0000000|       NaN|NaN|      NaN|
    | i7| 1.0000000|-0.9065472|       NaN|-0.8944272|NaN|      NaN|
    |i10|-0.9486833| 0.9912279|       NaN|       NaN|NaN|      NaN|
    +---+----------+----------+----------+----------+---+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 54 neighborSimilarityDS.count: 5
    [INFO ] c.r.r.model.knn.KNearestNeighbors.execute 55 neighborSimilarityDS.schema: struct<lhs:string,rhs:string,similarity:double> uting test com.r4tings.recommender.examples.ch05.KNearestNeighborsTest
    +---+---------+---------+---------+---------+
    |lhs|       i1|       i2|       i6|       i9|
    +---+---------+---------+---------+---------+
    | i3|0.9754410|         |0.3431640|0.1104315|
    | i7|1.0000000|         |         |         |
    |i10|         |0.9912279|         |         |
    +---+---------+---------+---------+---------+

    [INFO ] c.r.r.model.knn.KNearestNeighbors.debugUserBased 351 neighborsRatingDS.count: 6
    [INFO ] c.r.r.model.knn.KNearestNeighbors.debugUserBased 352 neighborsRatingDS.schema: struct<rhs:string,user:string,rating:double,rhs_mean:double,rhs_stddev:double> orkbook.ch05.KNearestNeighborsTest
    +---+---+
    |rhs| u4|
    +---+---+
    | i1|3.0|
    | i2|5.0|
    | i4|0.5|
    | i6|3.5|
    | i8|3.5|
    | i9|4.5|
    +---+---+

    +----+------------------+------------------+----+---+-------------------+------+------------------+------------------+
    |item|          lhs_mean|        lhs_stddev|user|rhs|         similarity|rating|          rhs_mean|        rhs_stddev|
    +----+------------------+------------------+----+---+-------------------+------+------------------+------------------+
    | i10|              1.75|1.0606601717798212|  u4| i2| 0.9912279006826349|   5.0|               3.7|1.3038404810405297|
    |  i3|             2.375|1.6007810593582121|  u4| i1| 0.9754410020677066|   3.0|2.1666666666666665|1.4433756729740643|
    |  i3|             2.375|1.6007810593582121|  u4| i6|0.34316403829308156|   3.5|               2.5|1.0801234497346435|
    |  i3|             2.375|1.6007810593582121|  u4| i9|0.11043152607484612|   4.5| 4.333333333333333|0.7637626158259734|
    |  i7|3.8333333333333335|0.2886751345948129|  u4| i1| 1.0000000000000002|   3.0|2.1666666666666665|1.4433756729740643|
    +----+------------------+------------------+----+---+-------------------+------+------------------+------------------+

    [INFO ] c.r.r.common.ml.AbstractRecommender.recommend 51 itemScoreDS: 3
    +----+---------+
    |item|    score|
    +----+---------+
    | i10|      NaN|
    |  i7|      NaN|
    |  i3|3.3887394|
    +----+---------+

    [INFO ] c.r.r.w.ch05.KNearestNeighborsTest.kNearestNeighborsExamples 69 actual 3.3887394 [3.388739433543961]

KNearestNeighborsTest > [6] dataset/r4tings, ratings.parquet, ITEM,        Z_SCORE, false, ITEM, COSINE,  false, false, ITEM, Z_SCORE, 3, 2, 5, true, u4, i3, 1, 3.3887394 PASSED
⋮
- 생략 - 
⋮
```

사용자 기반 추천의 ❶ 유사도 가중 평균, ❷ 평점 평균과 유사도 평균 중심 가중 평균, ❸ 평점 평균과 유사도 Z점수 가중 평균과 아이템 기반 추천의 ❹ 유사도 가중 평균, ❺ 평점 평균과 유사도 평균 중심 가중
평균, ❻ 평점 평균과 유사도 Z점수 가중 평균을 사용한 이웃 기반 협업 필터링 아이템 추천에 대한 테스트 케이스가 성공적으로 종료(PASSED)되었음을 확인할 수 있습니다. 또한, 실행 결과는 "직접 계산하기"에서
계산해 본 내용을 쉽게 확인하기 위해 처리 과정에서 파생된 상세 출력 정보도 함께 보여주고 있습니다.

**5.5.4 R 패키지로 확인해보기**

다음은 R 패키지를 이용하여 "직접 계산하기"의 계산 결과를 확인하기 위해 작성된 R 스크립트입니다.

**KNearestNeighbors.R**

```r
01:	if (!require('data.table')) install.packages('data.table') library('data.table')
02:	if (!require('recommenderlab')) install.packages('recommenderlab') library('recommenderlab')
03:	
04:	filePath <- file.path("C:/r4tings/r4tings-recommender/dataset") # filePath <- file.path("C:/r4tings/r4tings-recommender/dataset")
05:	
06:	list.files(filePath)
07:	setwd(filePath)
08:	
09:	###################
10:	# Load Dataset    #
11:	###################
12:	
13:	system.time(ratings.dt <-
14:	              fread(
15:	                "r4tings/ratings.csv",
16:	                verbose = FALSE,
17:	                encoding = "UTF-8"
18:	              ))
19:	
20:	
21:	ratings.dt
22:	
23:	cat("\014")
24:	
25:	ratings.rrm <- as(ratings.dt, "realRatingMatrix")
26:	ratings.mat <- as(ratings.rrm, "matrix")
27:	ratings.mat[, mixedsort(colnames(ratings.mat))]
28:	
29:	###################
30:	# Target User     #
31:	###################
32:	
33:	target_user.rrm <- ratings.rrm[4]
34:	target_user.mat <- as(target_user.rrm, "matrix")
35:	target_user.mat[, mixedsort(colnames(target_user.mat))]
36:	
37:	###################
38:	# UBC             #
39:	###################
40:	
41:	rec <-
42:	  Recommender(
43:	    ratings.rrm,
44:	    method = "UBCF",
45:	    parameter = list(
46:	      method = "cosine",
47:	      normalize = "center",
48:	      nn = 3
49:	    )
50:	  )
51:	
52:	pre <- predict(rec, ratings.rrm[4],  type = c("ratings"))
53:	as(pre, "list")
54:	
55:	rec <-
56:	  Recommender(
57:	    ratings.rrm,
58:	    method = "UBCF",
59:	    parameter = list(
60:	      method = "cosine",
61:	      normalize = "Z-score",
62:	      nn = 3,
63:	      verbose = T
64:	    ) 
65:	  )
66:	
67:	pre <- predict(rec, ratings.rrm[4],  type = c("topNList"))
68:	pre@ratings
69:	as(pre, "list")
```

이 R 스크립트는 사용자 기반 협업 필터링 추천을 위한 recommenderlab 패키지의 Recommender함수를 실행하고 결과를 확인하기 위한 방법을 설명합니다.

Note:

여기에서는 recommenderlab 패키지의 계산 방식이 여기에서 다루는 계산 방식과 동일한 사용자 기반 협업 필터링 추천 중 평점 평균과 유사도 평균 중심 가중 평균과 평점 평균과 유사도 Z점수 가중 평균
기반의 예측 평점 계산과 아이템 추천의 2가지 경우만 계산 결과를 확인합니다.

소스 코드에서 볼 수 있듯이 기본 흐름은 매우 단순합니다. 먼저 ❶ data.table 패키지의 fread 함수를 이용하여 CSV 유형의 평점 데이터를 읽어 들이고 (13행) ❷ recommenderlab 패키지에서
사용하는 realRatingMatrix 유형으로 변환하여 읽어 들인 평점 데이터를 출력합니다(25행\~27행). 다음으로 ❸ 추천 대상을 사용자 ${u_4}$를 선정하고(33행\~35행), ❹ 평점 평균과 유사도
평균 중심 가중 평균 기반의 사용자 기반 협업 필터링 추천 모델을 계산하고(41행\~50행), ❺ 사용자 ${u_4}$의 추천 결과를 확인해봅니다(52행\~53행). 같은 방법으로 ❻ 평점 평균과 유사도 Z점수 가중
평균 기반의 사용자 기반 협업 필터링 추천 모델을 계산하고(55행\~65행), ❼ 사용자 ${u_4}$의 추천 결과를 확인해봅니다(67행\~69행).

R 스크립트를 실행 후 출력된 결과는 다음과 같습니다.

```r
> ratings.rrm <- as(ratings.dt, "realRatingMatrix")
> ratings.mat <- as(ratings.rrm, "matrix")
> ratings.mat[, mixedsort(colnames(ratings.mat))]
    i1  i2  i3  i4 i5  i6  i7  i8  i9 i10
u1 0.5 5.0 1.0  NA NA 3.0 3.5  NA 5.0 2.5
u2 3.0 2.0 3.5 2.0  4  NA 4.0  NA  NA 1.0
u3  NA 3.5 1.0 3.5  4 1.0  NA  NA 3.5  NA
u4 3.0 5.0  NA 0.5 NA 3.5  NA 3.5 4.5  NA
u5  NA 3.0 4.0  NA NA 2.5 4.0  NA  NA  NA
> 
> ###################
> # Target User    #
> ###################
> 
> target_user.rrm <-ratings.rrm[4]
> target_user.mat <-as(target_user.rrm, "matrix")
> target_user.mat[, mixedsort(colnames(target_user.mat))]
 i1  i2  i3  i4  i5  i6  i7  i8  i9 i10 
3.0 5.0  NA 0.5  NA 3.5  NA 3.5 4.5  NA 
> 
> ###################
> # UBC             #
> ###################
> 
> rec <-
+   Recommender(
+     ratings.rrm,
+     method = "UBCF",
+     parameter = list(
+       method = "cosine",
+       normalize = "center",
+       nn = 3
+     )
+   )
> 
> pre <- predict(rec, ratings.rrm[4],  type = c("ratings"))
> as(pre, "list")
$u4
     i10       i3       i5       i7 
2.619638 1.960004 4.547619 4.039821 

> 
> rec <-
+   Recommender(
+     ratings.rrm,
+     method = "UBCF",
+     parameter = list(
+       method = "cosine",
+       normalize = "Z-score",
+       nn = 3,
+       verbose = T
+     )
+   )
Used parameters:
method	 =  cosine
nn	 =  3
sample	 =  FALSE
weighted	 =  TRUE
normalize	 =  Z-score
min_matching_items	 =  0
min_predictive_items	 =  0
verbose	 =  TRUE
> 
> pre <- predict(rec, ratings.rrm[4],  type = c("topNList"))
> pre@ratings
$u4
[1] 4.992363 4.083287 2.519708 2.183619

> as(pre, "list")
$u4
[1] "i5"  "i7"  "i10" "i3" 

>
```

이 실행 결과에서 볼 수 있듯이 ❶ 평점 평균과 유사도 평균 중심 가중 평균 기반과 ❷ 평점 평균과 유사도 Z점수 중심 가중 평균 기반의 사용자 기반 협업 필터링 추천 모델의 추천 결과를 확인할 수 있습니다. 또한,
실행 결과가
"직접 계산하기"의 계산 결과와 다른 점을 확인할 수 있습니다.

❶의 추천 결과에서 사용자 ${u_4}$가 평가하지 않은 아이템 (${i_3}$, ${i_5}$, ${i_7}$, ${i_{10}}$)에 대한 예측 평점은 (1.960004, 4.547619, 4.039821,
2.619638)로 사용자 ${u_4}$에게 예측 평점이 높은 상위
$N$개($N = 3$)의 아이템을 추천하면, 추천된 아이템은 (${i_5}$, ${i_7}$, ${i_{10}}$) 순이 되지만 "직접 계산하기"
에서는 사용자 ${u_4}$가 평가하지 않은 아이템 (${i_3}$, ${i_5}$, ${i_7}$, ${i_{10}}$)에 대한 예측 평점은
(1.9600039, NaN, 4.0398207, 2.6196375)으로 (${i_7}$, ${i_{10}}$, ${i_3}$) 순이 됩니다. 이 중에서 ${i_5}$에 대한 예측 평점이 "직접 계산하기"와 상이한
이유는 "직접 계산하기에서는 최소 2이상의 근접 이웃을 기준으로 계산하였기 때문입니다.

"직접 계산하기"의 사용자 ${u_4}$가 평가하지 않은 아이템의 예측평점

| 아이템 | 평점 평균 | 합계(유사도와 평균중심화 평점의 곱) | 합계(유사도 절대값) | k-근접 이웃 | 예측 평점 |
|--------|-----------|-------------------------------------|---------------------|-------------|-----------|
| ${i_7}$     | 3.3333333 | 0.760188                            | 1.0760106           | (${i_1}$, ${i_2}$)      | 4.0398207 |
| ${i_10}$    | 3.3333333 | -0.7679442                          | 1.0760106           | (${i_1}$, ${i_2}$)      | 2.6196375 |
| ${i_3}$     | 3.3333333 | -1.4777169                          | 1.0760106           | (${i_1}$, ${i_2}$)      | 1.9600039 |
| ${i_5}$     | 3.3333333 | 0.2745024                           | 0.2260608           | (${i_2}$)       | NaN       |

NaN으로 처리된 사용자 ${u_4}$가 평가하지 않은 아이템 ${i_5}$에 대한 예측 평점을 계산해보면 4.547619로 ❶의 추천 결과와 같음을 확인할 수 있습니다.

$${\hat r_{u4,i5}} = 3.3333333 + \frac{{0.2260608 \times (4 - 2.7857142)}}{{\left| {0.2260608} \right|}} = 4.547619$$

❷의 추천 결과도 마찬가지로 ${i_5}$에 대한 예측 평점이 4.992363로 "직접 계산하기"의 예측 평점인 NaN과 상이한 이유는, "직접 계산하기에서는 최소 2이상의 근접 이웃을 기준으로 계산하였기
때문입니다.

"직접 계산하기"의 사용자 ${u_4}$가 평가하지 않은 아이템의 예측평점


| 아이템 | 평점 평균 | 표준편차  | 합계(유사도와 Z점수의 곱) | 합계(유사도 절대값) | k-근접 이웃 | 예측 평점 |
|--------|-----------|-----------|---------------------------|---------------------|-------------|-----------|
| ${i_7}$     | 3.3333333 | 1.5705625 | 0.5138017                 | 1.0760106           | (${i_1}$, ${i_2}$)    | 4.0832867 |
| ${i_10}$    | 3.3333333 | 1.5705625 | -0.5574238                | 1.0760106           | (${i_1}$, ${i_2}$)    | 2.5197084 |
| ${i_3}$     | 3.3333333 | 1.5705625 | -0.7876822                | 1.0760106           | (${i_1}$, ${i_2}$)    | 2.1836194 |
| ${i_5}$     | 3.3333333 | 1.5705625 | 0.2387944                 | 0.2260608           | (${i_2}$)        | NaN       |




NaN으로 처리된 사용자 ${u_4}$가 평가하지 않은 아이템 ${i_5}$에 대한 예측 평점을 계산해보면 4.9923635로 ❷의 추천 결과와 같음을 확인할 수 있습니다.

$${\hat r_{u4,i5}} = 3.3333333 + 1.5705625 \times \frac{{0.2260608 \times \frac{{4 - 2.7857142}}{{1.149534}}}}{{\left| {0.2260608} \right|}} = 4.9923635$$
