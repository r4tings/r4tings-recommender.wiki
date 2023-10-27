**2.4 요약(Summary)**

이번 장에서는 예제 프로그램에서 사용하는 데이터셋들을 살펴보았습니다. 

2.1 "북크로싱 데이터셋"에서는 북크로싱 데이터셋에 대한 전반적인 내용을 살펴보았습니다. 이 장에서 살펴본 북크로싱 데이터셋의 주요 속성들을 다음의 표에서 다시 한번 확인해 봅니다.

북크로싱 데이터셋의 주요 속성


<table style="width:100%;">
<colgroup>
<col style="width: 20%" />
<col style="width: 21%" />
<col style="width: 32%" />
<col style="width: 24%" />
</colgroup>
<thead>
<tr class="header">
<th>데이터</th>
<th>건수</th>
<th>명칭</th>
<th>속성</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td rowspan="2">도서</td>
<td rowspan="2">271,379</td>
<td>국제표준도서번호</td>
<td>ISBN</td>
</tr>
<tr class="even">
<td>도서명</td>
<td>Book-Title</td>
</tr>
<tr class="odd">
<td rowspan="3">도서-평점</td>
<td rowspan="3">1,149,780</td>
<td>사용자ID</td>
<td>User-ID</td>
</tr>
<tr class="even">
<td>국제표준도서번호</td>
<td>ISBN</td>
</tr>
<tr class="odd">
<td>평점</td>
<td>Book-Rating</td>
</tr>
</tbody>
</table>

2.2 "무비렌즈 데이터셋"에서는 무비렌즈 데이터셋에 대한 전반적인 내용을 살펴보았습니다. 이 장에서 살펴본 무비렌즈 데이터셋의 주요 속성들을 다음의 표에서 다시 한번 확인해 봅니다.

무비렌즈 데이터셋의 주요 속성

<table>
<colgroup>
<col style="width: 18%" />
<col style="width: 28%" />
<col style="width: 26%" />
<col style="width: 26%" />
</colgroup>
<thead>
<tr class="header">
<th>데이터</th>
<th>건수</th>
<th>명칭</th>
<th>속성</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td rowspan="2">영화</td>
<td rowspan="2">58,098</td>
<td>영화ID</td>
<td>movieId</td>
</tr>
<tr class="even">
<td>제목</td>
<td>title</td>
</tr>
<tr class="odd">
<td rowspan="3">평점</td>
<td rowspan="3">27,753,444</td>
<td>사용자ID</td>
<td>userId</td>
</tr>
<tr class="even">
<td>영화ID</td>
<td>movieId</td>
</tr>
<tr class="odd">
<td>평점</td>
<td>rating</td>
</tr>
<tr class="even">
<td rowspan="3">태그</td>
<td rowspan="3">1,108,997</td>
<td>사용자ID</td>
<td>movieId</td>
</tr>
<tr class="odd">
<td>태그</td>
<td>tag</td>
</tr>
<tr class="even">
<td>타임스탬프</td>
<td>timestamp</td>
</tr>
</tbody>
</table>


2.3 "예제 데이터셋"에서는 예제 데이터셋에 대한 전반적인 내용을 살펴보았습니다. 이 장에서 살펴본 예제 데이터셋의 주요 속성들을 다음의 표에서 다시 한번 확인해 봅니다.

예제 데이터셋의 주요 속성

<table style="width:100%;">
<colgroup>
<col style="width: 25%" />
<col style="width: 19%" />
<col style="width: 25%" />
<col style="width: 30%" />
</colgroup>
<thead>
<tr class="header">
<th>데이터</th>
<th>건수</th>
<th>명칭</th>
<th>속성</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td rowspan="2">아이템</td>
<td rowspan="2">10</td>
<td>아이템</td>
<td>item</td>
</tr>
<tr class="even">
<td>라벨</td>
<td>label</td>
</tr>
<tr class="odd">
<td rowspan="4">평점</td>
<td rowspan="4">30</td>
<td>사용자</td>
<td>user</td>
</tr>
<tr class="even">
<td>아이템</td>
<td>item</td>
</tr>
<tr class="odd">
<td>평점</td>
<td>rating</td>
</tr>
<tr class="odd">
<td>타임스탬프</td>
<td>timestamp</td>
</tr>
<tr class="even">
<td rowspan="4">태그</td>
<td rowspan="4">30</td>
<td>사용자</td>
<td>user</td>
</tr>
<tr class="odd">
<td>아이템</td>
<td>item</td>
</tr>
<tr class="even">
<td>태그</td>
<td>tag</td>
</tr>
<tr class="odd">
<td>타임스탬프</td>
<td>timestamp</td>
</tr>
<tr class="even">
<td rowspan="4">단어</td>
<td rowspan="4">30</td>
<td>사용자</td>
<td>user</td>
</tr>
<tr class="odd">
<td>아이템</td>
<td>item</td>
</tr>
<tr class="even">
<td>단어</td>
<td>term</td>
</tr>
<tr class="odd">
<td>타임스탬프</td>
<td>timestamp</td>
</tr>
</tbody>
</table>


다음 장에서는 사용자의 서로 다른 평점 성향을 조정하는 방법인 평점 정규화에 관해서 살펴볼 것입니다.