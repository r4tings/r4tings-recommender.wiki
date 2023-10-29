**3.4 최소-최대 정규화**

최소-최대(Min-Max) 정규화는 평점을 새로운 평점 최댓값과 최솟값 사이의 값으로 변환하는 것입니다. 이는 평점과 평점 최솟값과의 편차를 평점 최댓값과 최솟값과의 편차로 나누어 0과 1 사이의 값으로 변환한 후,
여기에 새로운 평점 최솟값과 최댓값의 편차를 곱하고 여기에 새로운 평점 최솟값을 더하여 새로운 범위의 값으로 변환하는 것입니다.

**3.4.1 수식 살펴보기**

여기에서는 전체 평점을 대상으로 하는 전체 최소-최대 정규화와 사용자 또는 아이템 집단의 집단 평점을 대상으로 집단 최소-최대 정규화에 대한 수식을 살펴봅니다.

**3.4.1.1 전체 최소-최대화**

전체 최소-최대화는 평점을 전체 평점의 최솟값과 최댓값으로 새로운 최댓값과 최솟값 사이 값으로 변환하는 것입니다. 먼저 평점 집합을 0과 1 사이 값으로 변환하는 최소-최대화 수식도 참고로 먼저 살펴봅니다.

평점 집합의 최솟값과 최댓값을 0과 1 사이로 변환하는 최소-최대화는 다음과 같이 정의됩니다.

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {r_{\min }}}}{{{r_{\max }} - {r_{\min }}}}$$

여기에서 ${r_{u,i}}$은 사용자 $u$가 아이템
$i$에 매긴 평점, ${r_{\min }}$과
${r_{\max }}$는 평점 집합 $R$의 최솟값과 최댓값입니다.

다음으로 평점 집합을 새로운 최솟값과 최댓값 사이로 변환하는 최소-최대화 수식을 살펴봅니다. 평점 집합을 0과 1 사이 값으로 변환하는 최소-최대화 수식에 새로운 최댓값과 최솟값을 뺀 값을 곱하고 새로운 최솟값을
더하여 0과 1 사이가 아닌 새로운 최솟값과 최댓값 사이로 평점을 변환합니다.

평점 집합의 최솟값과 최댓값을 새로운 최솟값과 최댓값 사이로 변환하는 최소-최대화는 다음과 같이 정의됩니다.

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {r_{\min }}}}{{{r_{\max }} - {r_{\min }}}}({r_{new\_\max }} - {r_{new\_\min }}) + {r_{new\_\min }}$$

여기에서 ${r_{u,i}}$은 사용자 $u$가 아이템
$i$에 매긴 평점, ${r_{\min }}$과
${r_{\max }}$는 평점 집합 $R$의 최솟값과 최댓값, ${r_{new\_\min }}$ 과 ${r_{new\_\max }}$는 새로운
평점 집합 $R'$의 최솟값과 최댓값입니다.

정규화된 평점은 정규화 과정에서 사용된 새로운 평점 최솟값과 최댓값과 평점 집합 $R$의 평점 최솟값과 최댓값을 알고 있다면 역정규화 할 수 있습니다.

최소-최대로 정규화된 평점의 역정규화는 다음과 같이 정의됩니다.

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {r_u}_{_{\min }}}}{{{r_u}_{_{\max }} - {r_u}_{_{\min }}}}$$

여기에서 ${\hat r_{u,i}}$는 정규화된 평점,
${r_{\min }}$과 ${r_{\max }}$는 평점 집합
$R$의 최솟값과 최댓값, ${r_u}_{_{\min }}$과
${r_u}_{_{\max }}$는 새로운 평점 집합 $R'$의 최솟값과 최댓값입니다.

**3.4.1.2 사용자 최소-최대화**

사용자 최소-최대 정규화는 사용자의 평점을 사용자 그룹 평점의 최솟값과 최댓값으로 새로운 최댓값과 최솟값 사이 값으로 변환하는 것입니다.

평점 집합의 최솟값과 최댓값을 0과 1사이로 변환하는 최소-최대화는 다음과 같이 정의됩니다.

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {r_u}_{_{\min }}}}{{{r_u}_{_{\max }} - {r_u}_{_{\min }}}}({r_{new\_\max }} - {r_{new\_\min }}) + {r_{new\_\min }}$$

여기에서 ${r_{u,i}}$은 사용자 $u$가 아이템
$i$에 매긴 평점, ${r_u}_{_{\min }}$과
${r_u}_{_{\max }}$는 사용자 $u$에게 평가된 아이템 집합 ${I_u}$의 평점 최솟값과 최댓값입니다.

평점 집합의 최솟값과 최댓값을 새로운 최솟값과 최댓값 사이로 변환하는 최소-최대화는 다음과 같이 정의됩니다.

$${r_{u,i}} = \frac{{({{\hat r}_{u,i}} - {r_{new\_\min }})({r_u}_{_{\max }} - {r_u}_{_{\min }})}}{{{r_{new\_\max }} - {r_{new\_\min }}}} + {r_u}_{_{\min }}$$

여기에서 ${r_{u,i}}$은 사용자 $u$가 아이템
$i$에 매긴 평점, ${r_u}_{_{\min }}$과
${r_u}_{_{\max }}$는 아이템 집합 ${I_u}$의 평점 최솟값과 최댓값, ${r_{new\_\min }}$과 ${r_{new\_\max }}$는
새로운 평점 최솟값과 최댓값입니다.

정규화된 평점은 정규화 과정에서 사용된 새로운 평점 최솟값과 최댓값과 아이템 집합 ${I_u}$의 평점 최솟값과 최댓값을 알고 있다면 역정규화 할 수 있습니다.

