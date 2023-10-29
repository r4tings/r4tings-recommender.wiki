**3.2 평균 중심 정규화**

평균 중심(Mean Centering) 정규화는 평점에서 평점 데이터의 평균을 빼주어 평점 데이터의 평균을 0으로 평균 중심으로 변환하는 것입니다. 즉, 평점 집합의 평균을 구하고 각 평점에서 평균을 뺀 값으로 정규화하는 것입니다. 이는 평균 중심화된 평점이 음수이면 원본 평점이 평균보다 낮고, 양수면 평균보다 높으며, 0인 경우에는 평균과 같다는 것을 나타냅니다. 즉 평균 평점에 비하여 개별 평점이 긍정적인지 부정적인지 판단할 수 있습니다.

또한, 평점을 평점 데이터의 평균값이 중심에 오게 이동하는 것으로 분산(Variation)은 동일하게 유지됩니다. 이렇게 평균 중심화된 평점을 표준편차로 나눠주면 다음 절에서 다룰 Z점수 정규화가 됩니다. 평균 중심화는 전체 평점의 평균을 중심으로 변환하는 전체 평균 중심화(Grand Mean Centering)와 각 집단(사용자 또는 아이템)의 평균을 중심으로 변환하는 집단 평균 중심화(Group Mean Centering)의 두 가지 방법이 있습니다.

**3.2.1 수식 살펴보기**

여기에서는 전체 평점의 평균값으로 중심화하는 전체 평균 중심화와 사용자 또는 아이템의 평점을 각 집단 평점의 평균값으로 중심화하는 집단 평균 중심화에 대한 수식을 살펴봅니다.

**3.2.1.1 전체 평균 중심화**

전체 평균 중심 정규화는 평점을 전체 평점의 평균값으로 중심화하는 것입니다.

전체 평균 중심 정규화는 다음과 같이 정의됩니다.

$${\hat r_{u,i}} = {r_{u,i}} - \mu $$

여기에서 ${r_{u,i}}$은 사용자 $u$가 아이템 $i$에 매긴 평점, $\mu $은 평점 집합 $R$의 평균입니다. 정규화된 평점은 정규화 과정에서 사용된 평점 집합 $R$의 평균을 알고 있다면 역정규화 할 수 있습니다.

평균 중심으로 정규화된 평점의 역정규화는 다음과 같이 정의됩니다.

$${\hat r_{u,i}} = {r_{u,i}} - \mu $$

여기에서 ${\hat r_{u,i}}$는 평균 중심화 된 평점, $\mu $은 평점 집합 $R$의 평균입니다.

**3.2.1.2 사용자 평균 중심화**

사용자 평균 중심 정규화는 사용자의 평점을 사용자 그룹의 평점 평균값으로 중심화하는 것입니다.

사용자 평균 중심 정규화는 다음과 같이 정의됩니다.

$${\hat r_{u,i}} = {r_{u,i}} - {\mu _u}$$

여기에서 ${r_{u,i}}$은 사용자 $u$가 아이템 $i$에 매긴 평점, ${\mu _u}$은 사용자 $u$에게 평가된 아이템 집합 ${I_u}$의 평점 평균입니다. 정규화된 평점은 정규화 과정에서 사용된 아이템 집합 ${I_u}$의 평점 평균을 알고 있다면 역정규화 할 수 있습니다.

사용자 평균 중심으로 정규화된 평점의 역정규화는 다음과 같이 정의됩니다.

$${r_{u,i}} = {\hat r_{u,i}} + {\mu _u}$$

여기에서 ${\hat r_{u,i}}$는 정규화된 평점, ${\mu _u}$은 아이템 집합 ${I_u}$의 평점 평균입니다.

**3.2.1.3 아이템 평균 중심화**

아이템 평균 중심화는 아이템의 평점을 아이템 그룹의 평점 평균값으로 중심화하는 것입니다.

아이템 평균 중심 정규화는 다음과 같이 정의됩니다.

$${\hat r_{u,i}} = {r_{u,i}} - {\mu _i}$$

여기에서 ${r_{u,i}}$은 아이템 $i$를 평가한 사용자 $u$의 평점, ${\mu _i}$은 아이템 $i$를 평가한 사용자 집합 ${U_i}$의 평점 평균입니다. 정규화된 평점은 정규화 과정에서 사용된 사용자 집합 ${U_i}$의 평점 평균을 알고 있다면 역정규화 할 수 있습니다.

아이템 평균 중심으로 정규화된 평점의 역정규화는 다음과 같이 정의됩니다.

$${r_{u,i}} = {\hat r_{u,i}} + {\mu _i}$$

