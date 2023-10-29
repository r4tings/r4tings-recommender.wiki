**3.5 소수 자릿수 정규화**

소수 자릿수(Decimal Scaling) 정규화는 평점을 1보다 작고 -1보다 큰 소수로 변환하여 평점의 소수점을 이동시키는 것입니다. 소수점을 얼마나 이동시킬지는 전체 평점의 최대 절대값에 의해 정해집니다.

**3.5.1 수식 살펴보기**

여기에서는 전체 평점을 대상으로 하는 소수 자릿수 정규화를 위한 수식을 살펴봅니다. 소수 자릿수 정규화는 전체 평점만 대상으로 사용자 또는 아이템 집단의 집단 평점을 대상으로 변환은 하지 않습니다.

소수 자릿수 정규화는 다음과 같이 정의됩니다.

$${\hat r_{u,i}} = \frac{{{r_{u,i}}}}{{{{10}^j}}}$$

여기에서 ${r_{u,i}}$은 사용자 $u$가 아이템
$i$에 매긴 평점, $j$는 새로운 평점 집합 $R'$에서 $\max \left| {R'} \right| < 1$ 이 성립되는
가장 가까운 정수입니다.

정규화된 평점은 정규화 과정에서 사용된 지수 $j$을 알고 있다면 역정규화 할 수 있습니다.

소수 자릿수로 정규화된 평점의 역정규화는 다음과 같이 정의됩니다.

$${r_{u,i}} = {\hat r_{u,i}} \times {10^j}$$

여기에서 ${\hat r_{u,i}}$는 정규화된 평점,
$j$는 정규화에 사용된 지수입니다.

**3.5.2 직접 계산해보기**

이제부터 예제 데이터셋을 사용하여 앞서 살펴본 수식으로 직접 계산해 볼 것입니다.

다음 표는 평점 데이터를 사용자는 행, 아이템은 열로 나타낸 것입니다.

**예제 데이터셋의 평점 데이터**

|     | ${i_1}$|${i_2}$|${i_3}$|${i_4}$|${i_5}$|${i_6}$|${i_7}$|${i_8}$|${i_9}$|${i_{10}}$|
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| ${u_1}$| 0.5 | 5   | 1   |     |     | 3   | 3.5 |     | 5   | 2.5 |
| ${u_2}$| 3   | 2   | 3.5 | 2   | 4   |     | 4   |     |     | 1   |
| ${u_3}$|     | 3.5 | 1   | 3.5 | 4   | 1   |     |     | 3.5 |     |
| ${u_4}$| 3   | 5   |     | 0.5 |     | 3.5 |     | 3.5 | 4.5 |     |
| ${u_5}$|     | 3   | 4   |     |     | 2.5 | 4   |     |     |     |

예를 들어 사용자 ${u_4}$가 아이템 ${i_1}$에 매긴 평점을 소수 자릿수로 정규화해 봅니다. 여기에서 평점 데이터의 최대 절댓값은 5이고 이를
${10^j}$로 나누었을 때 항상 1보다 작음을 만족하는 지수
$j$는 5의 상용로그 값인 ${\log _{10}}5 = {\log _{10}}10 - {\log _{10}}2 = 1 - 0.30103 = 0.69897$과 가장 가까운 정수인 1입니다. 소수 자릿수로 정규화된 평점은 사용자 ${u_4}$가 아이템 ${i_1}$에 매긴
평점을 ${10^1}$으로 나눈 0.3이 됩니다.

$${\hat r_{4,1}} = \frac{3}{{{{10}^1}}} = 0.3$$

Tip:

log5는 로그의 성질에 따라 log2+log5=log(2×5)=log10=1이므로 log2만 알면 됩니다.

정규화된 평점은 정규화 과정에서 사용된 지수 $j$를 알고 있다면 원본 평점으로 역정규화 할 수 있습니다.

$${r_{4,1}} = 0.3 \times {10^1} = 3$$

다음 표는 직접 계산한 결괏값을 나타낸 것입니다.

계산 결과

| 원본 평점 | 평점 최대 절댓값 | 평점 최대 절댓값의 상용로그 | 지수 | 정규화된 평점 | 역정규화된 평점 |
|-----------|------------------|-----------------------------|------|---------------|-----------------|
| 3         | 5                | 0.69897                     | 1    | 0.3           | 3               |

같은 방법으로 소수 자릿수로 모두 정규화해 봅니다.