사용자 최소-최대로 정규화된 평점의 역정규화는 다음과 같이 정의됩니다.

$${r_{u,i}} = \frac{{({{\hat r}_{u,i}} - {r_{new\_\min }})({r_u}_{_{\max }} - {r_u}_{_{\min }})}}{{{r_{new\_\max }} - {r_{new\_\min }}}} + {r_u}_{_{\min }}$$

여기에서 ${\hat r_{u,i}}$는 정규화된 평점,
${r_u}_{_{\min }}$과 ${r_u}_{_{\max }}$는 아이템 집합
${I_u}$의 평점 최솟값과 최댓값, ${r_{new\_\min }}$과
${r_{new\_\max }}$는 새로운 평점 최솟값과 최댓값입니다.

**3.4.1.3 아이템 최소-최대화**

아이템 최소-최대 정규화는 아이템의 평점을 아이템 그룹 평점의 최솟값과 최댓값으로 새로운 최댓값과 최솟값 사이 값으로 변환하는 것입니다.

평점 집합의 최솟값과 최댓값을 0과 1사이로 변환하는 최소-최대화는 다음과 같이 정의됩니다.

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {r_i}_{_{\min }}}}{{{r_i}_{_{\max }} - {r_i}_{_{\min }}}}$$

여기에서 ${r_{u,i}}$은 사용자 $u$가 아이템
$i$에 매긴 평점, ${r_i}_{_{\min }}$과
${r_{new\_\max }}$는 아이템 $i$를 평가한 사용자 집합 ${U_i}$의 평점 최솟값과 최댓값입니다.

평점 집합의 최솟값과 최댓값을 새로운 최솟값과 최댓값 사이로 변환하는 최소-최대화는 다음과 같이 정의됩니다.

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {r_i}_{_{\min }}}}{{{r_i}_{_{\max }} - {r_i}_{_{\min }}}}$$

여기에서 ${r_{u,i}}$은 사용자 $u$가 아이템
$i$에 매긴 평점, ${r_i}_{_{\min }}$과
${r_{new\_\max }}$는 사용자 집합 ${U_i}$의 평점 최솟값과 최댓값, ${r_{new\_\min }}$과 ${r_{new\_\max }}$는
새로운 평점 최솟값과 최댓값입니다.

정규화된 평점은 정규화 과정에서 사용된 새로운 평점 최솟값과 최댓값과 사용자 집합 ${U_i}$의 평점 최솟값과 최댓값을 알고 있다면 역정규화 할 수 있습니다.

아이템 최소-최대로 정규화된 평점의 역정규화는 다음과 같이 정의됩니다.

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {r_i}_{_{\min }}}}{{{r_i}_{_{\max }} - {r_i}_{_{\min }}}}({r_{new\_\max }} - {r_{new\_\min }}) + {r_{new\_\min }}$$

여기에서 ${\hat r_{u,i}}$는 정규화된 평점,
${r_i}_{_{\min }}$과 ${r_{new\_\max }}$는 사용자 집합
${U_i}$의 평점 최솟값과 최댓값, ${r_{new\_\min }}$과
${r_{new\_\max }}$는 새로운 평점 최솟값과 최댓값입니다.

**3.4.2 직접 계산해보기**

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

예를 들어 사용자 ${u_4}$가 아이템 ${i_1}$에 매긴 평점을 정규화해 봅니다.

**3.4.2.1 전체 최소-최대화**

예를 들어 사용자 ${u_4}$가 아이템 ${i_1}$에 매긴 평점을 최소-최대로 정규화해 봅니다. 여기에서는 새로운 평점 최솟값과 최댓값은 1과 5로 가정합니다. 여기에서 전체 평점의 최솟값과 최댓값은 0.5와 5입니다. 최소-최대로
정규화된 평점은 사용자 ${u_4}$가 아이템 ${i_1}$에 매긴 평점을 0과 1사이 범위로 변환한 값($\frac{{3 - 0.5}}{{5 - 0.5}} = 0.5555556$)에 새로운 평점 최댓값과 최솟값의 편차($5 - 1 = 4$)를
곱한 후 새로운 평점 최솟값을 더한 3.2222222가 됩니다.

$${\hat r_{4,1}} = \frac{{3 - 0.5}}{{5 - 0.5}}(5 - 1) + 1 = 3.2222222$$

정규화된 평점은 정규화 과정에서 사용된 새로운 평점 최솟값과 최댓값과 전체 평점의 최솟값과 최댓값을 알고 있다면 원본 평점으로 역정규화 할 수 있습니다.

$${r_{4,1}} = \frac{{(3.2222222 - 1)(5 - 0.5)}}{{5 - 1}} + 0.5 = 3$$

다음 표는 직접 계산한 결괏값을 나타낸 것입니다.

계산 결과

| 원본 평점 | 평점 최솟값 | 평점 최댓값 | 새로운 평점 최솟값 | 새로운 평점 최댓값 | 정규화된 평점 | 역정규화된 평점 |
|-----------|-------------|-------------|--------------------|--------------------|---------------|-----------------|
| 3         | 0.5         | 5           | 1                  | 5                  | 3.2222222     | 3               |

같은 방법으로 최소-최대화로 모두 정규화해 봅니다.

다음 표는 최소-최대로 정규화된 평점 데이터를 나타낸 것입니다.

최소-최대화 평점 데이터