여기에서 ${\hat r_{u,i}}$는 정규화된 평점, ${\mu _i}$은 사용자 집합 ${U_i}$의 평점 평균입니다.

**3.2.2 직접 계산해보기**

이제부터 예제 데이터셋을 사용하여 앞서 살펴본 수식으로 직접 계산해 볼 것입니다. 다음 표는 평점 데이터를 사용자는 행, 아이템은 열로 나타낸 것입니다.

**예제 데이터셋의 평점 데이터**

|     | ${i_1}$|${i_2}$|${i_3}$|${i_4}$|${i_5}$|${i_6}$|${i_7}$|${i_8}$|${i_9}$|${i_{10}}$|
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| ${u_1}$| 0.5 | 5   | 1   |     |     | 3   | 3.5 |     | 5   | 2.5 |
| ${u_2}$| 3   | 2   | 3.5 | 2   | 4   |     | 4   |     |     | 1   |
| ${u_3}$|     | 3.5 | 1   | 3.5 | 4   | 1   |     |     | 3.5 |     |
| ${u_4}$| 3   | 5   |     | 0.5 |     | 3.5 |     | 3.5 | 4.5 |     |
| ${u_5}$|     | 3   | 4   |     |     | 2.5 | 4   |     |     |     |


**3.2.2.1 전체 평균 중심화**

예를 들어 사용자 ${u_4}$가 아이템 ${i_1}$에 매긴 평점 3을 평균 중심화로 정규화해 봅니다. 여기에서 평점 평균은 전체 평점 데이터의 평균으로
$\frac{{90}}{{30}} = 3$입니다. 따라서 전체 평균 중심으로 정규화된 평점은 사용자 ${u_4}$가 아이템 ${i_1}$에 매긴 평점 3에서 전체 평점 평균인 3을 뺀 0이 됩니다.

$${\hat r_{4,1}} = 3 - 3 = 0$$

정규화된 평점은 정규화 과정에서 사용된 전체 평점 평균을 알고 있다면 원본 평점으로 역정규화 할 수 있습니다.

$${r_{4,1}} = 0 + 3 = 3$$

다음 표는 직접 계산한 결괏값을 나타낸 것입니다.

계산 결과

| 원본 평점 | 평점 평균 | 정규화된 평점 | 역정규화된 평점 |
|-----------|-----------|---------------|-----------------|
| 3         | 3         | 0             | 3               |

같은 방법으로 전체 평균 중심화로 모두 정규화해 봅니다.

다음 표는 전체 평균 중심으로 정규화된 평점 데이터를 나타낸 것입니다.

사용자 평균 중심화 평점 데이터

| 아이템 | 1    | 2   | 3   | 4    | 5   | 6    | 7   | 8   | 9   | 10   |
|--------|------|-----|-----|------|-----|------|-----|-----|-----|------|
| 1      | -2.5 | 2   | -2  |      |     | 0    | 0.5 |     | 2   | -0.5 |
| 2      | 0    | -1  | 0.5 | -1   | 1   |      | 1   |     |     | -2   |
| 3      |      | 0.5 | -2  | 0.5  | 1   | -2   |     |     | 0.5 |      |
| 4      | 0    | 2   |     | -2.5 |     | 0.5  |     | 0.5 | 1.5 |      |
| 5      |      | 0   | 1   |      |     | -0.5 | 1   |     |     |      |


**3.2.2.2 사용자 평균 중심화**

예를 들어 사용자 ${u_4}$가 아이템 ${i_1}$에 매긴 평점을 사용자 평균 중심으로 정규화해 봅니다. 다음 표는 사용자 ${u_4}$가 아이템에 매긴 평점을 나타낸 것입니다.

다음 표는 평점 데이터의 사용자 평점 평균을 나타낸 것입니다.

평점 데이터의 사용자 평점 평균

| 사용자    | 1           | 2           | 3    | 4           | 5     |
|-----------|-------------|-------------|------|-------------|-------|
| 평점 평균 | 2.928571429 | 2.785714286 | 2.75 | 3.333333333 | 3.375 |

여기에서 사용자 ${u_4}$가 평가한 아이템의 평점 평균은 $\frac{{20}}{6} = 3.333333\dot 3$입니다. 사용자 평균 중심으로 정규화된 평점은 사용자 ${u_4}$가 아이템 ${i_1}$에 매긴 평점에서 사용자 ${u_4}$의 평점 평균을 뺀 $- 3.333333\dot 3$이 됩니다.

$$\hat{r}_{4,1} = 3  - 3.333333\dot 3 = - 0.333333\dot 3$$

Tip:

여기에서는 설명의 편의상 계산 결과를 소수 자릿수 7자리(8자리에서 반올림)까지만 표기합니다.

