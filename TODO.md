# TODO
* ### 수식 추출
    * #### [[수식 추출_1 | [Korean]-ch-01-math]]
    * #### [[수식 추출_2 | [Korean]-ch-02-math]]
    * #### [[수식 추출_3 | [Korean]-ch-03-math]]
    * #### [[수식 추출_4 | [Korean]-ch-04-math]]
    * #### [[수식 추출_5 | [Korean]-ch-05-math]]
    * #### [[수식 추출_6 | [Korean]-ch-06-math]]
    * #### [[수식 추출_7 | [Korean]-ch-07-math]]
    * #### [[수식 추출_8 | [Korean]-ch-08-math]]
* ### 부록
    * ### [[표기법 | [Korean]-notation]]
    * ### [[수식 추출(extract_math.sh) | [Korean]-math]]
* ### 다국어
    * ### [[レコメンダー システム: ワークブック (TBD) | [Japanese]-home]]
    * ### [[Recommender Systems: The Workbook (TBD) | [English]-home]]


# 참고


[Github 저장소에서 커밋 히스토리를 삭제하는 방법](https://tecadmin.net/delete-commit-history-in-github/)

https://miracleground.tistory.com/entry/GitHub-%ED%86%A0%ED%81%B0-%EC%9D%B8%EC%A6%9D-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%ED%95%98%EA%B8%B0-%EC%98%A4%EB%A5%98-%ED%95%B4%EA%B2%B0-remote-Support-for-password-authentication-was-removed-on-August-13-2021-Please-use-a-personal-access-token-instead


[MP4압축](https://www.videosmaller.com/ko/)

[![](https://markdown-videos-api.jorgenkh.no/youtube/dQw4w9WgXcQ)](https://youtu.be/dQw4w9WgXcQ)


Github wikis git clone
[https:/r4tings/r4tings-recommender-examples/r4tings-recommender-examples.wiki.git](https://github.com/r4tings/r4tings-recommender-examples.wiki.git)

Awesome GitHub Wikis
https://github.com/MyHoneyBadger/awesome-github-wiki

다국어 참조
https://github.com/ethereum/wiki

** 수식 테스트

https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions

https://www.mathjax.org/#demo

[LaTeX to SVG](https://viereck.ch/latex-to-svg/)

**The Cauchy-Schwarz Inequality**

$$\left( \sum_{k=1}^n a_k b_k \right)^2 \leq \left( \sum_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right)$$

This expression uses `\$` to display a dollar sign: $\sqrt{\$4}$

수식 참고
https://en.wikibooks.org/wiki/LaTeX/Mathematics
```
\[
 \begin{matrix}
  a & b & c \\
  d & e & f \\
  g & h & i
 \end{matrix}
\]
```
=>
```
$$
 \begin{matrix}
  a & b & c \\
  d & e & f \\
  g & h & i
 \end{matrix}
$$

```
=

$$
\begin{matrix}
a & b & c \\
d & e & f \\
g & h & i
\end{matrix}
$$


How to convert equation in MathType to Latex
[with 16 comments](https://imronuke.wordpress.com/2012/02/17/how-to-convert-equation-in-mathtype-to-latex/#comments)

Hai..today I wanna convert my equation in MathType to Latex. I used to present my lab seminar using Microsoft Power Point and now I wanna write my thesis using Latex. Therefore, I have to copy my equations in Power Point into my Latex file. Fortunately, MathType has Tex translator. I will show you how to use it.

1. Double click your equation then you will go to MathType

2. Click Preferences –>Cut and Copy Preferences

3. And choose MathML or Latex

4. Copy your equation into your Latex File

5. Finish

$$f:U \times I \to S$$

$$\forall u \in U,{\rm{ }}{i^*} = \mathop {\arg \max f(u,i)}\limits_{i \in I} $$


docx to gfm 변환
pandoc -f docx 변환.docx -t gfm -o 변환.md

수식 추출 Regexp
```
\${1,2}(.*?)\${1,2}


grep -oPh '\${1,2}.(.*?)\${1,2}' *Korean*.md | sort | uniq | sed 's/^/\n/' > [Korean]-math.md

```

https://gist.github.com/TT--/14260aef6c0e31fca5b37e7cb3c53020

[[images/AssociationRuleMining_Class_Diagram.svg]]

https://raw.githubusercontent.com/wiki/r4tings/r4tings-recommender-examples/images/AssociationRuleMining_Class_Diagram.svg?token=GHSAT0AAAAAAB6DEUQUOKLJCKIS4IRZKW4CY64V3WA