| 아이템 | 1         | 2         | 3         | 4         | 5         | 6         | 7         | 8         | 9         | 10        |
|--------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|
| 1      | 1         | 5         | 1.4444444 |           |           | 3.2222222 | 3.6666667 |           | 5         | 2.7777778 |
| 2      | 3.2222222 | 2.3333333 | 3.6666667 | 2.3333333 | 4.1111111 |           | 4.1111111 |           |           | 1.4444444 |
| 3      |           | 3.6666667 | 1.4444444 | 3.6666667 | 4.1111111 | 1.4444444 |           |           | 3.6666667 |           |
| 4      | 3.2222222 | 5         |           | 1         |           | 3.6666667 |           | 3.6666667 | 4.5555556 |           |
| 5      |           | 3.2222222 | 4.1111111 |           |           | 2.7777778 | 4.1111111 |           |           |           |

**3.4.2.2 사용자 최소-최대화**

예를 들어 사용자 ${u_4}$가 아이템 ${i_1}$에 매긴 평점을 사용자 최소-최대로 정규화해 봅니다. 여기에서는 새로운 평점 최솟값과 최댓값은 1과 5로 가정합니다. 여기에서 사용자 ${u_4}$가 평가한 아이템 (${i_1}$,
${i_2}$, ${i_4}$, ${i_6}$, ${i_8}$, ${i_9}$)에 대한 평점은
(3, 5, 0.5, 3.5, 3.5, 4.5)입니다. 사용자 ${u_4}$의 평점 최솟값과 최댓값은 0.5와 5입니다. 사용자 최소-최대로 정규화된 평점은 사용자 ${u_4}$가 아이템 ${i_1}$에 매긴 평점을 0과 1사이 범위로 변환한
값($\frac{{3 - 0.5}}{{5 - 0.5}} = 0.5555556$)에 새로운 평점 최댓값과 최솟값의 편차($5 - 1 = 4$)를 곱한 후 새로운 평점 최솟값을 더한 3.2222222가 됩니다.

$${\hat r_{4,1}} = \frac{{3 - 0.5}}{{5 - 0.5}}(5 - 1) + 1 = 3.2222222$$

정규화된 평점은 정규화 과정에서 사용된 새로운 평점 최솟값과 최댓값과 사용자 ${u_4}$가 평가한 아이템 평점의 최솟값과 최댓값을 알고 있다면 원본 평점으로 역정규화 할 수 있습니다.

$${r_{4,1}} = \frac{{(3.2222222 - 1)(5 - 0.5)}}{{5 - 1}} + 0.5 = 3$$

다음 표는 직접 계산한 결괏값을 나타낸 것입니다.

계산 결과


| 원본 평점 | 평점 최솟값 | 평점 최댓값 | 새로운 평점 최솟값 | 새로운 평점 최댓값 | 정규화된 평점 | 역정규화된 평점 |
|-----------|-------------|-------------|--------------------|--------------------|---------------|-----------------|
| 3         | 0.5         | 5           | 1                  | 5                  | 3.2222222     | 3               |


같은 방법으로 사용자 최소-최대화로 모두 정규화해 봅니다.

다음 표는 사용자 최소-최대로 정규화된 평점 데이터를 나타낸 것입니다.

**[사용자 최소-최대화 평점 데이터]**

| 아이템 | 1         | 2         | 3         | 4         | 5   | 6         | 7         | 8         | 9         | 10        |
|--------|-----------|-----------|-----------|-----------|-----|-----------|-----------|-----------|-----------|-----------|
| 1      | 1         | 5         | 1.4444444 |           |     | 3.2222222 | 3.6666667 |           | 5         | 2.7777778 |
| 2      | 3.6666667 | 2.3333333 | 4.3333333 | 2.3333333 | 5   |           | 5         |           |           | 1         |
| 3      |           | 4.3333333 | 1         | 4.3333333 | 5   | 1         |           |           | 4.3333333 |           |
| 4      | 3.2222222 | 5         |           | 1         |     | 3.6666667 |           | 3.6666667 | 4.5555556 |           |
| 5      |           | 2.3333333 | 5         |           |     | 1         | 5         |           |           |           |


**3.4.2.3 아이템 최소-최대화**

예를 들어 사용자 ${u_4}$가 아이템 ${i_1}$에 매긴 평점을 아이템 최소-최대로 정규화해 봅니다. 여기에서는 새로운 평점 최솟값과 최댓값은 1과 5로 가정합니다. 여기에서 아이템 ${i_1}$을 평가한 사용자 (1, 2, 4)에 대한
평점은 (0.5, 3, 3)입니다. 아이템 ${i_1}$의 평점 최솟값과 최댓값은 0.5와 3입니다. 아이템 최소-최대로 정규화된 평점은 사용자 ${u_4}$가 아이템 ${i_1}$에 매긴 평점을 0과 1사이 범위로 변환한
값($\frac{{3 - 0.5}}{{3 - 0.5}} = 1$)에 새로운 평점 최댓값과 최솟값의 편차($5 - 1 = 4$)를 곱한 후 새로운 평점 최솟값을 더한 5가 됩니다.

$${\hat r_{4,1}} = \frac{{3 - 0.5}}{{3 - 0.5}}(5 - 1) + 1 = 5$$

정규화된 평점은 정규화 과정에서 사용된 새로운 평점 최솟값과 최댓값과 아이템 ${i_1}$을 평가한 사용자 평점의 최솟값과 최댓값을 알고 있다면 원본 평점으로 역정규화 할 수 있습니다.

$${r_{4,1}} = \frac{{(5 - 1)(3 - 0.5)}}{{5 - 1}} + 0.5 = 3$$

다음 표는 직접 계산한 결괏값을 나타낸 것입니다.

계산 결과

| 원본 평점 | 평점 최솟값 | 평점 최댓값 | 새로운 평점 최솟값 | 새로운 평점 최댓값 | 정규화된 평점 | 역정규화된 평점 |
|-----------|-------------|-------------|--------------------|--------------------|---------------|-----------------|
| 3         | 0.5         | 3           | 1                  | 5                  | 5             | 3               |