정규화된 평점은 정규화 과정에서 사용된 사용자 ${u_4}$가 평가한 아이템의 평점 평균을 알고 있다면 원본 평점으로 역정규화 할 수 있습니다.

$${r_{4,1}} =  - 0.333333\dot 3 + 3.333333\dot 3 = 3$$

다음 표는 직접 계산한 결괏값을 나타낸 것입니다.

계산 결과

| 원본 평점 | 평점 평균 | 정규화된 평점 | 역정규화된 평점 |
|-----------|-----------|---------------|-----------------|
| 3         | 3.3333333 | -0.3333333    | 3               |


같은 방법으로 사용자 평균 중심화로 모두 정규화해 봅니다.

다음 표는 사용자 평균 중심으로 정규화된 평점 데이터를 나타낸 것입니다.

사용자 평균 중심화 평점 데이터

| 아이템 | 1          | 2          | 3          | 4          | 5         | 6         | 7         | 8         | 9         | 10         |
|--------|------------|------------|------------|------------|-----------|-----------|-----------|-----------|-----------|------------|
| 1      | -2.4285714 | 2.0714286  | -1.9285714 |            |           | 0.0714286 | 0.5714286 |           | 2.0714286 | -0.4285714 |
| 2      | 0.2142857  | -0.7857143 | 0.7142857  | -0.7857143 | 1.2142857 |           | 1.2142857 |           |           | -1.7857143 |
| 3      |            | 0.75       | -1.75      | 0.75       | 1.25      | -1.75     |           |           | 0.75      |            |
| 4      | -0.3333333 | 1.6666667  |            | -2.8333333 |           | 0.1666667 |           | 0.1666667 | 1.1666667 |            |
| 5      |            | -0.375     | 0.625      |            |           | -0.875    | 0.625     |           |           |            |

**3.2.2.3 아이템 평균 중심화**

예를 들어 사용자 ${u_4}$가 아이템 ${i_1}$에 매긴 평점을 아이템 평균 중심으로 정규화해 봅니다.

다음 표는 평점 데이터의 아이템 평점 평균을 나타낸 것입니다.

평점 데이터의 아이템 평점 평균

| 아이템    | 1           | 2   | 3     | 4   | 5   | 6   | 7           | 8   | 9           | 10   |
|-----------|-------------|-----|-------|-----|-----|-----|-------------|-----|-------------|------|
| 평점 평균 | 2.166666667 | 3.7 | 2.375 | 2   | 4   | 2.5 | 3.833333333 | 3.5 | 4.333333333 | 1.75 |


여기에서 아이템 ${i_1}$을 평가한 사용자의 평점 평균은 $\frac{{6.5}}{3} = 2.166666\dot 6$입니다. 아이템 평균 중심으로 정규화된 평점은 아이템 ${i_1}$을 평가한 사용자 ${u_4}$의 평점에서 아이템 ${i_1}$의 평점 평균을 뺀 0.8333333이 됩니다.

$${\hat r_{4,1}} = 3 - 2.1666666 = 0.8333333$$

정규화된 평점은 정규화 과정에서 사용된 아이템 ${i_1}$을 평가한 사용자의 평점 평균을 알고 있다면 원본 평점으로 역정규화 할 수 있습니다.

$${r_{4,1}} = 0.8333333 + 2.1666666 = 3$$

다음 표는 직접 계산한 결괏값을 나타낸 것입니다.

계산 결과

| 원본 평점 | 평점 평균 | 정규화된 평점 | 역정규화된 평점 |
|-----------|-----------|---------------|-----------------|
| 3         | 2.1666666 | 0.8333333     | 3               |

같은 방법으로 아이템 평균 중심화로 모두 정규화해 봅니다.

다음 표는 아이템 평균 중심으로 정규화된 평점 데이터를 나타낸 것입니다.

아이템 평균 중심화 평점 데이터

| 아이템 | 1          | 2    | 3      | 4    | 5   | 6    | 7          | 8   | 9          | 10    |
|--------|------------|------|--------|------|-----|------|------------|-----|------------|-------|
| 1      | -1.6666667 | 1.3  | -1.375 |      |     | 0.5  | -0.3333333 |     | 0.6666667  | 0.75  |
| 2      | 0.8333333  | -1.7 | 1.125  | 0    | 0   |      | 0.1666667  |     |            | -0.75 |
| 3      |            | -0.2 | -1.375 | 1.5  | 0   | -1.5 |            |     | -0.8333333 |       |
| 4      | 0.8333333  | 1.3  |        | -1.5 |     | 1    |            | 0   | 0.1666667  |       |
| 5      |            | -0.7 | 1.625  |      |     | 0    | 0.1666667  |     |            |       |