다음 표는 소수 자릿수로 정규화된 평점 데이터를 나타낸 것입니다.


**[소수 자릿수 평점 데이터]**

| 아이템 | 1    | 2    | 3    | 4    | 5   | 6    | 7    | 8    | 9    | 10   |
|--------|------|------|------|------|-----|------|------|------|------|------|
| 1      | 0.05 | 0.5  | 0.1  |      |     | 0.3  | 0.35 |      | 0.5  | 0.25 |
| 2      | 0.3  | 0.2  | 0.35 | 0.2  | 0.4 |      | 0.4  |      |      | 0.1  |
| 3      |      | 0.35 | 0.1  | 0.35 | 0.4 | 0.1  |      |      | 0.35 |      |
| 4      | 0.3  | 0.5  |      | 0.05 |     | 0.35 |      | 0.35 | 0.45 |      |
| 5      |      | 0.3  | 0.4  |      |     | 0.25 | 0.4  |      |      |      |

**3.5.3 예제 코드 실행해보기**

앞서 "직접 계산하기"에서는 예제 데이터셋의 평점 데이터를 사용하여 계산해 보았습니다. 이제부터는 데이터 파일과 예제 코드를 사용하여 "직접 계산하기"의 계산 결과에 대해 한번 더 확인해 볼 것입니다.

“직접 계산하기” 계산 결과

| 구분               | 사용자 | 아이템 | 원본 평점 | 정규화된 평점 | 설명                                                             |
|--------------------|--------|--------|-----------|---------------|------------------------------------------------------------------|
| 전체 소수 자릿수화 | u4     | i1     | 3         | 0.3           | 평점을 전체 평점의 최대 절대값으로 평점의 소수점을 이동시켜 변환 |
| 사용자 최소-최대화 |        |        |           | N/A           | 전체 평점만 대상으로 사용자 아이템 집단 평점은 변환 안함         |
| 아이템 최소-최대화 |        |        |           | N/A           | 전체 평점만 대상으로 사용자 아이템 집단 평점은 변환 안함         |


**3.5.3.1 구현 클래스 살펴보기**

먼저 예제 코드에서 사용하는 소수 자릿수 정규화가 구현된 DecimalScalingNormalizer 클래스를 살펴봅니다. DecimalScalingNormalizer 클래스는 Apache Spark ML 패키지의
추상 클래스인 Transformer 클래스를 상속받아 평점 데이터를 소수 자릿수화된 평점 데이터로 변환하는 transform 메서드를 구현한 클래스입니다.

다음 그림은 UML의 클래스 다이어그램 표기법을 사용하여 DecimalScalingNormalizer 클래스를 클래스 다이어그램으로 나타낸 것입니다.