같은 방법으로 아이템 최소-최대화로 모두 정규화해 봅니다.

다음 표는 아이템 최소-최대로 정규화된 평점 데이터를 나타낸 것입니다.

**[아이템 최소-최대화 평점 데이터]**

| 아이템 | 1   | 2         | 3         | 4   | 5   | 6   | 7   | 8   | 9         | 10  |
|--------|-----|-----------|-----------|-----|-----|-----|-----|-----|-----------|-----|
| 1      | 1   | 5         | 1         |     |     | 4.2 | 1   |     | 5         | 5   |
| 2      | 5   | 1         | 4.3333333 | 3   |     |     | 5   |     |           | 1   |
| 3      |     | 3         | 1         | 5   |     | 1   |     |     | 1         |     |
| 4      | 5   | 5         |           | 1   |     | 5   |     |     | 3.6666667 |     |
| 5      |     | 2.3333333 | 5         |     |     | 3.4 | 5   |     |           |     |

**3.4.3 예제 코드 실행해보기**

앞서 "직접 계산하기"에서는 예제 데이터셋의 평점 데이터를 사용하여 계산해 보았습니다. 이제부터는 데이터 파일과 예제 코드를 사용하여 "직접 계산하기"의 계산 결과에 대해 한번 더 확인해 볼 것입니다.

"직접 계산하기" 계산 결과

| 구분               | 사용자 | 아이템 | 원본 평점 | 정규화된 평점 | 설명                                                                                 |
|--------------------|--------|--------|-----------|---------------|--------------------------------------------------------------------------------------|
| 전체 최소-최대화   | u4     | i1     | 3         | 3.2222222     | 평점을 새로운 평점 최댓값과 최솟값 사이의 값으로 변환                                |
| 사용자 최소-최대화 |        |        |           | 3.2222222     | 각 사용자 그룹의 평점을 사용자 그룹의 새로운 평점 최댓값과 최솟값 사이의 값으로 변환 |
| 아이템 최소-최대화 |        |        |           | 5             | 각 아이템 그룹의 평점을 아이템 그룹의 새로운 평점 최댓값과 최솟값 사이의 값으로 변환 |


**3.4.3.1 구현 클래스 살펴보기**

먼저 예제 코드에서 사용하는 Z점수 정규화가 구현된 MinMaxNormalizer 클래스를 살펴봅니다. MinMaxNormalizer 클래스는 Apache Spark ML 패키지의 추상 클래스인 Transformer
클래스를 상속받아 평점 데이터를 최소-최대화된 평점 데이터로 변환하는 transform 메서드를 구현한 클래스입니다.

다음 그림은 UML의 클래스 다이어그램 표기법을 사용하여 MinMaxNormalizer 클래스를 클래스 다이어그램으로 나타낸 것입니다.