**3.2.3 예제 코드 실행해보기**

앞서 "직접 계산하기"에서는 예제 데이터셋의 평점 데이터를 사용하여 계산해 보았습니다. 이제부터는 데이터 파일과 예제 코드를 사용하여 "직접 계산하기"의 계산 결과에 대해 한번 더 확인해 볼 것입니다.

“직접 계산하기”의 결과

| 구분               | 사용자 | 아이템 | 원본 평점 | 정규화된 평점 | 설명                                                         |
|--------------------|--------|--------|-----------|---------------|--------------------------------------------------------------|
| 전체 평균 중심화   | u4     | i1     | 3         | 0             | 평점을 전체 평점의 평균값으로 중심화                         |
| 사용자 평균 중심화 |        |        |           | -0.3333333    | 각 사용자 그룹의 평점을 사용자 그룹의 평점 평균값으로 중심화 |
| 아이템 평균 중심화 |        |        |           | 0.8333333     | 각 아이템 그룹의 평점을 아이템 그룹의 평점 평균값으로 중심화 |

**3.2.3.1 구현 클래스 살펴보기**

먼저 예제 코드에서 사용하는 평균 중심 정규화가 구현된 MeanCenteringNormalizer 클래스를 살펴봅니다. MeanCenteringNormalizer 클래스는 Apache Spark ML 패키지의 추상
클래스인 Transformer 클래스를 상속받아 평점 데이터를 평균 중심화된 평점 데이터로 변환하는 transform 메서드를 구현한 클래스입니다.

다음 그림은 UML 클래스 다이어그램 표기법을 사용하여 MeanCenteringNormalizer 클래스를 클래스 다이어그램으로 나타낸 것입니다.

