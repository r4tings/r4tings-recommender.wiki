**6.3 요약(Summary)**

이번 장에서는 특잇값 분해 기반 협업 필터링으로 추천하기 위해 필요한
개념들을 살펴보았습니다.

- 평점 기준선 추정

- 평점 기준선과 잔차

- 특잇값 분해

- 평점 예측과 Top-N 아이템 추천

다음으로 특잇값 분해 기반 협업 필터링에서 예측 평점을 계산하는 대표적인
방법들을 살펴보았습니다.

- 평점 평균을 이용한 단순 기준선 추정

- 평점 평균을 이용한 일반 기준선 추정

- 평점 기준선과 특잇값 분해로 근사된 잔차 평점 추정치 기반 평점 예측

표. 평점 예측

<table>
    <colgroup>
        <col style="width: 27%;" />
        <col style="width: 40%;" />
        <col style="width: 14%;" />
        <col style="width: 18%;" />
    </colgroup>
    <thead>
        <tr class="header">
            <th>구분</th>
            <th>입력</th>
            <th>적용 기준</th>
            <th>출력</th>
        </tr>
    </thead>
    <tbody>
        <tr class="odd">
            <td>단순 기준선 추정 기반</td>
            <td rowspan="3">원본 또는 정규화된 평점 데이터(정수/실수형)</td>
            <td rowspan="3">사용자/아이템</td>
            <td rowspan="3">Top-N 추천 아이템</td>
        </tr>
        <tr class="even">
            <td>
                일반 기준선 추정 기반<br />
                ($\lambda 2 = 0$, $\lambda 3 = 0$)
            </td>
        </tr>
        <tr class="odd">
            <td>
                일반 기준선 추정 기반<br />
                ($\lambda 2 = 25$, $\lambda 3 = 10$)
            </td>
        </tr>
    </tbody>
</table>


이번 장에서는 모델 기반의 특잇값 분해 기반 협업 필터링으로 예측 평점을
계산하여 추천하는 방법에 대하여 살펴보았습니다. 다음 장에서는 TF-IDF
기반의 콘텐츠 필터링으로 추천하는 방법을 주제로 살펴볼 것입니다.