![Download](https://github.com/r4tings/r4tings-recommender/raw/main/recommender-examples/src/test/puml/ch03/MinMaxNormalizer_Class_Diagram.svg)

**[UML 클래스 다이어그램]**

MinMaxNormalizer 클래스는 최소-최대 정규화를 위해 필요한 매개변수의 설정이나 기본값 변경이 필요한 경우에는 필요에 따라 다음 코드와 같이 빌더 패턴을 사용하여 인스턴스를 생성할 수 있습니다.

```java
MinMaxNormalizer normalizer =
                new MinMaxNormalizer()
                        .setGroup(Group.USER)
                        .setGroupCol("user")
                        .setLower(1d)
                        .setUpper(5d)
                        .setVerbose(true)
                        .setOutputCol("rating")
                        .setUserCol("user")
                        .setItemCol("item")
                        .setRatingCol("rating");
```

MinMaxNormalizer 클래스의 인스턴스에 설정 가능한 매개변수는 다음과 같습니다.

주요 매개변수

| 매개변수  | 유형    | 필수여부 | 기본값    | 설명                                                                                                  |
|-----------|---------|----------|-----------|-------------------------------------------------------------------------------------------------------|
| group     | Enum    | Ｘ       | \-        | 최소-최대 정규화 기준을 Enum 유형으로 설정(기본값/null: 전체, Group.USER: 사용자, Group.ITEM: 아이템) |
| groupCol  | String  | Ｘ       | \-        | 최소-최대 정규화 기준을 문자열로 설정(기본값/null: 전체, user: 사용자, item:아이템).                  |
| lower     | Double  | Ｘ       | 0d        | 새로운 평점 최솟값                                                                                    |
| upper     | Double  | Ｘ       | 1d        | 새로운 평점 최댓값                                                                                    |
| verbose   | boolean | Ｘ       | false     | 처리과정에 대한 정보를 출력할 것인지 여부 체크(기본값: false).                                        |
| userCol   | String  | Ｘ       | user      | 평점 데이터의 사용자 칼럼명(기본값: user)                                                             |
| itemCol   | String  | Ｘ       | item      | 평점 데이터의 아이템 칼럼명(기본값: item)                                                             |
| ratingCol | String  | Ｘ       | rating    | 평점 데이터의 평점 칼럼명(기본값: rating)                                                             |
| outputCol | String  | Ｘ       | ratingCol | 출력 칼럼명(기본값: ratingCol)으로 정규화된 평점                                                      |

생성된 MinMaxNormalizer 인스턴스는 RatingNormalizer 클래스에 구현된 transform 메서드를 사용하여 평점 데이터를 입력받아 평점을 최소-최대화된 평점으로 변환할 수 있습니다.

```
Dataset<Row> normalizedRatingDS = normalizer.transform(ratingDS);
```
**3.4.3.2 예제 코드 살펴보기**

여기에서는 "직접 계산하기"의 계산 결과를 확인하기 위해 JUnit으로 작성된 예제 클래스의 소스 코드를 살펴봅니다. 다음은 r4tings-recommender 라이브러리에 포함된 최소-최대 정규화를 위한 구현
클래스인 MinMaxNormalizer 클래스를 이용하여 "직접 계산하기"의 계산 결과를 확인하기 위한 MinMaxTest 클래스의 minMaxNormalize 테스트 메서드입니다.

MinMaxTest.java

```java
01:	package com.r4tings.recommender.examples.ch03;
02:	
03:	import com.r4tings.recommender.common.ml.param.Group;
04:	import com.r4tings.recommender.data.normalize.MinMaxNormalizer;
05:	import com.r4tings.recommender.test.AbstractSparkTests;
06:	import org.apache.spark.sql.Dataset;
07:	import org.apache.spark.sql.Row;
08:	import org.junit.jupiter.params.ParameterizedTest;
09:	import org.junit.jupiter.params.provider.CsvSource;
10:	
11:	import static org.apache.spark.sql.functions.col;
12:	import static org.junit.jupiter.api.Assertions.assertEquals;
13:	
14:	public class MinMaxTest extends AbstractSparkTests {
15:	
16:	  @ParameterizedTest
17:	  @CsvSource({
18:	    "'dataset/r4tings, ratings.parquet',     , 1d, 5d, true, 'u4, i1, 3.2222222'",
19:	    "'dataset/r4tings, ratings.parquet', USER, 1d, 5d, true, 'u4, i1, 3.2222222'",
20:	    "'dataset/r4tings, ratings.parquet', ITEM, 1d, 5d, true, 'u4, i1, 5d       '",
21:	  })
22:	  void minMaxNormalize(
23:	      @ConvertPathString String path,
24:	      Group group,
25:	      Double lower,
26:	      Double upper,
27:	      Boolean verbose,
28:	      @ConvertStringArray String[] expectations) {
29:	
30:	    Dataset<Row> ratingDS = spark.read().load(path);
31:	
32:	    MinMaxNormalizer normalizer =
33:	        new MinMaxNormalizer().setGroup(group).setLower(lower).setUpper(upper).setVerbose(verbose);
34:	
35:	    Dataset<Row> normalizedRatingDS = normalizer.transform(ratingDS);
36:	
37:	    double actual =
38:	        normalizedRatingDS
39:	            .where(
40:	                col(normalizer.getUserCol())
41:	                    .equalTo(expectations[0])
42:	                    .and(col(normalizer.getItemCol()).equalTo(expectations[1])))
43:	            .select(normalizer.getOutputCol())
44:	            .head()
45:	            .getDouble(0);
46:	
47:	    assertEquals(Double.parseDouble(expectations[2]), actual, 1.0e-7);
48:	  }
49:	}
```

소스 코드에서 볼 수 있듯이 대부분 코드는 테스트를 처리하기 위한 것이지만 기본 흐름은 매우 단순합니다. 먼저 ❶ 매개변수를 바꿔가면서 실행하고 결과를 확인하기 위한 CSV 형식의 인자 목록을 설정합니다(
17\~21행). 반복 실행되는 minMaxNormalize 메서드에서는 테스트 인자들을 매개변수로 받습니다. 다음으로 ❷ Parquet 유형의 평점 데이터를 읽어 들이고(30행) ❸ MinMaxNormalizer
클래스의 인스턴스 생성하여(32행\~33행) ❹ 평점 데이터를 전달하여 정규화합니다(34행). 마지막으로 ❺ "직접 계산하기"에서 계산해 본 특정 사용자와 아이템에 해당하는 기댓값(Expected)과 예제 코드의
실행 결과인 실제 값(Actual)의 소수 자릿수 7자리까지 비교합니다(47행).

**3.4.3.3 실행 결과 확인하기**

여기에서는 앞서 살펴본 테스트 클래스인 MinMaxTest 클래스의 테스트 메서드인 minMaxNormalize 실행 결과를 살펴봅니다. 다음과 같이 명령줄 인터페이스(CLI, Command line
interface)에서 빌드 도구인 Gradle Wrapper로 MinMaxTest 클래스의 테스트 메서드인 minMaxNormalize를 실행해 봅니다.

```
./gradlew :recommender-examples:test --tests com.r4tings.recommender.examples.ch03.MinMaxTest.minMaxNormalize
```

테스트 메서드가 실행되면 직접 계산하기에서 다룬 결과를 확인하기 위해 설정한 테스트 인자 목록을 테스트 메서드의 매개변수에 대입해가며 반복 실행되어 결과가 출력됩니다.

```java
@ParameterizedTest
@CsvSource({
  "'dataset/r4tings, ratings.parquet',     , 1d, 5d, true, 'u4, i1, 3.2222222'",
  "'dataset/r4tings, ratings.parquet', USER, 1d, 5d, true, 'u4, i1, 3.2222222'",
  "'dataset/r4tings, ratings.parquet', ITEM, 1d, 5d, true, 'u4, i1, 5d       '",
})
```

다음은 반복 실행 테스트를 위한 테스트 인자 목록입니다

테스트 인자 목록


| 구분               | 데이터 경로                     | 그룹 | 상세출력 | 사용자 | 아이템 | 정규화된 평점 |
|--------------------|---------------------------------|------|----------|--------|--------|---------------|
| 전체 최소-최대화   | dataset/r4tings/ratings.parquet |      | true     | u4     | i1     | 3.2222222     |
| 사용자 최소-최대화 | dataset/r4tings/ratings.parquet | USER | true     | u4     | i1     | 3.2222222     |
| 아이템 최소-최대화 | dataset/r4tings/ratings.parquet | ITEM | true     | u4     | i1     | 5             |

```
PS C:/r4tings/r4tings-recommender>./gradlew :recommender-examples:test --tests com.r4tings.recommender.examples.ch03.MinMaxTest.minMaxNormalize
⋮
- 생략 - 
⋮
MinMaxTest > [1] dataset/r4tings, ratings.parquet, null, 1d, 5d, true, u4, i1, 3.2222222 STANDARD_OUT
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 35 params:axTest
    group: group column name:[item, user] (undefined)
    itemCol: item column name  (default: item)
    lower: lower bound (default: 0.0, current: 1.0)
    outputCol: output column name (default: output)
    ratingCol: rating column name (default: rating)
    upper: upper bound (default: 1.0, current: 5.0)
    userCol: user column name  (default: user)
    verbose: Enable verbose logging (default: false, current: true)
⋮
- 생략 - 
⋮
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 46
    ratingDS.count:  30
    ratingDS.schema: struct<user:string,item:string,rating:double> axTest
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|0.5000000|5.0000000|1.0000000|         |         |3.0000000|3.5000000|         |5.0000000|2.5000000|
    |  u2|3.0000000|2.0000000|3.5000000|2.0000000|4.0000000|         |4.0000000|         |         |1.0000000|
    |  u3|         |3.5000000|1.0000000|3.5000000|4.0000000|1.0000000|         |         |3.5000000|         |
    |  u4|3.0000000|5.0000000|         |0.5000000|         |3.5000000|         |3.5000000|4.5000000|         |
    |  u5|         |3.0000000|4.0000000|         |         |2.5000000|4.0000000|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+

    [INFO ] c.r.r.d.normalize.MinMaxNormalizer.compute 36 min: 0.5 max: 5.0
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 61
    normalizedRatingDS.count:  30
    normalizedRatingDS.schema: struct<user:string,item:string,rating:double>
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|1.0000000|5.0000000|1.4444444|         |         |3.2222222|3.6666667|         |5.0000000|2.7777778|
    |  u2|3.2222222|2.3333333|3.6666667|2.3333333|4.1111111|         |4.1111111|         |         |1.4444444|
    |  u3|         |3.6666667|1.4444444|3.6666667|4.1111111|1.4444444|         |         |3.6666667|         |
    |  u4|3.2222222|5.0000000|         |1.0000000|         |3.6666667|         |3.6666667|4.5555556|         |
    |  u5|         |3.2222222|4.1111111|         |         |2.7777778|4.1111111|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+


MinMaxTest > [1] dataset/r4tings, ratings.parquet, null, 1d, 5d, true, u4, i1, 3.2222222 PASSED

MinMaxTest > [2] dataset/r4tings, ratings.parquet, USER, 1d, 5d, true, u4, i1, 3.2222222 STANDARD_OUT
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 133 source:dataset/r4tings, ratings.parquet
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 175 source: u4, i1, 3.2222222
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 188 params: [u4, i1, 3.2222222]
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 35 params:
    group: group column name:[item, user] (current: user)
    itemCol: item column name  (default: item)
    lower: lower bound (default: 0.0, current: 1.0)
    outputCol: output column name (default: output)
    ratingCol: rating column name (default: rating)
    upper: upper bound (default: 1.0, current: 5.0)
    userCol: user column name  (default: user)
    verbose: Enable verbose logging (default: false, current: true)
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 46
    ratingDS.count:  30
    ratingDS.schema: struct<user:string,item:string,rating:double> axTest
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|0.5000000|5.0000000|1.0000000|         |         |3.0000000|3.5000000|         |5.0000000|2.5000000|
    |  u2|3.0000000|2.0000000|3.5000000|2.0000000|4.0000000|         |4.0000000|         |         |1.0000000|
    |  u3|         |3.5000000|1.0000000|3.5000000|4.0000000|1.0000000|         |         |3.5000000|         |
    |  u4|3.0000000|5.0000000|         |0.5000000|         |3.5000000|         |3.5000000|4.5000000|         |
    |  u5|         |3.0000000|4.0000000|         |         |2.5000000|4.0000000|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+

    [INFO ] c.r.r.d.normalize.MinMaxNormalizer.compute 54 groupStatsDS: 5
    +----+---+---+
    |user|min|max|
    +----+---+---+
    |  u1|0.5|5.0|
    |  u2|1.0|4.0|
    |  u4|0.5|5.0|
    |  u3|1.0|4.0|
    |  u5|2.5|4.0|
    +----+---+---+

    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 61
    normalizedRatingDS.count:  30
    normalizedRatingDS.schema: struct<user:string,item:string,rating:double,min:double,max:double>
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|1.0000000|5.0000000|1.4444444|         |         |3.2222222|3.6666667|         |5.0000000|2.7777778|
    |  u2|3.6666667|2.3333333|4.3333333|2.3333333|5.0000000|         |5.0000000|         |         |1.0000000|
    |  u3|         |4.3333333|1.0000000|4.3333333|5.0000000|1.0000000|         |         |4.3333333|         |
    |  u4|3.2222222|5.0000000|         |1.0000000|         |3.6666667|         |3.6666667|4.5555556|         |
    |  u5|         |2.3333333|5.0000000|         |         |1.0000000|5.0000000|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+


MinMaxTest > [2] dataset/r4tings, ratings.parquet, USER, 1d, 5d, true, u4, i1, 3.2222222 PASSED

MinMaxTest > [3] dataset/r4tings, ratings.parquet, ITEM, 1d, 5d, true, u4, i1, 5d        STANDARD_OUT
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 133 source:dataset/r4tings, ratings.parquet
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 175 source: u4, i1, 5d
    [INFO ] c.r.r.examples.AbstractSparkTests.convert 188 params: [u4, i1, 5d]
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 35 params:
    group: group column name:[item, user] (current: item)
    itemCol: item column name  (default: item)
    lower: lower bound (default: 0.0, current: 1.0)
    outputCol: output column name (default: output)
    ratingCol: rating column name (default: rating)
    upper: upper bound (default: 1.0, current: 5.0)
    userCol: user column name  (default: user)
    verbose: Enable verbose logging (default: false, current: true)
    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 46
    ratingDS.count:  30
    ratingDS.schema: struct<user:string,item:string,rating:double> axTest
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |user|       i1|       i2|       i3|       i4|       i5|       i6|       i7|       i8|       i9|      i10|
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+
    |  u1|0.5000000|5.0000000|1.0000000|         |         |3.0000000|3.5000000|         |5.0000000|2.5000000|
    |  u2|3.0000000|2.0000000|3.5000000|2.0000000|4.0000000|         |4.0000000|         |         |1.0000000|
    |  u3|         |3.5000000|1.0000000|3.5000000|4.0000000|1.0000000|         |         |3.5000000|         |
    |  u4|3.0000000|5.0000000|         |0.5000000|         |3.5000000|         |3.5000000|4.5000000|         |
    |  u5|         |3.0000000|4.0000000|         |         |2.5000000|4.0000000|         |         |         |
    +----+---------+---------+---------+---------+---------+---------+---------+---------+---------+---------+

    [INFO ] c.r.r.d.normalize.MinMaxNormalizer.compute 54 groupStatsDS: 10
    +----+---+---+
    |item|min|max|
    +----+---+---+
    |  i7|3.5|4.0|
    |  i8|3.5|3.5|
    |  i9|3.5|5.0|
    |  i5|4.0|4.0|
    |  i2|2.0|5.0|
    |  i3|1.0|4.0|
    |  i1|0.5|3.0|
    | i10|1.0|2.5|
    |  i6|1.0|3.5|
    |  i4|0.5|3.5|
    +----+---+---+

    [INFO ] c.r.r.d.normalize.RatingNormalizer.transform 61
    normalizedRatingDS.count:  30
    normalizedRatingDS.schema: struct<item:string,user:string,rating:double,min:double,max:double>
    +----+---------+---------+---------+---------+---+---------+---------+---+---------+---------+
    |user|       i1|       i2|       i3|       i4| i5|       i6|       i7| i8|       i9|      i10|
    +----+---------+---------+---------+---------+---+---------+---------+---+---------+---------+
    |  u1|1.0000000|5.0000000|1.0000000|         |   |4.2000000|1.0000000|   |5.0000000|5.0000000|
    |  u2|5.0000000|1.0000000|4.3333333|3.0000000|NaN|         |5.0000000|   |         |1.0000000|
    |  u3|         |3.0000000|1.0000000|5.0000000|NaN|1.0000000|         |   |1.0000000|         |
    |  u4|5.0000000|5.0000000|         |1.0000000|   |5.0000000|         |NaN|3.6666667|         |
    |  u5|         |2.3333333|5.0000000|         |   |3.4000000|5.0000000|   |         |         |
    +----+---------+---------+---------+---------+---+---------+---------+---+---------+---------+


MinMaxTest > [3] dataset/r4tings, ratings.parquet, ITEM, 1d, 5d, true, u4, i1, 5d        PASSED
⋮
- 생략 - 
⋮
```

이 실행 결과에서 볼 수 있듯이 설정한 테스트 인자 목록에 따라 예상대로 실제 값이 반환되어 ❶ 전체 최소-최대화 ❷ 사용자 최소-최대화 ❸ 아이템 최소-최대화에 대한 테스트 케이스가 성공적으로 종료(PASSED)
되었음을 확인할 수 있습니다. 또한, 실행 결과는 "직접 계산하기"에서 계산해 본 내용을 쉽게 확인하기 위해 처리 과정에서 파생된 상세 출력 정보도 함께 보여주고 있습니다.

**3.4.3.4 R 패키지로 확인해보기**

다음은 R 패키지를 이용하여 "직접 계산하기"의 계산 결과를 확인하기 위해 작성된 R 스크립트입니다.

**MinMaxTest.R**

```r
01:	if (!require('data.table')) install.packages('data.table'); library('data.table')
02:	if (!require('recommenderlab')) install.packages('recommenderlab'); library('recommenderlab')
03:	if (!require('scales')) install.packages('scales'); library('scales')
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
28:	###################
29:	# Min-Max         # 
30:	###################
31:	
32:	ratings.rrm <- as(ratings.dt, "realRatingMatrix")
33:	ratings.mat <- as(ratings.rrm, "matrix")
34:	(ratings.mat[, mixedsort(colnames(ratings.mat))])
35:	
36:	ratings.mat["u4", "i1"]
37:	
38:	normalized.mat <- scales:::rescale(ratings.mat, to=c(1,5))
39:	(normalized.mat[, mixedsort(colnames(normalized.mat))])
40:	
41:	normalized.mat["u4", "i1"]
42:	
43:	normalized.df <- ratings.dt %>%
44:	  group_by(user) %>%
45:	  mutate(rating = rescale(
46:	    rating,
47:	    to = c(1, 5),
48:	    from = range(rating, na.rm = TRUE, finite = TRUE)
49:	  ))
50:	
51:	normalized.dt<-data.table(normalized.df)
52:	normalized.rrm <- as(normalized.dt, "realRatingMatrix")
53:	normalized.mat <- as(normalized.rrm, "matrix")
54:	(normalized.mat[, mixedsort(colnames(normalized.mat))])
55:	
56:	normalized.mat["u4", "i1"]
57:	
58:	normalized.df <- ratings.dt %>%
59:	  group_by(item) %>%
60:	  mutate(rating = rescale(
61:	    rating,
62:	    to = c(1, 5),
63:	    from = range(rating, na.rm = TRUE, finite = TRUE)
64:	  ))
65:	
66:	normalized.dt<-data.table(normalized.df)
67:	normalized.rrm <- as(normalized.dt, "realRatingMatrix")
68:	normalized.mat <- as(normalized.rrm, "matrix")
69:	(normalized.mat[, mixedsort(colnames(normalized.mat))])
70:	
71:	normalized.mat["u4", "i1"]
```

이 R 스크립트는 최소-최대 정규화를 위한 scales 패키지의 rescale 함수를 실행하고 결과를 확인하기 위한 방법을 설명합니다. 소스 코드에서 볼 수 있듯이 기본 흐름은 매우 단순합니다. 먼저 ❶
data.table 패키지의 fread 함수를 이용하여 CSV 유형의 평점 데이터를 읽어 들이고 (15행) ❷ recommenderlab 패키지에서 사용하는 realRatingMatrix 유형으로 변환하여 읽어 들인
평점 데이터를 출력합니다((32행\~36행). 다음으로 ❸ 전체 최소-최대 정규화를 하고 정규화한 평점 데이터를 matrix 유형으로 변환하여 출력합니다(38행\~41행). 같은 방법으로 ❹ 사용자 최소-최대
정규화를 하고 정규화한 평점 데이터를 matrix 유형으로 변환하여 출력합니다(43행\~56행). 같은 방법으로 ❺ 아이템 최소-최대 정규화를 하고 정규화한 평점 데이터를 matrix 유형으로 변환하여 출력합니다(
58행\~71행).

R 스크립트를 실행 후 출력된 결과는 다음과 같습니다.

```
> 
> ###################
> # Min-Max         # 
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
> normalized.mat <- scales:::rescale(ratings.mat, to=c(1,5))
> (normalized.mat[, mixedsort(colnames(normalized.mat))])
         i1       i2       i3       i4       i5       i6       i7       i8       i9      i10
u1 1.000000 5.000000 1.444444       NA       NA 3.222222 3.666667       NA 5.000000 2.777778
u2 3.222222 2.333333 3.666667 2.333333 4.111111       NA 4.111111       NA       NA 1.444444
u3       NA 3.666667 1.444444 3.666667 4.111111 1.444444       NA       NA 3.666667       NA
u4 3.222222 5.000000       NA 1.000000       NA 3.666667       NA 3.666667 4.555556       NA
u5       NA 3.222222 4.111111       NA       NA 2.777778 4.111111       NA       NA       NA
> 
> normalized.mat["u4", "i1"]
[1] 3.222222
> 
> normalized.df <- ratings.dt %>%
+   group_by(user) %>%
+   mutate(rating = rescale(
+     rating,
+     to = c(1, 5),
+     from = range(rating, na.rm = TRUE, finite = TRUE)
+   ))
> 
> normalized.dt<-data.table(normalized.df)
> normalized.rrm <- as(normalized.dt, "realRatingMatrix")
> normalized.mat <- as(normalized.rrm, "matrix")
> (normalized.mat[, mixedsort(colnames(normalized.mat))])
         i1       i2       i3       i4 i5       i6       i7       i8       i9      i10
u1 1.000000 5.000000 1.444444       NA NA 3.222222 3.666667       NA 5.000000 2.777778
u2 3.666667 2.333333 4.333333 2.333333  5       NA 5.000000       NA       NA 1.000000
u3       NA 4.333333 1.000000 4.333333  5 1.000000       NA       NA 4.333333       NA
u4 3.222222 5.000000       NA 1.000000 NA 3.666667       NA 3.666667 4.555556       NA
u5       NA 2.333333 5.000000       NA NA 1.000000 5.000000       NA       NA       NA
> 
> normalized.mat["u4", "i1"]
[1] 3.222222
> 
> normalized.df <- ratings.dt %>%
+   group_by(item) %>%
+   mutate(rating = rescale(
+     rating,
+     to = c(1, 5),
+     from = range(rating, na.rm = TRUE, finite = TRUE)
+   ))
> 
> normalized.dt<-data.table(normalized.df)
> normalized.rrm <- as(normalized.dt, "realRatingMatrix")
> normalized.mat <- as(normalized.rrm, "matrix")
> (normalized.mat[, mixedsort(colnames(normalized.mat))])
   i1       i2       i3 i4 i5  i6 i7 i8       i9 i10
u1  1 5.000000 1.000000 NA NA 4.2  1 NA 5.000000   5
u2  5 1.000000 4.333333  3  3  NA  5 NA       NA   1
u3 NA 3.000000 1.000000  5  3 1.0 NA NA 1.000000  NA
u4  5 5.000000       NA  1 NA 5.0 NA  3 3.666667  NA
u5 NA 2.333333 5.000000 NA NA 3.4  5 NA       NA  NA
> 
> normalized.mat["u4", "i1"]
[1] 5
>
```

이 실행 결과에서 볼 수 있듯이 ❶ 전체 최소-최대화와 ❷ 사용자 최소-최대화, 그리고 ❸ 아이템 최소-최대화 결과를 확인할 수 있습니다. 또한, 실행 결과가
"직접 계산하기"의 계산 결과와 같음을 확인할 수 있습니다.