![Download](https://github.com/r4tings/r4tings-recommender/raw/main/recommender-examples/src/test/puml/ch03/MeanCenteringNormalizer_Class_Diagram.svg)

**[UML 클래스 다이어그램]**

MeanCenteringNormalizer 클래스는 평균 중심 정규화를 위해 필요한 매개변수의 설정이나 기본값 변경이 필요한 경우에는 필요에 따라 다음의 코드와 같이 빌더 패턴을 사용하여 인스턴스를 생성할 수 있습니다.

```java
MeanCenteringNormalizer normalizer =
                new MeanCenteringNormalizer()
                        .setGroup(Group.USER)
                        .setGroupCol("user")
                        .setVerbose(true)
                        .setOutputCol("rating")
                        .setUserCol("user")
                        .setItemCol("item")
                        .setRatingCol("rating");
```

MeanCenteringNormalizer 클래스의 인스턴스에 설정 가능한 매개변수는 다음과 같습니다.

주요 매개변수

| 매개변수  | 유형    | 필수여부 | 기본값    | 설명                                                                                             |
|-----------|---------|----------|-----------|--------------------------------------------------------------------------------------------------|
| group     | Enum    | Ｘ       | \-        | 평점 정규화 기준을 Enum 유형으로 설정(기본값/null: 전체, Group.USER: 사용자, Group.ITEM: 아이템) |
| groupCol  | String  | Ｘ       | \-        | 평점 정규화 기준을 문자열로 설정(기본값/null: 전체, user: 사용자, item:아이템).                  |
| verbose   | boolean | Ｘ       | false     | 처리과정에 대한 정보를 출력할 것인지 여부 체크(기본값: false).                                   |
| userCol   | String  | Ｘ       | user      | 평점 데이터의 사용자 칼럼명(기본값: user)                                                        |
| itemCol   | String  | Ｘ       | item      | 평점 데이터의 아이템 칼럼명(기본값: item)                                                        |
| ratingCol | String  | Ｘ       | rating    | 평점 데이터의 평점 칼럼명(기본값: rating)                                                        |
| outputCol | String  | Ｘ       | ratingCol | 출력 칼럼명(기본값: ratingCol)으로 정규화된 평점                                                 |

생성된 MeanCenteringNormalizer 인스턴스는 RatingNormalizer 클래스에 구현된 transform 메서드를 사용하여 평점 데이터를 입력받아 평점을 평균 중심화된 평점으로 변환할 수 있습니다.

```java
Dataset<Row> normalizedRatingDS = normalizer.transform(ratingDS);
```

**3.2.3.2 예제 코드 살펴보기**

여기에서는 "직접 계산하기"의 계산 결과를 확인하기 위해 JUnit으로 작성된 예제 클래스의 소스 코드를 살펴봅니다. 다음은 r4tings-recommender 라이브러리에 포함된 평균 중심화 정규화를 위한 구현 클래스인 MeanCenteringNormalizer 클래스를 이용하여 "직접 계산하기"의 계산 결과를 확인하기 위한 MeanCenteringTest 클래스의 meanCenteringNormalize 테스트 메서드입니다.

MeanCenteringTest.java

```java
01:	package com.r4tings.recommender.examples.ch03;
02:	
03:	import com.r4tings.recommender.common.ml.param.Group;
04:	import com.r4tings.recommender.data.scale.MeanCenteringNormalizer;
05:	import com.r4tings.recommender.test.AbstractSparkTests;
06:	import org.apache.spark.sql.Dataset;
07:	import org.apache.spark.sql.Row;
08:	import org.junit.jupiter.params.ParameterizedTest;
09:	import org.junit.jupiter.params.provider.CsvSource;
10:	
11:	import static org.apache.spark.sql.functions.col;
12:	import static org.junit.jupiter.api.Assertions.assertEquals;
13:	
14:	public class MeanCenteringTest extends AbstractSparkTests {
15:	
16:	  @ParameterizedTest
17:	  @CsvSource({
18:	    "'dataset/r4tings, ratings.parquet',     , true, 'u4, i1,  0d       '",
19:	    "'dataset/r4tings, ratings.parquet', USER, true, 'u4, i1, -0.3333333'",
20:	    "'dataset/r4tings, ratings.parquet', ITEM, true, 'u4, i1,  0.8333333'",
21:	  })
22:	  void meanCenteringNormalize(
23:	      @ConvertPathString String path,
24:	      Group group,
25:	      Boolean verbose,
26:	      @ConvertStringArray String[] expectations) {
27:	
28:	    Dataset<Row> ratingDS = spark.read().load(path);
29:	
30:	    MeanCenteringNormalizer normalizer =
31:	        new MeanCenteringNormalizer().setGroup(group).setVerbose(verbose);
32:	
33:	    Dataset<Row> normalizedRatingDS = normalizer.transform(ratingDS);
34:	
35:	    double actual =
36:	        normalizedRatingDS
37:	            .where(
38:	                col(normalizer.getUserCol())
39:	                    .equalTo(expectations[0])
40:	                    .and(col(normalizer.getItemCol()).equalTo(expectations[1])))
41:	            .select(normalizer.getOutputCol())
42:	            .head()
43:	            .getDouble(0);
44:	
45:	    assertEquals(Double.parseDouble(expectations[2]), actual, 1.0e-7);
46:	  }
47:	}
```

소스 코드에서 볼 수 있듯이 대부분 코드는 테스트를 처리하기 위한 것이지만 기본 흐름은 매우 단순합니다. 먼저 ❶ 매개변수를 바꿔가면서 실행하고 결과를 확인하기 위한 CSV 형식의 인자 목록을 설정합니다(17\~21행). 반복 실행되는 meanCenteringNormalize 메서드에서는 테스트 인자들을 매개변수로 받습니다. 다음으로 ❷ Parquet 유형의 평점 데이터를 읽어 들이고(28행) ❸ MeanCenteringNormalizer 클래스의 인스턴스를 생성하여(30행\~31행) ❹ 평점 데이터를 전달하여 정규화합니다(45행). 마지막으로 ❺ "직접 계산하기"에서 계산해 본 특정 사용자와 아이템에 해당하는 기댓값(Expected)과 예제 코드의 실행 결과인 실제 값(Actual)의 소수 자릿수 7자리까지 비교합니다(61행).

**3.2.3.3 실행 결과 확인하기**

여기에서는 앞서 살펴본 테스트 클래스인 MeanCenteringTest 클래스의 테스트 메서드인 meanCenteringNormalize 실행 결과를 살펴봅니다. 다음과 같이 명령줄 인터페이스(CLI, Command line interface)에서 빌드 도구인 Gradle Wrapper로 MeanCenteringTest 클래스의 테스트 메서드인 meanCenteringNormalize를 실행해 봅니다.

```
./gradlew :recommender-examples:test --tests com.r4tings.recommender.examples.ch03.MeanCenteringTest.meanCenteringNormalize
```

테스트 메서드가 실행되면 직접 계산하기에서 다룬 결과를 확인하기 위해 설정한 테스트 인자 목록을 테스트 메서드의 매개변수에 대입해가며 반복 실행되어 결과가 출력됩니다.

```java
@ParameterizedTest
@CsvSource({
  "'dataset/r4tings, ratings.parquet',     , true, 'u4, i1,  0d       '",
  "'dataset/r4tings, ratings.parquet', USER, true, 'u4, i1, -0.3333333'",
  "'dataset/r4tings, ratings.parquet', ITEM, true, 'u4, i1,  0.8333333'",
})
```

다음은 반복 실행 테스트를 위한 테스트 인자 목록입니다.

테스트 인자 목록

| 구분               | 데이터 경로                     | 그룹 | 상세출력 | 사용자 | 아이템 | 정규화된 평점 |
|--------------------|---------------------------------|------|----------|--------|--------|---------------|
| 전체 평균 중심화   | dataset/r4tings/ratings.parquet |      | true     | u4     | i1     | 0             |
| 사용자 평균 중심화 | dataset/r4tings/ratings.parquet | USER | true     | u4     | i1     | -0.3333333    |
| 아이템 평균 중심화 | dataset/r4tings/ratings.parquet | ITEM | true     | u4     | i1     | 0.8333333     |

Note:

예제 코드에서 사용되는 예제 데이터셋의 평점 데이터는 기본값에 적절한 칼럼명을 따르고 있어, 여기에서는 별도로 컬럼명 인자들(userCol, itemCol, ratingCol, outputCol)은 설정하지 않지만 상세 출력을 위한 verbose 인자는 모두 활성화(true)하여 구현 클래스의 처리 과정에서 사용되거나 파생된 정보를 로그로 출력합니다. 이를 위해 Gradle Build 스크립트의 Test 태스크의 testLogging 이벤트에 표준 출력과 표준 에러를 추가하였습니다.

```groovy
tasks.withType<Test> {
    testLogging {
        events = setOf(TestLogEvent.PASSED, TestLogEvent.SKIPPED, TestLogEvent.FAILED, TestLogEvent.STANDARD_OUT, TestLogEvent.STANDARD_ERROR)
    }
}
```


```
./gradlew :recommender-examples:test --tests com.r4tings.recommender.examples.ch03.MeanCenteringTest.meanCenteringNormalize
⋮
- 생략 - 
⋮
MeanCenteringTest > [1] dataset/r4tings, ratings.parquet, null, true, u4, i1,  0d        STANDARD_OUT
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 35 params:CenteringTest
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

    [INFO ] c.r.r.d.n.MeanCenteringNormalizer.compute 30 overall mean: 3.0
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 61
    normalizedRatingDS.count:  30
    normalizedRatingDS.schema: struct<user:string,item:string,rating:double> est
    +----+----------+----------+----------+----------+---------+----------+---------+---------+---------+----------+
    |user|        i1|        i2|        i3|        i4|       i5|        i6|       i7|       i8|       i9|       i10|
    +----+----------+----------+----------+----------+---------+----------+---------+---------+---------+----------+
    |  u1|-2.5000000| 2.0000000|-2.0000000|          |         | 0.0000000|0.5000000|         |2.0000000|-0.5000000|
    |  u2| 0.0000000|-1.0000000| 0.5000000|-1.0000000|1.0000000|          |1.0000000|         |         |-2.0000000|
    |  u3|          | 0.5000000|-2.0000000| 0.5000000|1.0000000|-2.0000000|         |         |0.5000000|          |
    |  u4| 0.0000000| 2.0000000|          |-2.5000000|         | 0.5000000|         |0.5000000|1.5000000|          |
    |  u5|          | 0.0000000| 1.0000000|          |         |-0.5000000|1.0000000|         |         |          |
    +----+----------+----------+----------+----------+---------+----------+---------+---------+---------+----------+


MeanCenteringTest > [1] dataset/r4tings, ratings.parquet, null, true, u4, i1,  0d        PASSED

MeanCenteringTest > [2] dataset/r4tings, ratings.parquet, USER, true, u4, i1, -0.3333333 STANDARD_OUT
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 133 source:dataset/r4tings, ratings.parquet
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 175 source: u4, i1, -0.3333333
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 188 params: [u4, i1, -0.3333333]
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

    [INFO ] c.r.r.d.n.MeanCenteringNormalizer.compute 46 groupStatsDS: 5
    +----+------------------+
    |user|              mean|
    +----+------------------+
    |  u1|2.9285714285714284|
    |  u2|2.7857142857142856|
    |  u3|              2.75|
    |  u4|3.3333333333333335|
    |  u5|             3.375|
    +----+------------------+

    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 61
    normalizedRatingDS.count:  30
    normalizedRatingDS.schema: struct<user:string,item:string,rating:double,mean:double>
    +----+----------+----------+----------+----------+---------+----------+---------+---------+---------+----------+
    |user|        i1|        i2|        i3|        i4|       i5|        i6|       i7|       i8|       i9|       i10|
    +----+----------+----------+----------+----------+---------+----------+---------+---------+---------+----------+
    |  u1|-2.4285714| 2.0714286|-1.9285714|          |         | 0.0714286|0.5714286|         |2.0714286|-0.4285714|
    |  u2| 0.2142857|-0.7857143| 0.7142857|-0.7857143|1.2142857|          |1.2142857|         |         |-1.7857143|
    |  u3|          | 0.7500000|-1.7500000| 0.7500000|1.2500000|-1.7500000|         |         |0.7500000|          |
    |  u4|-0.3333333| 1.6666667|          |-2.8333333|         | 0.1666667|         |0.1666667|1.1666667|          |
    |  u5|          |-0.3750000| 0.6250000|          |         |-0.8750000|0.6250000|         |         |          |
    +----+----------+----------+----------+----------+---------+----------+---------+---------+---------+----------+


MeanCenteringTest > [2] dataset/r4tings, ratings.parquet, USER, true, u4, i1, -0.3333333 PASSED

MeanCenteringTest > [3] dataset/r4tings, ratings.parquet, ITEM, true, u4, i1,  0.8333333 STANDARD_OUT
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 133 source:dataset/r4tings, ratings.parquet
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 175 source: u4, i1,  0.8333333
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 188 params: [u4, i1, 0.8333333]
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

    [INFO ] c.r.r.d.n.MeanCenteringNormalizer.compute 46 groupStatsDS: 10
    +----+------------------+
    |item|              mean|
    +----+------------------+
    |  i1|2.1666666666666665|
    |  i2|               3.7|
    |  i3|             2.375|
    |  i4|               2.0|
    |  i5|               4.0|
    |  i6|               2.5|
    |  i7|3.8333333333333335|
    |  i8|               3.5|
    |  i9| 4.333333333333333|
    | i10|              1.75|
    +----+------------------+

    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 61
    normalizedRatingDS.count:  30
    normalizedRatingDS.schema: struct<item:string,user:string,rating:double,mean:double>
    +----+----------+----------+----------+----------+---------+----------+----------+---------+----------+----------+
    |user|        i1|        i2|        i3|        i4|       i5|        i6|        i7|       i8|        i9|       i10|
    +----+----------+----------+----------+----------+---------+----------+----------+---------+----------+----------+
    |  u1|-1.6666667| 1.3000000|-1.3750000|          |         | 0.5000000|-0.3333333|         | 0.6666667| 0.7500000|
    |  u2| 0.8333333|-1.7000000| 1.1250000| 0.0000000|0.0000000|          | 0.1666667|         |          |-0.7500000|
    |  u3|          |-0.2000000|-1.3750000| 1.5000000|0.0000000|-1.5000000|          |         |-0.8333333|          |
    |  u4| 0.8333333| 1.3000000|          |-1.5000000|         | 1.0000000|          |0.0000000| 0.1666667|          |
    |  u5|          |-0.7000000| 1.6250000|          |         | 0.0000000| 0.1666667|         |          |          |
    +----+----------+----------+----------+----------+---------+----------+----------+---------+----------+----------+


MeanCenteringTest > [3] dataset/r4tings, ratings.parquet, ITEM, true, u4, i1,  0.8333333 PASSED
⋮
- 생략 - 
⋮
```

이 실행 결과에서 볼 수 있듯이 설정한 테스트 인자 목록에 따라 예상대로 실제 값이 반환되어 ❶ 전체 평점 중심화 ❷ 사용자 평균 중심화 ❸ 아이템 평균 중심화에 대한 테스트 케이스가 성공적으로 종료(PASSED) 되었음을 확인할 수 있습니다. 또한, 실행 결과는 "직접 계산하기"에서 계산해 본 내용을 쉽게 확인하기 위해 처리 과정에서 파생된 상세 출력 정보도 함께 보여주고 있습니다.

**3.2.3.4 R 패키지로 확인해보기**

다음은 R 패키지를 이용하여 "직접 계산하기"의 계산 결과를 확인하기 위해 작성된 R 스크립트입니다.

MeanCenteringTest.R

```r
01:	if (!require('data.table')) install.packages('data.table'); library('data.table')
02:	if (!require('recommenderlab')) install.packages('recommenderlab'); library('recommenderlab')
03:	
04:	filePath <- file.path("C:/r4tings/r4tings-recommender/dataset")
05:	# filePath <- file.path("C:/r4tings/r4tings-recommender/dataset")
06:	
07:	list.files(filePath)
08:	setwd(filePath)
09:	
10:	###################
11:	# Load Dataset    # 
12:	###################
13:	
14:	system.time(
15:	  ratings.dt <-
16:	    fread(
17:	      "r4tings/ratings.csv",
18:	      verbose = FALSE,
19:	      encoding = "UTF-8"
20:	    )
21:	)
22:	
23:	ratings.dt
24:	
25:	cat("\014")
26:	
27:	###################
28:	# Mean Centering  # 
29:	###################
30:	
31:	ratings.rrm <- as(ratings.dt, "realRatingMatrix")
32:	ratings.mat <- as(ratings.rrm, "matrix")
33:	(ratings.mat[, mixedsort(colnames(ratings.mat))])
34:	
35:	ratings.mat["u4", "i1"]
36:	
37:	normalized.rrm <- normalize(ratings.rrm, method = "center", row = T)
38:	normalized.mat <- as(normalized.rrm, "matrix")
39:	(normalized.mat[, mixedsort(colnames(normalized.mat))])
40:	
41:	normalized.mat["u4", "i1"]
42:	
43:	normalized.rrm <- normalize(ratings.rrm, method = "center", row = F)
44:	normalized.mat <- as(normalized.rrm, "matrix")
45:	(normalized.mat[, mixedsort(colnames(normalized.mat))])
46:	
47:	normalized.mat["u4", "i1"]
```

이 R 스크립트는 평균 중심 정규화를 위한 recommenderlab 패키지의 normalize 함수를 실행하고 결과를 확인하기 위한 방법을 설명합니다. 소스 코드에서 볼 수 있듯이 기본 흐름은 매우 단순합니다. 먼저 ❶ data.table 패키지의 fread 함수를 이용하여 CSV 유형의 평점 데이터를 읽어 들이고(14행) ❷ recommenderlab 패키지에서 사용하는 realRatingMatrix 유형으로 변환하여 읽어 들인 평점 데이터를 출력합니다((31행\~35행). 다음으로 ❸ 사용자 평균 중심 정규화를 하고 정규화한 평점 데이터를 matrix 유형으로 변환하여 출력합니다(37행\~41행). 같은 방법으로 ❹ 아이템 평균 중심 정규화를 하고 정규화한 평점 데이터를 matrix 유형으로 변환하여 출력합니다(43행\~47행).

Tip:

R 패키지 recommenderlab의 normalize 함수는 사용자 또는 아이템의 평점을 각 집단 평점의 평균값으로 중심화하는 정규화만 지원됩니다.

R 스크립트를 실행 후 출력된 결과는 다음과 같습니다.

```
> 
> ###################
> # Mean Centering  # 
> ###################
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
> normalized.rrm <- normalize(ratings.rrm, method = "center", row = T)
> normalized.mat <- as(normalized.rrm, "matrix")
> (normalized.mat[, mixedsort(colnames(normalized.mat))])
           i1         i2         i3         i4       i5          i6        i7        i8       i9        i10
u1 -2.4285714  2.0714286 -1.9285714         NA       NA  0.07142857 0.5714286        NA 2.071429 -0.4285714
u2  0.2142857 -0.7857143  0.7142857 -0.7857143 1.214286          NA 1.2142857        NA       NA -1.7857143
u3         NA  0.7500000 -1.7500000  0.7500000 1.250000 -1.75000000        NA        NA 0.750000         NA
u4 -0.3333333  1.6666667         NA -2.8333333       NA  0.16666667        NA 0.1666667 1.166667         NA
u5         NA -0.3750000  0.6250000         NA       NA -0.87500000 0.6250000        NA       NA         NA
> 
> normalized.mat["u4", "i1"]
[1] -0.3333333
> 
> normalized.rrm <- normalize(ratings.rrm, method = "center", row = F)
> normalized.mat <- as(normalized.rrm, "matrix")
> (normalized.mat[, mixedsort(colnames(normalized.mat))])
           i1   i2     i3   i4 i5   i6         i7 i8         i9   i10
u1 -1.6666667  1.3 -1.375   NA NA  0.5 -0.3333333 NA  0.6666667  0.75
u2  0.8333333 -1.7  1.125  0.0  0   NA  0.1666667 NA         NA -0.75
u3         NA -0.2 -1.375  1.5  0 -1.5         NA NA -0.8333333    NA
u4  0.8333333  1.3     NA -1.5 NA  1.0         NA  0  0.1666667    NA
u5         NA -0.7  1.625   NA NA  0.0  0.1666667 NA         NA    NA
> 
> normalized.mat["u4", "i1"]
[1] 0.8333333
>
```

이 실행 결과에서 볼 수 있듯이 ❶ 사용자 평균 중심화와 ❷ 아이템 평균 중심화 결과를 확인할 수 있습니다. 또한, 실행 결과가 "직접 계산하기"의 계산 결과와 같음을 확인할 수 있습니다.