![Download](https://github.com/r4tings/r4tings-recommender/raw/main/recommender-examples/src/test/puml/ch03/DecimalScaling_Class_Diagram.svg)

**[UML 클래스 다이어그램]**

DecimalScalingNormalizer 클래스는 소수 자릿수 정규화를 위해 필요한 매개변수의 설정이나 기본값 변경이 필요한 경우에는 필요에 따라 다음 코드와 같이 빌더 패턴을 사용하여 인스턴스를 생성할 수
있습니다.

```java
DecimalScalingNormalizer normalizer =
                new DecimalScalingNormalizer()
                        .setGroup(Group.USER)
                        .setGroupCol("user")
                        .setVerbose(true)
                        .setOutputCol("rating")
                        .setUserCol("user")
                        .setItemCol("item")
                        .setRatingCol("rating");
```

DecimalScalingNormalizer 클래스의 인스턴스에 설정 가능한 매개변수는 다음과 같습니다.


주요 매개변수

| 매개변수  | 유형    | 필수여부 | 기본값    | 설명                                                                                                    |
|-----------|---------|----------|-----------|---------------------------------------------------------------------------------------------------------|
| group     | Enum    | Ｘ       | \-        | 소수 자릿수 정규화 기준을 Enum 유형으로 설정(기본값/null: 전체, Group.USER: 사용자, Group.ITEM: 아이템) |
| groupCol  | String  | Ｘ       | \-        | 소수 자릿수 정규화 기준을 문자열로 설정(기본값/null: 전체, user: 사용자, item:아이템).                  |
| verbose   | boolean | Ｘ       | false     | 처리과정에 대한 정보를 출력할 것인지 여부 체크(기본값: false).                                          |
| userCol   | String  | Ｘ       | user      | 평점 데이터의 사용자 칼럼명(기본값: user)                                                               |
| itemCol   | String  | Ｘ       | item      | 평점 데이터의 아이템 칼럼명(기본값: item)                                                               |
| ratingCol | String  | Ｘ       | rating    | 평점 데이터의 평점 칼럼명(기본값: rating)                                                               |
| outputCol | String  | Ｘ       | ratingCol | 출력 칼럼명(기본값: ratingCol)으로 정규화된 평점                                                        |

생성된 DecimalScalingNormalizer 인스턴스는 RatingNormalizer 클래스에 구현된 transform 메서드를 사용하여 평점 데이터를 입력받아 평점을 소수 자릿수화된 평점으로 변환할 수
있습니다.

```java
Dataset<Row> normalizedRatingDS = normalizer.transform(ratingDS);
```
**3.5.3.2 예제 코드 살펴보기**

여기에서는 "직접 계산하기"의 계산 결과를 확인하기 위해 JUnit으로 작성된 예제 클래스의 소스 코드를 살펴봅니다. 다음은 r4tings-recommender 라이브러리에 포함된 소수 자릿수 정규화를 위한 구현
클래스인 DecimalScalingNormalizer 클래스를 이용하여 "직접 계산하기"의 계산 결과를 확인하기 위한 DecimalScalingTest 클래스의 decimalScalingNormalize 테스트
메서드입니다.

DecimalScalingTest.java

```java
01:	package com.r4tings.recommender.examples.ch03;
02:	
03:	import com.r4tings.recommender.common.ml.param.Group;
04:	import com.r4tings.recommender.data.normalize.DecimalScalingNormalizer;
05:	import com.r4tings.recommender.test.AbstractSparkTests;
06:	import org.apache.spark.sql.Dataset;
07:	import org.apache.spark.sql.Row;
08:	import org.junit.jupiter.params.ParameterizedTest;
09:	import org.junit.jupiter.params.provider.CsvSource;
10:	
11:	import java.util.Objects;
12:	
13:	import static org.apache.spark.sql.functions.col;
14:	import static org.junit.jupiter.api.Assertions.assertEquals;
15:	import static org.junit.jupiter.api.Assertions.assertThrows;
16:	
17:	public class DecimalScalingTest extends AbstractSparkTests {
18:	
19:	  @ParameterizedTest
20:	  @CsvSource({
21:	    "'dataset/r4tings, ratings.parquet',     , true, '                                              u4, i1,  0.3'",
22:	    "'dataset/r4tings, ratings.parquet', USER, true, 'The requested operation is not supported. - user,   ,     '",
23:	    "'dataset/r4tings, ratings.parquet', ITEM, true, 'The requested operation is not supported. - item,   ,     '",
24:	  })
25:	  void decimalScalingNormalize(
26:	      @ConvertPathString String path,
27:	      Group group,
28:	      Boolean verbose,
29:	      @ConvertStringArray String[] expectations) {
30:	
31:	    Dataset<Row> ratingDS = spark.read().load(path);
32:	
33:	    DecimalScalingNormalizer normalizer =
34:	        new DecimalScalingNormalizer().setGroup(group).setVerbose(verbose);
35:	
36:	    if (Objects.isNull(group)) {
37:	      Dataset<Row> normalizedRatingDS = normalizer.transform(ratingDS);
38:	
39:	      double actual =
40:	          normalizedRatingDS
41:	              .where(
42:	                  col(normalizer.getUserCol())
43:	                      .equalTo(expectations[0])
44:	                      .and(col(normalizer.getItemCol()).equalTo(expectations[1])))
45:	              .select(normalizer.getOutputCol())
46:	              .head()
47:	              .getDouble(0);
48:	
49:	      assertEquals(Double.parseDouble(expectations[2]), actual, 1.0e-7);
50:	    } else {
51:	      UnsupportedOperationException exception =
52:	          assertThrows(UnsupportedOperationException.class, () -> normalizer.transform(ratingDS));
53:	
54:	      assertEquals(expectations[0], exception.getMessage());
55:	    }
56:	  }
57:	}
```

소스 코드에서 볼 수 있듯이 대부분 코드는 테스트를 처리하기 위한 것이지만 기본 흐름은 매우 단순합니다. 먼저 ❶ 매개변수를 바꿔가면서 실행하고 결과를 확인하기 위한 CSV 형식의 인자 목록을 설정합니다(
20\~24행). 반복 실행되는 decimalScalingNormalize 메서드에서는 테스트 인자들을 매개변수로 받습니다. 다음으로 ❷ Parquet 유형의 평점 데이터를 읽어 들이고(31행) ❸
DecimalScalingNormalizer 클래스의 인스턴스 생성하여(63행) ❹ 평점 데이터를 전달하여 정규화합니다(45행). 마지막으로 ❺ "직접 계산하기"에서 계산해 본 특정 사용자와 아이템에 해당하는
기댓값(Expected)과 예제 코드의 실행 결과인 실제 값(Actual)의 소수 자릿수 7자리까지 비교합니다(61행).

**3.5.3.3 실행 결과 확인하기**

여기에서는 앞서 살펴본 테스트 클래스인 DecimalScalingTest 클래스의 테스트 메서드인 decimalScalingNormalize 실행 결과를 살펴봅니다. 다음과 같이 명령줄 인터페이스(CLI,
Command line interface)에서 빌드 도구인 Gradle Wrapper로 DecimalScalingTest클래스의 테스트 메서드인 decimalScalingNormalize를 실행해 봅니다.

```
./gradlew :recommender-examples:test --tests com.r4tings.recommender.examples.ch03.DecimalScalingTest.decimalScalingNormalize
```
테스트 메서드가 실행되면 직접 계산하기에서 다룬 결과를 확인하기 위해 설정한 테스트 인자 목록을 테스트 메서드의 매개변수에 대입해가며 반복 실행되어 결과가 출력됩니다.

```java
@ParameterizedTest
@CsvSource({
  "'dataset/r4tings, ratings.parquet',     , true, '                                              u4, i1,  0.3'",
  "'dataset/r4tings, ratings.parquet', USER, true, 'The requested operation is not supported. - user,   ,     '",
  "'dataset/r4tings, ratings.parquet', ITEM, true, 'The requested operation is not supported. - item,   ,     '",
})
```

다음은 반복 실행 테스트를 위한 테스트 인자 목록입니다

테스트 인자 목록

| 구분                 | 데이터 경로                     | 그룹 | 상세출력                                         | 사용자 | 아이템 | 정규화된 평점 |
|----------------------|---------------------------------|------|--------------------------------------------------|--------|--------|---------------|
| 전체 소수 자릿수화   | dataset/r4tings/ratings.parquet |      | true                                             | u4     | i1     | 0             |
| 사용자 소수 자릿수화 | dataset/r4tings/ratings.parquet | USER | The requested operation is not supported. - user |        |        |               |
| 아이템 소수 자릿수화 | dataset/r4tings/ratings.parquet | ITEM | The requested operation is not supported. – item |        |        |               |


```
PS C:/r4tings/r4tings-recommender>./gradlew :recommender-examples:test --tests com.r4tings.recommender.examples.ch03.DecimalScalingTest.decimalScalingNormalize
⋮
- 생략 - 
⋮
DecimalScalingTest > [1] dataset/r4tings, ratings.parquet, null, true,                                               u4, i1,  0.3 STANDARD_OUT
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 35 params:malScalingTest
    group: group column name:[item, user] (undefined)
    itemCol: item column name  (default: item)
    outputCol: output column name (default: output)
    ratingCol: rating column name (default: rating)
    userCol: user column name  (default: user)
    verbose: Enable verbose logging (default: false, current: true)
⋮
- 생략 - 
⋮
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 46
    ratingDS.count:  30
    ratingDS.schema: struct<user:string,item:string,rating:double>
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|0.5000000|5.0000000|1.0000000|         |         |3.0000000|3.5000000|         |5.0000000|2.5000000|
    |  u2|3.0000000|2.0000000|3.5000000|2.0000000|4.0000000|         |4.0000000|         |         |1.0000000|
    |  u3|         |3.5000000|1.0000000|3.5000000|4.0000000|1.0000000|         |         |3.5000000|         |
    |  u4|3.0000000|5.0000000|         |0.5000000|         |3.5000000|         |3.5000000|4.5000000|         |
    |  u5|         |3.0000000|4.0000000|         |         |2.5000000|4.0000000|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+

    [INFO ] c.r.r.d.n.DecimalScalingNormalizer.compute 30 max: 5.0 exponent: 1
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 61
    normalizedRatingDS.count:  30
    normalizedRatingDS.schema: struct<user:string,item:string,rating:double> Test
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|0.0500000|0.5000000|0.1000000|         |         |0.3000000|0.3500000|         |0.5000000|0.2500000|
    |  u2|0.3000000|0.2000000|0.3500000|0.2000000|0.4000000|         |0.4000000|         |         |0.1000000|
    |  u3|         |0.3500000|0.1000000|0.3500000|0.4000000|0.1000000|         |         |0.3500000|         |
    |  u4|0.3000000|0.5000000|         |0.0500000|         |0.3500000|         |0.3500000|0.4500000|         |
    |  u5|         |0.3000000|0.4000000|         |         |0.2500000|0.4000000|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+


DecimalScalingTest > [1] dataset/r4tings, ratings.parquet, null, true,                                               u4, i1,  0.3 PASSED

DecimalScalingTest > [2] dataset/r4tings, ratings.parquet, USER, true, The requested operation is not supported. - user,   ,      STANDARD_OUT
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 133 source:dataset/r4tings, ratings.parquet
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 175 source: The requested operation is not supported. - user,   ,
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 188 params: [The requested operation is not supported. - user]
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 35 params:
    group: group column name:[item, user] (current: user)
    itemCol: item column name  (default: item)
    outputCol: output column name (default: output)
    ratingCol: rating column name (default: rating)
    userCol: user column name  (default: user)
    verbose: Enable verbose logging (default: false, current: true)
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 46
    ratingDS.count:  30
    ratingDS.schema: struct<user:string,item:string,rating:double>
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|0.5000000|5.0000000|1.0000000|         |         |3.0000000|3.5000000|         |5.0000000|2.5000000|
    |  u2|3.0000000|2.0000000|3.5000000|2.0000000|4.0000000|         |4.0000000|         |         |1.0000000|
    |  u3|         |3.5000000|1.0000000|3.5000000|4.0000000|1.0000000|         |         |3.5000000|         |
    |  u4|3.0000000|5.0000000|         |0.5000000|         |3.5000000|         |3.5000000|4.5000000|         |
    |  u5|         |3.0000000|4.0000000|         |         |2.5000000|4.0000000|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+


DecimalScalingTest > [2] dataset/r4tings, ratings.parquet, USER, true, The requested operation is not supported. - user,   ,      PASSED

DecimalScalingTest > [3] dataset/r4tings, ratings.parquet, ITEM, true, The requested operation is not supported. - item,   ,      STANDARD_OUT
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 133 source:dataset/r4tings, ratings.parquet
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 175 source: The requested operation is not supported. - item,   ,
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 188 params: [The requested operation is not supported. - item]
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 35 params:
    group: group column name:[item, user] (current: item)
    itemCol: item column name  (default: item)
    outputCol: output column name (default: output)
    ratingCol: rating column name (default: rating)
    userCol: user column name  (default: user)
    verbose: Enable verbose logging (default: false, current: true)
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 46
    ratingDS.count:  30
    ratingDS.schema: struct<user:string,item:string,rating:double>
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|0.5000000|5.0000000|1.0000000|         |         |3.0000000|3.5000000|         |5.0000000|2.5000000|
    |  u2|3.0000000|2.0000000|3.5000000|2.0000000|4.0000000|         |4.0000000|         |         |1.0000000|
    |  u3|         |3.5000000|1.0000000|3.5000000|4.0000000|1.0000000|         |         |3.5000000|         |
    |  u4|3.0000000|5.0000000|         |0.5000000|         |3.5000000|         |3.5000000|4.5000000|         |
    |  u5|         |3.0000000|4.0000000|         |         |2.5000000|4.0000000|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+


DecimalScalingTest > [3] dataset/r4tings, ratings.parquet, ITEM, true, The requested operation is not supported. - item,   ,      PASSED
⋮
- 생략 - 
⋮
```

이 실행 결과에서 볼 수 있듯이 설정한 테스트 인자 목록에 따라 예상대로 실제 값이 반환되어 ❶ 소수 자릿수화 ❷ 사용자 소수 자릿수화 ❸ 아이템 소수 자릿수화에 대한 테스트 케이스가 성공적으로 종료(PASSED)
되었음을 확인할 수 있습니다. 또한, 실행 결과는 "직접 계산하기"에서 계산해 본 내용을 쉽게 확인하기 위해 처리 과정에서 파생된 상세 출력 정보도 함께 보여주고 있습니다.

**3.5.3.4 R 패키지로 확인해보기**

다음은 R 패키지를 이용하여 "직접 계산하기"의 계산 결과를 확인하기 위해 작성된 R 스크립트입니다.

**DecimalScalingTest.R**

```r
01:	if (!require('data.table')) install.packages('data.table'); library('data.table')
02:	if (!require('recommenderlab')) install.packages('recommenderlab'); library('recommenderlab')
03:	if (!require('rknn')) install.packages('rknn'); library('rknn')
04:	
05:	filePath <- file.path("C:/r4tings/r4tings-recommender/dataset")
06:	# filePath <- file.path("C:/r4tings/r4tings-recommender/dataset")
07:	
08:	list.files(filePath)
09:	setwd(filePath)
10:	
11:	###################
12:	# Load Dataset    # 
13:	###################
14:	
15:	system.time(
16:	  ratings.dt <-
17:	    fread(
18:	      "r4tings/ratings.csv",
19:	      verbose = FALSE,
20:	      encoding = "UTF-8"
21:	    )
22:	)
23:	
24:	ratings.dt
25:	
26:	cat("\014")
27:	
28:	####################
29:	# Decimal Scailing # 
30:	####################
31:	
32:	ratings.rrm <- as(ratings.dt, "realRatingMatrix")
33:	ratings.mat <- as(ratings.rrm, "matrix")
34:	(ratings.mat[, mixedsort(colnames(ratings.mat))])
35:	
36:	ratings.mat["u4", "i1"]
37:	
38:	ratings.mat[is.na(ratings.mat)] = 0
39:	normalized.mat <- normalize.decscale(ratings.mat)
40:	(normalized.mat[, mixedsort(colnames(normalized.mat))])
41:	
42:	normalized.mat["u4", "i1"]
```

이 R 스크립트는 소수 자릿수 정규화를 위한 rknn 패키지의 normalize.decscale 함수를 실행하고 결과를 확인하기 위한 방법을 설명합니다. 소스 코드에서 볼 수 있듯이 기본 흐름은 매우 단순합니다.
먼저 ❶ data.table 패키지의 fread 함수를 이용하여 CSV 유형의 평점 데이터를 읽어 들이고 (15행) ❷ recommenderlab 패키지에서 사용하는 realRatingMatrix 유형으로 변환하여
읽어 들인 평점 데이터를 출력합니다((32행\~36행). 다음으로 ❸ 사용자 소수 자릿수 정규화를 하고 정규화한 평점 데이터를 matrix 유형으로 변환하여 출력합니다(38행\~42행).

R 스크립트를 실행 후 출력된 결과는 다음과 같습니다.

```
> 
> ####################
> # Decimal Scailing # 
> ####################
> 
> ratings.rrm <- as(ratings.dt, "realRatingMatrix")
> ratings.mat <- as(ratings.rrm, "matrix")
> (ratings.mat[, mixedsort(colnames(ratings.mat))])
    i1  i2  i3  i4 i5  i6  i7  i8  i9 i10
u1 0.5 5.0 1.0  NA NA 3.0 3.5  NA 5.0 2.5
u2 3.0 2.0 3.5 2.0  4  NA 4.0  NA  NA 1.0
u3  NA 3.5 1.0 3.5  4 1.0  NA  NA 3.5  NA
u4 3.0 5.0  NA 0.5 NA 3.5  NA 3.5 4.5  NA
u5  NA 3.0 4.0  NA NA 2.5 4.0  NA  NA  NA
> 
> ratings.mat["u4", "i1"]
[1] 3
> 
> ratings.mat[is.na(ratings.mat)] = 0
> normalized.mat <- normalize.decscale(ratings.mat)
> (normalized.mat[, mixedsort(colnames(normalized.mat))])
     i1   i2   i3   i4  i5   i6   i7   i8   i9  i10
u1 0.05 0.50 0.10 0.00 0.0 0.30 0.35 0.00 0.50 0.25
u2 0.30 0.20 0.35 0.20 0.4 0.00 0.40 0.00 0.00 0.10
u3 0.00 0.35 0.10 0.35 0.4 0.10 0.00 0.00 0.35 0.00
u4 0.30 0.50 0.00 0.05 0.0 0.35 0.00 0.35 0.45 0.00
u5 0.00 0.30 0.40 0.00 0.0 0.25 0.40 0.00 0.00 0.00
> 
> normalized.mat["u4", "i1"]
[1] 0.3
> 
```

이 실행 결과에서 볼 수 있듯이 ❶ 소수 자릿수화 결과를 확인할 수 있습니다. 또한, 실행 결과가 "직접 계산하기"의 계산 결과와 같음을 확인할 수 있습니다.