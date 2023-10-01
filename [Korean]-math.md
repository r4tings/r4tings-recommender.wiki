
$- 3.333333\dot 3$

$ 그리고 사용자 $

$${{\mathop{\rm dist}\nolimits} _{{\rm{WeightedEuclidean}}}}(i,j) = \sqrt {\sum\nolimits_{u \in {U_i} \cap {U_j}} {{w_u}{{\left| {{r_{u,i}} - {r_{u,j}}} \right|}^2}} } $$

$${{\mathop{\rm dist}\nolimits} _{{\rm{WeightedEuclidean}}}}(u,v) = \sqrt {\sum\nolimits_{i \in {I_u} \cap {I_v}} {{w_i}{{\left| {{r_{u,i}} - {r_{v,i}}} \right|}^2}} } $$

$${{\mathop{\rm dist}\nolimits} _{euclidean}}(u,v) = \sqrt {\sum\nolimits_{i \in {I_u} \cap {I_v}} {{{\left| {{r_{u,i}} - {r_{v,i}}} \right|}^2}} } $$

$${{\mathop{\rm dist}\nolimits} _{euclidean}}\;(4,5) = \sqrt {(4 + 1) \times \frac{{10}}{2}}  = 5$$

$${{\mathop{\rm dist}\nolimits} _{WeightedEuclidean}}(3,1) = \sqrt {(2.5 + 2.5) \times \frac{5}{2}}  = 1.1180339$$

$${{\mathop{\rm sim}\nolimits} _{{\mathop{\rm WeightedEuclidean}\nolimits} }}(4,5) = \frac{1}{{1 + 5}} = 0.1666667$$

$${{\mathop{\rm sim}\nolimits} _{euclidean}}(3,1) = \frac{1}{{1 + 1.1180339}} = 0.4721359$$

$${{\mathop{\rm sim}\nolimits} _{euclidean}}(i,j) = \frac{1}{{1 + {{{\mathop{\rm dist}\nolimits} }_{euclidean}}(i,j)}}$$

$${{\mathop{\rm sim}\nolimits} _{euclidean}}(u,v) = \frac{1}{{1 + {{{\mathop{\rm dist}\nolimits} }_{euclidean}}(u,v)}}$$

$${{\mathop{\rm sim}\nolimits} _{jaccard}}(3,1) = \frac{1}{{1 + 1 + 1}} = 0.3333333$$

$${{\mathop{\rm sim}\nolimits} _{jaccard}}(4,5) = \frac{1}{{1 + 2 + 4}} = 0.1428571$$

$${{\mathop{\rm sim}\nolimits} _{pearson}}(3,1) = \frac{1}{{1 + (1 - 1)}} = 1$$

$${{\mathop{\rm sim}\nolimits} _{pearson}}(i,j) = \frac{1}{{1 + (1 - 1)}} = 1$$

$${{\mathop{\rm sim}\nolimits} _{tanimoto}}(3,1) = \frac{1}{{{{(\sqrt 2 )}^2} + {{(\sqrt 2 )}^2} - 1}} = 0.3333333$$

$${{\mathop{\rm sim}\nolimits} _{tanimoto}}(4,5) = \frac{1}{{{{(\sqrt 5 )}^2} + {{(\sqrt 3 )}^2} - 1}} = 0.1428571$$

$${\bf{x'}} = \frac{{\bf{x}}}{{\left\| {\bf{x}} \right\|}}$$

$${\hat r_{{\rm{u4,i3}}}} = 2.7083333 - 0.0492211 = 2.6591122$$

$${\hat r_{4,1}} = \frac{{3 - 0.5}}{{3 - 0.5}}(5 - 1) + 1 = 5$$

$${\hat r_{4,1}} = \frac{{3 - 0.5}}{{5 - 0.5}}(5 - 1) + 1 = 3.2222222$$

$${\hat r_{4,1}} = \frac{{3 - 2.1666666}}{{1.4433757}} = 0.5773503$$

$${\hat r_{4,1}} = \frac{{3 - 3.3333333}}{{1.5705625}} =  - 0.2122382$$

$${\hat r_{4,1}} = \frac{{3 - 3}}{{1.3390681}} = 0$$

$${\hat r_{4,1}} = \frac{3}{{{{10}^1}}} = 0.3$$

$${\hat r_{4,1}} = 3 - 2.1666666 = 0.8333333$$

$${\hat r_{4,1}} = 3 - 3 = 0$$

$${\hat r_{4,1}} = 3\begin{array}{*{20}{l}} { - 3.333333\dot 3} \end{array} = \begin{array}{*{20}{l}} { - 0.333333\dot 3} \end{array}$$

$${\hat r_{4,3}} = \frac{{\left( {0.9936053 \times 3} \right) + \left( {0.9847836 \times 4.5} \right) + \left( {0.8185875 \times 3.5} \right)}}{{\left| {0.9936053} \right| + \left| {0.9847836} \right| + \left| {0.8185875} \right|}} = 3.6744673$$

$${\hat r_{4,3}} = \frac{{\left( {0.996473 \times 4} \right) + \left( {0.9478988 \times 1} \right) + \left( {0.8288487 \times 3.5} \right)}}{{\left| {0.996473} \right| + \left| {0.9478988} \right| + \left| {0.8288487} \right|}} = {\rm{2}}{\rm{.825149}}$$

$${\hat r_{4,3}} = 2.375 + \frac{{\left( {0.975441 \times (3 - 2.1666666)} \right) + \left( {0.343164 \times (3.5 - 2.5)} \right) + \left( {0.1104315 \times (4.5 - 4.3333333)} \right)}}{{\left| {0.975441} \right| + \left| {0.343164} \right| + \left| {0.1104315} \right|}} = 3.1968382$$

$${\hat r_{4,3}} = 2.375 + 1.600781 \times \frac{{\left( {0.975441 \times \frac{{3 - 2.1666666}}{{1.4433756}}} \right) + \left( {0.343164 \times \frac{{3.5 - 2.5}}{{1.0801234}}} \right) + \left( {0.1104315 \times \frac{{4.5 - 4.3333333}}{{0.7637626}}} \right)}}{{\left| {0.975441} \right| + \left| {0.343164} \right| + \left| {0.1104315} \right|}} = 3.3887394$$

$${\hat r_{4,3}} = 3.3333333 + \frac{{\left( {0.8499498 \times (1 - 2.9285714)} \right) + \left( {0.2260608 \times (3.5 - 2.7857142)} \right)}}{{\left| {0.8499498} \right| + \left| {0.2260608} \right|}} = 1.960004$$

$${\hat r_{4,3}} = 3.3333333 + 1.5705625 \times \frac{{\left( {0.8499498 \times \frac{{1 - 2.9285714}}{{1.7660825}}} \right) + \left( {0.2260608 \times \frac{{3.5 - 2.7857142}}{{1.149534}}} \right)}}{{\left| {0.8499498} \right| + \left| {0.2260608} \right|}} = 2.1836195$$

$${\hat r_{u,i}} = {r_{u,i}} - {\mu _i}$$

$${\hat r_{u,i}} = {r_{u,i}} - {\mu _u}$$

$${\hat r_{u,i}} = {r_{u,i}} - \mu $$

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {\mu _i}}}{{{\sigma _i}}}$$

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {\mu _u}}}{{{\sigma _u}}}$$

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {r_{\min }}}}{{{r_{\max }} - {r_{\min }}}}$$

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {r_{\min }}}}{{{r_{\max }} - {r_{\min }}}}({r_{new\_\max }} - {r_{new\_\min }}) + {r_{new\_\min }}$$

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {r_i}_{_{\min }}}}{{{r_i}_{_{\max }} - {r_i}_{_{\min }}}}$$

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {r_i}_{_{\min }}}}{{{r_i}_{_{\max }} - {r_i}_{_{\min }}}}({r_{new\_\max }} - {r_{new\_\min }}) + {r_{new\_\min }}$$

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {r_u}_{_{\min }}}}{{{r_u}_{_{\max }} - {r_u}_{_{\min }}}}$$

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - {r_u}_{_{\min }}}}{{{r_u}_{_{\max }} - {r_u}_{_{\min }}}}({r_{new\_\max }} - {r_{new\_\min }}) + {r_{new\_\min }}$$

$${\hat r_{u,i}} = \frac{{{r_{u,i}} - \mu }}{\sigma }$$

$${\hat r_{u,i}} = \frac{{{r_{u,i}}}}{{{{10}^j}}}$$

$${\hat r_{u,i}} = \frac{{\sum\nolimits_{j \in {N_u}(i)} {{w_{i,j}}{r_{u,j}}} }}{{\sum\nolimits_{j \in {N_u}(i)} {\left| {{w_{i,j}}} \right|} }} = \frac{{\sum\nolimits_{j \in {N_u}(i)} {{\mathop{\rm sim}\nolimits} (i,j) \cdot {r_{u,j}}} }}{{\sum\nolimits_{j \in {N_u}(i)} {\left| {{\mathop{\rm sim}\nolimits} (i,j)} \right|} }}$$

$${\hat r_{u,i}} = \frac{{\sum\nolimits_{v \in {N_i}(u)} {{w_{u,v}}{r_{v,i}}} }}{{\sum\nolimits_{v \in {N_i}(u)} {\left| {{w_{u,v}}} \right|} }} = \frac{{\sum\nolimits_{v \in {N_i}(u)} {{\mathop{\rm sim}\nolimits} (u,v) \cdot {r_{v,i}}} }}{{\sum\nolimits_{v \in {N_i}(u)} {\left| {{\mathop{\rm sim}\nolimits} (u,v)} \right|} }}$$

$${\hat r_{u,i}} = \left\{ \begin{array}{l} 1 \ { \rm{ if }} \ {r_{u,i}} \ge \gamma \\ 0 \ { \rm{ otherwise}} \end{array} \right.$$

$${\hat r_{u4,i5}} = 3.3333333 + \frac{{0.2260608 \times (4 - 2.7857142)}}{{\left| {0.2260608} \right|}} = 4.547619$$

$${\hat r_{u4,i5}} = 3.3333333 + 1.5705625 \times \frac{{0.2260608 \times \frac{{4 - 2.7857142}}{{1.149534}}}}{{\left| {0.2260608} \right|}} = 4.9923635$$

$${\hat r_{ui}} = {\mu _i} + {\sigma _i}\frac{{\sum\nolimits_{j \in {N_u}(i)} {{w_{i,j}}{z_{u,j}}} }}{{\sum\nolimits_{j \in {N_u}(i)} {\left| {{w_{i,j}}} \right|} }} = {\mu _i} + {\sigma _i}\frac{{\sum\nolimits_{j \in {N_u}(i)} {{\mathop{\rm sim}\nolimits} (i,j) \cdot (\frac{{{r_{u,j}} - {\mu _j}}}{{{\sigma _j}}})} }}{{\sum\nolimits_{j \in {N_u}(i)} {\left| {{\mathop{\rm sim}\nolimits} (i,j)} \right|} }}$$

$${\hat r_{ui}} = {\mu _i} + \frac{{\sum\nolimits_{j \in {N_u}(i)} {{w_{i,j}}{s_{u,j}}} }}{{\sum\nolimits_{j \in {N_u}(i)} {\left| {{w_{i,j}}} \right|} }} = {\mu _i} + \frac{{\sum\nolimits_{j \in {N_u}(i)} {{\mathop{\rm sim}\nolimits} (i,j) \cdot ({r_{u,j}} - {\mu _j})} }}{{\sum\nolimits_{j \in {N_u}(i)} {\left| {{\mathop{\rm sim}\nolimits} (i,j)} \right|} }}$$

$${\hat r_{ui}} = {\mu _u} + {\sigma _u}\frac{{\sum\nolimits_{v \in {N_i}(u)} {{w_{u,v}}{z_{v,i}}} }}{{\sum\nolimits_{v \in {N_i}(u)} {\left| {{w_{u,v}}} \right|} }} = {\mu _u} + {\sigma _u}\frac{{\sum\nolimits_{v \in {N_i}(u)} {{\mathop{\rm sim}\nolimits} (u,v) \cdot (\frac{{{r_{v,i}} - {\mu _v}}}{{{\sigma _v}}})} }}{{\sum\nolimits_{v \in {N_i}(u)} {\left| {{\mathop{\rm sim}\nolimits} (u,v)} \right|} }}$$

$${\hat r_{ui}} = {\mu _u} + \frac{{\sum\nolimits_{v \in {N_i}(u)} {{w_{u,v}}{s_{v,i}}} }}{{\sum\nolimits_{v \in {N_i}(u)} {\left| {{w_{u,v}}} \right|} }} = {\mu _u} + \frac{{\sum\nolimits_{v \in {N_i}(u)} {{\mathop{\rm sim}\nolimits} (u,v) \cdot ({r_{v,i}} - {\mu _v})} }}{{\sum\nolimits_{v \in {N_i}(u)} {\left| {{\mathop{\rm sim}\nolimits} (u,v)} \right|} }}$$

$${\hat r_{ui}} = {b_{ui}} + ({{\bf{p}}_u} \times {\bf{\sigma }}) \cdot {{\bf{q}}_i} = {b_{ui}} + \sum\limits_k {{p_{uk}}{\sigma _k}{q_{ik}}} $$

$${\mathop{\rm confidence}\nolimits} (X \Rightarrow Y) = \frac{{0.4}}{{0.8}} = 0.5$$

$${\mathop{\rm confidence}\nolimits} (X \Rightarrow Y) = P(Y|X) = \frac{{P(X,Y)}}{{P(X)}} = \frac{{support(X \Rightarrow Y)}}{{support(X)}}$$

$${\mathop{\rm dist}\nolimits} (a,b) = \sqrt {\sum\nolimits_1^n {{{({a_i} - {b_i})}^2}} } $$

$${\mathop{\rm dist}\nolimits} (x,y) = 1 - {\mathop{\rm sim}\nolimits} (x,y)$$

$${\mathop{\rm idf}\nolimits} ({t_i},D) = \log_{10}(\frac{|D|}{n_{t_i}})$$

$${\mathop{\rm lift}\nolimits} (X \Rightarrow Y) = \frac{{P(Y|X)}}{{P(Y)}} = \frac{{P(X,Y)}}{{P(X) \cdot P(Y)}} = \frac{{{\mathop{\rm confidence}\nolimits} (X \Rightarrow Y)}}{{{\mathop{\rm support}\nolimits} (Y)}}$$

$${\mathop{\rm lift}\nolimits} (X \Rightarrow Y) = \frac{1}{1} = 1$$

$${\mathop{\rm pearson}\nolimits} (i,j) = \frac{{\sum\nolimits_{u \in {U_i} \cap {U_j}} {({r_{u,i}} - {\mu _i})({r_{u,j}} - {\mu _j})} }}{{\sqrt {\sum\nolimits_{u \in {U_i} \cap {U_j}} {{{({r_{u,i}} - {\mu _i})}^2}} } \sqrt {\sum\nolimits_{u \in {U_i} \cap {U_j}} {{{({r_{u,j}} - {\mu _j})}^2}} } }}$$

$${\mathop{\rm pearson}\nolimits} (i,j) = \frac{{n\sum\nolimits_{u \in {U_i} \cap {U_j}} {{r_{u,i}}{r_{u,j}} - \sum\nolimits_{u \in {U_i} \cap {U_j}} {{r_{u,i}}} \sum\nolimits_{u \in {U_i} \cap {U_j}} {{r_{u,j}}} } }}{{\sqrt {n\sum\nolimits_{u \in {U_i} \cap {U_j}} {r_{u,i}^2 - {{(\sum\nolimits_{u \in {U_i} \cap {U_j}} {{r_{u,i}}} )}^2}} } \sqrt {n\sum\nolimits_{u \in {U_i} \cap {U_j}} {r_{u,j}^2 - {{(\sum\nolimits_{u \in {U_i} \cap {U_j}} {{r_{u,j}}} )}^2}} } }}$$

$${\mathop{\rm pearson}\nolimits} (u,v) = \frac{{\sum\nolimits_{i \in {I_u} \cap {I_v}} {({r_{u,i}} - {\mu _u})({r_{v,i}} - {\mu _v})} }}{{\sqrt {\sum\nolimits_{i \in {I_u} \cap {I_v}} {{{({r_{u,i}} - {\mu _u})}^2}} } \sqrt {\sum\nolimits_{i \in {I_u} \cap {I_v}} {{{({r_{v,i}} - {\mu _v})}^2}} } }}$$

$${\mathop{\rm pearson}\nolimits} (u,v) = \frac{{n\sum\nolimits_{i \in {I_u} \cap {I_v}} {{r_{u,i}}{r_{v,i}} - \sum\nolimits_{i \in {I_u} \cap {I_v}} {{r_{u,i}}} \sum\nolimits_{i \in {I_u} \cap {I_v}} {{r_{v,i}}} } }}{{\sqrt {n\sum\nolimits_{i \in {I_u} \cap {I_v}} {r_{u,i}^2 - {{(\sum\nolimits_{i \in {I_u} \cap {I_v}} {{r_{u,i}}} )}^2}} } \sqrt {n\sum\nolimits_{i \in {I_u} \cap {I_v}} {r_{v,i}^2 - {{(\sum\nolimits_{i \in {I_u} \cap {I_v}} {{r_{v,i}}} )}^2}} } }}$$

$${\mathop{\rm sim}\nolimits} ({{\bf{x}}_a},{{\bf{x}}_b}) = cos({{\bf{x}}_a},{{\bf{x}}_b}) = \frac{{{\bf{x}}_a^{\rm T}{{\bf{x}}_b}}}{{{{\left\| {{{\bf{x}}_a}} \right\|}_2}{{\left\| {{{\bf{x}}_b}} \right\|}_2}}} = \frac{{\sum\nolimits_1^n {{a_i}{b_i}} }}{{\sqrt {\sum\nolimits_1^n {a_i^2} } \sqrt {\sum\nolimits_1^n {b_i^2} } }}$$

$${\mathop{\rm sim}\nolimits} (a,b) = \frac{1}{{1 + {\mathop{\rm dist}\nolimits} ({{\bf{x}}_a},{{\bf{x}}_b})}}$$

$${\mathop{\rm sim}\nolimits} (x,y) = \frac{1}{{1 + {\mathop{\rm dist}\nolimits} (x,y)}}$$

$${\mathop{\rm sim}\nolimits} {(3,1)_{cosine}} = \frac{{(1 \times 0.5) + (3.5 \times 3)}}{{\sqrt {{1^2} + {{3.5}^2}}  \times \sqrt {{{0.5}^2} + {3^2}} }} = 0.9936053$$

$${\mathop{\rm sim}\nolimits} {(3,1)_{cosine}} = \frac{{{\rm{( - 1}}{\rm{.375}} \times {\rm{ - 1}}{\rm{.6666667) + (1}}{\rm{.125}} \times {\rm{0}}{\rm{.8333333) + ( - 1}}{\rm{.375}} \times {\rm{0) + (0}} \times {\rm{0}}{\rm{.8333333) + (1}}{\rm{.625}} \times {\rm{0)}}}}{{\sqrt {{1^2} + {{3.5}^2} + {1^2} + {0^2} + {4^2}}  \times \sqrt {{{0.5}^2} + {3^2} + {0^2} + {3^2} + {0^2}} }} = 0.5705628$$

$${\mathop{\rm sim}\nolimits} {(3,1)_{cosine}} = \frac{{\left( { - 0.8589557 \times  - 1.1547005} \right) + \left( {0.7027819 \times 0.5773503} \right)}}{{\sqrt { - {{0.8589557}^2} + {{0.7027819}^2}}  \times \sqrt { - {{1.1547005}^2} + {{0.5773503}^2}} }} = 0.975441$$

$${\mathop{\rm sim}\nolimits} {(3,1)_{cosine}} = \frac{{\left( { - 1.375 \times  - 1.6666667} \right) + \left( {1.125 \times 0.8333333} \right)}}{{\sqrt {{{1.375}^2} + {{1.125}^2}}  \times \sqrt { - {{1.6666667}^2} + {{0.8333333}^2}} }} = 0.975441$$

$${\mathop{\rm sim}\nolimits} {(4,5)_{cosine}} = \frac{{(5 \times 3) + (3.5 \times 2.5)}}{{\sqrt {{5^2} + {{3.5}^2}}  \times \sqrt {{3^2} + {{2.5}^2}} }}{\rm{ = }}0.996473$$

$${\mathop{\rm sim}\nolimits} {(4,5)_{cosine}}\frac{{(1.0611909 \times  - 0.5) + (0.1061191 \times  - 1.1666667)}}{{\sqrt {{{1.0611909}^2} + {{0.1061191}^2}}  \times \sqrt { - {{0.5}^2} +  - {{1.1666667}^2}} }}{\rm{ = }} - 0.4834227$$

$${\mathop{\rm sim}\nolimits} {(i,j)_{cosine}} = \frac{{\sum\nolimits_{u \in {U_i} \cap {U_j}} {{r_{u,i}}{r_{u,j}}} }}{{\sqrt {\sum\nolimits_{u \in {U_i} \cap {U_j}} {r_{u,i}^2} } \sqrt {\sum\nolimits_{u \in {U_i} \cap {U_j}} {r_{u,j}^2} } }}$$

$${\mathop{\rm sim}\nolimits} {(u,v)_{cosine}} = \frac{{\sum\nolimits_{i \in {I_u} \cap {I_v}} {{r_{u,i}}{r_{v,i}}} }}{{\sqrt {\sum\nolimits_{i \in {I_u} \cap {I_v}} {r_{u,i}^2} } \sqrt {\sum\nolimits_{i \in {I_u} \cap {I_v}} {r_{v,i}^2} } }}$$

$${\mathop{\rm smc}\nolimits} (3,1) = \frac{{1 + 2}}{{1 + 1 + 1 + 2}} = 0.6$$

$${\mathop{\rm smc}\nolimits} (4,5) = \frac{{1 + 1}}{{1 + 2 + 4 + 1}} = 0.25$$

$${\mathop{\rm support}\nolimits} (X \Rightarrow Y) = \frac{2}{5} = 0.4$$

$${\mathop{\rm support}\nolimits} (X \Rightarrow Y) = P(X,Y) = P(X \wedge Y) = P(X \cap Y) = \frac{{\sigma (X,Y)}}{{\left| T \right|}}$$

$${\mathop{\rm support}\nolimits} (X) = P(X) = \frac{{\sigma (X)}}{{\left| T \right|}}$$

$${\mathop{\rm tf}\nolimits}  - idf({t_i},{d_j},D) = {\mathop{\rm tf}\nolimits} ({t_i},{d_j}) \times {\mathop{\rm idf}\nolimits} ({t_i},D)$$

$${\mathop{\rm tf}\nolimits}  - idf({t_i},{d_j},D) = 2 \times {\rm{0}}{\rm{.2218487}} = {\rm{0}}{\rm{.4436975}}$$

$${\mathop{\rm tf}\nolimits} ({t_i},{d_j}) = {w_{{t_i},{d_j}}}$$

$${\rm{\hat R}} \approx {\rm{B + }}{{\rm{P}}_{\rm{k}}}{\Sigma _k}Q_k^{\rm T}$$

$${\rm{support(X)}} = \frac{3}{5} = 0.6$$

$${\rm{support(X)}} = \frac{4}{5} = 0.8$$

$${\sigma _i} = \sqrt {\frac{{\sum\nolimits_{u \in {U_i}} {{{({r_{u,i}} - {\mu _i})}^2}} }}{{\left| {{U_i}} \right| - 1}}} $$

$${\sigma _i}$$

$${\sigma _u} = \sqrt {\frac{{\sum\nolimits_{i \in {I_u}} {{{({r_{u,i}} - {\mu _u})}^2}} }}{{\left| {{I_u}} \right| - 1}}} $$

$${\sigma _u}$$

$${A_k} \approx {U_k}{\Sigma _k}{V_k}^{\rm{T}}$$

$${b_{{\rm{i1}}}} = 2.166667 - 3 =  - 0.8333333$$

$${b_{{\rm{u4,i1}}}} = 3 + 0.3333333 - 0.8333333 = {\rm{2}}{\rm{.5}}$$

$${b_{{\rm{u4,i3}}}} = 3 + 0.3333333 - 0.625 = {\rm{2}}{\rm{.7083333}}$$

$${b_{{\rm{u4}}}} = 3.333333 - 3 = 0.3333333$$

$${b_{ui}} = \mu  + {b_u} + {b_i}$$

$${b_i} = {\mu _i} - \mu $$

$${b_i} = \frac{{\sum\nolimits_{i \in {I_u}} {({r_{ui}} - \mu )} }}{{\left| {{U_i}} \right| + \lambda 2}}$$

$${b_u} = {\mu _u} - \mu $$

$${b_u} = \frac{{\sum\nolimits_{i \in {I_u}} {({r_{ui}} - \mu  - {b_i})} }}{{\left| {{I_u}} \right| + \lambda 3}}$$

$${L_2} = {\left\| {\bf{x}} \right\|_2} = {(\sum\limits_{i = 1}^n {{{\left| {{x_i}} \right|}^2}} ) ^{{ \!\mathord{\left.1/ {\vphantom {1 2}}\right.2}}}} = \sqrt {\sum\limits_{i = 1}^n {{{\left| {{x_i}} \right|}^2}} } $$

$${L_2} = \sqrt {\left| {{{\rm{1}}^{\rm{2}}}} \right|{\rm{ + }}\left| {{{0.4436975}^{\rm{2}}}} \right|{\rm{ + }}\left| {{{0.5228787}^{\rm{2}}}} \right|}  = {\rm{1}}{\rm{.2125468}}$$

$${L_p} = {\left\| {\bf{x}} \right\|_p} = {(\sum\limits_{i = 1}^n {{{\left| {{x_i}} \right|}^p}} )^{{\raise0.7ex\hbox{1} \!\mathord \left/ {\vphantom {1 p}}\right.-p}}}}$$

$${r_{4,1}} =  - 0.333333\dot 3 + 3.333333\dot 3 = 3$$

$${r_{4,1}} = ( - 0.2122381 \times 1.5705625) + 3.3333333 = 3$$

$${r_{4,1}} = (0 \times 1.3390681) + 3 = 3$$

$${r_{4,1}} = (0.5773502 \times 1.4433756) + 2.1666666 = 3$$

$${r_{4,1}} = \frac{{(3.2222222 - 1)(5 - 0.5)}}{{5 - 1}} + 0.5 = 3$$

$${r_{4,1}} = \frac{{(5 - 1)(3 - 0.5)}}{{5 - 1}} + 0.5 = 3$$

$${r_{4,1}} = 0 + 3 = 3$$

$${r_{4,1}} = 0.3 \times {10^1} = 3$$

$${r_{4,1}} = 0.8333333 + 2.1666666 = 3$$

$${r_{u,i}} = ({\hat r_{u,i}} \times {\sigma _i}) + {\mu _i}$$

$${r_{u,i}} = ({\hat r_{u,i}} \times {\sigma _u}) + {\mu _u}$$

$${r_{u,i}} = ({\hat r_{u,i}} \times \sigma ) + \mu $$

$${r_{u,i}} = {\hat r_{u,i}} \times {10^j}$$

$${r_{u,i}} = {\hat r_{u,i}} + {\mu _i}$$

$${r_{u,i}} = {\hat r_{u,i}} + {\mu _u}$$

$${r_{u,i}} = \frac{{({{\hat r}_{u,i}} - {r_{new\_\min }})({r_u}_{_{\max }} - {r_u}_{_{\min }})}}{{{r_{new\_\max }} - {r_{new\_\min }}}} + {r_u}_{_{\min }}$$

$${s_{u,i}} = {r_{u,i}} - {\mu _i}$$

$${s_{u,i}} = {r_{u,i}} - {\mu _u}$$

$${z_{{\rm{u4,i1}}}} = 3 - 2.5 = 0.5$$

$${z_{u,i}} = \frac{{{r_{u,i}} - {\mu _i}}}{{{\sigma _i}}}$$

$${z_{u,i}} = \frac{{{r_{u,i}} - {\mu _u}}}{{{\sigma _u}}}$$

$${z_{ui}} = {r_{ui}} - {b_{ui}}$$

$$\forall u \in U,{\rm{ }}{i^*} = \mathop {\arg \max f(u,i)}\limits_{i \in I} \$$

$$\frac{{6.5}}{3} = 2.1666666$$

$$\hat w = \frac{{0.4436975}}{{1.2125468}} = {\rm{0}}{\rm{.365922}}$$

$$\left| {{I_u}} \right|$$

$$\left| R \right|$$

$$\sigma  = \sqrt {\frac{{\sum\nolimits_1^n {{{({r_{u,i}} - \mu )}^2}} }}{{\left| R \right| - 1}}} $$

$$\sigma (X) = \left| {\{ {t_i}|X \subseteq {t_i},{t_i} \in T\} } \right|$$

$$\sqrt { - {{1.375}^2} + {{1.125}^2} +  - {{1.375}^2} + {0^2} + {{1.625}^2}} $$

$$\sqrt {2.4666666}  = 1.5705625$$

$$A = U\sum {V^T}$$

$$dis{t_{wed}}(a,b) = \sqrt {\sum\nolimits_1^n {{w_i}{{({a_i} - {b_i})}^2}} } $$

$$dist(a,b) = \sum\nolimits_1^n {\left| {{a_i} - {b_i}} \right|} $$

$$f:U \times I \to S$$

$$pearson({{\bf{x}}_a},{{\bf{x}}_b}) = \frac{{{\mathop{\rm cov}} ({{\bf{x}}_a},{{\bf{x}}_b})}}{{{\sigma _{{{\bf{x}}_a}}}{\sigma _{{{\bf{x}}_b}}}}} = \frac{{\frac{{\sum\nolimits_i^n {({a_i} - {\mu _a})({b_i} - {\mu _b})} }}{{n - 1}}}}{{\sqrt {\frac{{\sum\nolimits_1^n {{{({a_i} - {\mu _a})}^2}} }}{{n - 1}}} \sqrt {\frac{{\sum\nolimits_1^n {{{({b_i} - {\mu _b})}^2}} }}{{n - 1}}} }} = \frac{{\sum\nolimits_1^n {({a_i} - {\mu _a})({b_i} - {\mu _b})} }}{{\sqrt {\sum\nolimits_1^n {{{({a_i} - {\mu _a})}^2}} } \sqrt {\sum\nolimits_1^n {{{({b_i} - {\mu _b})}^2}} } }}$$

$$SF = \frac{{AS}}{{PS}}$$

$$sim{(4,5)_{\cos ine}} = \frac{{(1.6666667 \times  - 0.375) + (1.6666667 \times  - 0.875)}}{{\sqrt {{{1.6666667}^2} + {{1.6666667}^2}}  \times \sqrt { - {{0.375}^2} +  - {{0.875}^2}} }}{\rm{ = }} - 0.4834227$$

$$X \Rightarrow Y$$

$$x,y \in X,{\rm{ }}{\mathop{\rm sim}\nolimits} :X \times X \to \mathbb{R}$$

$$x,y,z \in X,{\rm{ }}{\mathop{\rm dist}\nolimits} :X \times X \to \mathbb{R}$$

$(0 \times 0) + (1 \times 1) + (0 \times 0) + (1 \times 0) + (0 \times 1)$

$(1 \times 0) + (1 \times 1) + (0 \times 1) + (0 \times 0) + (1 \times 0) + (0 \times 1) + (1 \times 0) + (1 \times 0)$

$(1 \times 0.365922)$

$(1 \times 0.5) + (3.5 \times 3)$

$(1.0611909 \times  - 0.5) + (0.1061191 \times  - 1.1666667)$

$(5 \times 3) + (3.5 \times 2.5)$

$, $

${{\bf{p}}_u}$

${{\bf{x}}_a} = ({a_1},{a_2} \cdots {a_n})$

${{\bf{x}}_a} = ({a_1},{a_2}, \cdots ,{a_n})$

${{\bf{x}}_a}$

${{\bf{x}}_b} = ({b_1},{b_2}, \cdots ,{b_n})$

${{\bf{x}}_b}$

${{\bf{x}}_i}$

${{\bf{x}}_j}$

${{\mathop{\rm dist}\nolimits} _{euclidean}}(i,j)$

${{\mathop{\rm dist}\nolimits} _{euclidean}}(u,v)$

${{\rm{P}}_{\rm{k}}}$

${\bf{x}}$

${\bf{x}}_a^{\rm T}{{\bf{x}}_b} = \sum\nolimits_1^n {{a_i}{b_i}} = {a_1}{b_1} + {a_2}{b_2} + \cdots {a_n}{b_n}$

${\bf{x}}_a^{\rm T}{{\bf{x}}_b}$

${\hat r_{u,i}}$

${\hat r_{ui}} \in R'$

${\hat r_{ui}}$

${\left\| {{{\bf{x}}_a}} \right\|_2}$

${\left\| {{{\bf{x}}_b}} \right\|_2}$

${\log _{10}}1.\dot 6 \approx {\rm{0}}{\rm{.2218487}}$

${\log _{10}}5 = {\log _{10}}10 - {\log _{10}}2 = 1 - 0.30103 = 0.69897$

${\mathop{\rm confidence}\nolimits} (X \Rightarrow Y)$

${\mathop{\rm dist}\nolimits} $

${\mathop{\rm dist}\nolimits} ({{\bf{x}}_a},{{\bf{x}}_b})$

${\mathop{\rm dist}\nolimits} (x,y) = {\mathop{\rm dist}\nolimits} (y,x)$

${\mathop{\rm dist}\nolimits} (x,z) \le {\mathop{\rm dist}\nolimits} (x,y) + {\mathop{\rm dist}\nolimits} (y,z)$

${\mathop{\rm idf}\nolimits} ({t_i},D) = {\log _{10}}(\frac{{10}}{6}) = {\log _{10}}(1.6666666) \approx {\rm{0}}{\rm{.2218487}}$

${\mathop{\rm idf}\nolimits} ({t_i},D)$

${\mathop{\rm pearson}\nolimits} (i,j)$

${\mathop{\rm pearson}\nolimits} (u,v)$

${\mathop{\rm sim}\nolimits} $

${\mathop{\rm sim}\nolimits} (x,y) \le {\mathop{\rm sim}\nolimits} (x,x)$

${\mathop{\rm sim}\nolimits} (x,y) = {\mathop{\rm sim}\nolimits} (y,x)$

${\mathop{\rm support}\nolimits} (X \Rightarrow Y)$

${\mathop{\rm support}\nolimits} (X)$

${\mathop{\rm tf}\nolimits}  - idf({t_i},{d_j},D)$

${\mathop{\rm tf}\nolimits} ({t_i},{d_j})$

${\mu _i}$

${\mu _j}$

${\mu _u}$

${\mu _v}$

${\mu_j}$

${\rm{( - 0}}{\rm{.3333333}} \times {\rm{0) + (1}}{\rm{.6666667}} \times {\rm{ - 0}}{\rm{.375) + (0}} \times {\rm{0}}{\rm{.625) + ( - 2}}{\rm{.8333333}} \times {\rm{0) + (0}}{\rm{.1666667}} \times {\rm{ - 0}}{\rm{.875) + (0}} \times {\rm{0}}{\rm{.625) + (0}}{\rm{.1666667}} \times {\rm{0) + (1}}{\rm{.1666667}} \times {\rm{0)}}$

${\rm{( - 1}}{\rm{.375}} \times {\rm{ - 1}}{\rm{.6666667) + (1}}{\rm{.125}} \times {\rm{0}}{\rm{.8333333) + ( - 1}}{\rm{.375}} \times {\rm{0) + (0}} \times {\rm{0}}{\rm{.8333333) + (1}}{\rm{.625}} \times {\rm{0)}}$

${\rm{B}}$

${\rm{hat R}}$

${\sigma _i}$

${\sigma _j}$

${\sigma _k}$

${\Sigma _k}$

${\sigma _u}$

${\sigma _v}$

${0^ \circ }$

${10^1}$

${10^j}$

${180^ \circ }$

${90^ \circ }$

${A^T}A$

${b_{{\rm{i1}}}} = \frac{{(0.5 - 3) + (3 - 3) + (3 - 3)}}{{3 + 0}} =  - 0.8333333$

${b_{{\rm{i1}}}} = \frac{{(0.5 - 3) + (3 - 3) + (3 - 3)}}{{3 + 25}} =  - 0.0892857$

${b_{{\rm{u4,i1}}}} = 3 + 0.3 - 0.8333333 = 2.4666667$

${b_{{\rm{u4}}}} = \frac{{{\rm{(3 - 3 - 0}}{\rm{.8333333) + (5 - 3 - 0}}{\rm{.7) + (0}}{\rm{.5 - 3 + 1) + (3}}{\rm{.5 - 3 + 0}}{\rm{.5) + (3}}{\rm{.5 - 3 - 0}}{\rm{.5) + (4}}{\rm{.5 - 3 - 1}}{\rm{.3333333)}}}}{{6 + 0}} = 0.3$

${b_{{\rm{u4}}}} = \frac{{{\rm{(3 - 3 + 0}}{\rm{.0892857) + (5 - 3 - 0}}{\rm{.1166667) + (0}}{\rm{.5 - 3 + 0}}{\rm{.1071429) + (3}}{\rm{.5 - 3 + 0}}{\rm{.0689655) + (3}}{\rm{.5 - 3 - 0}}{\rm{.0192308) + (4}}{\rm{.5 - 3 - 0}}{\rm{.1428571)}}}}{{6 + 10}} = 0.124165$

${b_{ui}}$

${b_i}$

${b_u}$

${d_1}$

${d_2}$

${d_j}$

${d_m}$

${i^*} \in I$

${i_{10}}$

${i_1}$

${i_10}$

${i_2}$

${i_3}$

${i_4}$

${i_5}$

${i_6}$

${i_7}$

${i_8}$

${i_9}$

${i_n}$

${I_u} \cap {I_v}$

${I_u}$

${I_v}$

${L_{\max }}$

${L_\infty }$

${L_2}$

${L_p}$

${M_{00}} = 1$

${M_{00}} = 2$

${M_{00}}$

${M_{01}} = 1$

${M_{01}} = 2$

${M_{01}}$

${M_{10}} = 1$

${M_{10}} = 4$

${M_{10}}$

${M_{11}} + {M_{01}} + {M_{10}}$

${M_{11}} = 1$

${M_{11}}$

${N_{{I_u} \cap {I_v}}}$

${n_{{t_i}}}$

${N_i}(u)$

${N_u}(i)$

${p_{uk}}$

${Q_k}$

${r_{\max }}$

${r_{\min }}$

${r_{11}}$

${r_{12}}$

${r_{1n}}$

${r_{21}}$

${r_{22}}$

${r_{2n}}$

${r_{i}}$

${r_{m1}}$

${r_{m2}}$

${r_{mn}}$

${r_{new\_\max }}$

${r_{new\_\min }}$

${r_{u,i}}$

${r_{u,j}}$

${r_{ui}} \in R$

${r_{ui}}$

${r_{v,i}}$

${r_i}_{_{\min }}$

${r_u}$

${r_u}_{_{\max }}$

${r_u}_{_{\min }}$

${s_{u,j}}$

${s_{v,i}}$

${t_1}$

${t_2}$

${t_i} \subseteq I$

${t_i}$

${t_n}$

${u_1}$

${u_2}$

${u_3}$

${u_4}$

${u_5}$

${U_i} \cap {U_j}$

${U_i}$

${U_j}$

${U_k}$

${u_m}$

${V^T}$

${V_k}$

${w_{{t_i},{d_j}}}$

${w_{11}}$

${w_{12}}$

${w_{1n}}$

${w_{21}}$

${w_{22}}$

${w_{2n}}$

${w_{i,j}}$

${w_{m1}}$

${w_{m2}}$

${w_{mn}}$

${w_{u,v}}$

${w_i}$

${w_u}$

${z_{u,j}}$

${z_{ui}}$

${z_{v,i}}$

$\bar r$

$\cdots$

$\frac{{(1 - 2.25) \times (0.5 - 1.75) + (3.5 - 2.25) \times (3 - 1.75)}}{{2 - 1}}$

$\frac{{(5 - 4.25) \times (3.5 - 2.75) + (3 - 4.25) \times (2.5 - 2.75)}}{{2 - 1}}$

$\frac{{{{(0.5 - 1.75)}^2} + {{(3 - 1.75)}^2}}}{{2 - 1}}$

$\frac{{{{(0.5 - 2.1666666)}^2} + {{(3 - 2.1666666)}^2} + {{(3 - 2.1666666)}^2}}}{{3 - 1}}$

$\frac{{{{(1 - 2.25)}^2} + {{(3.5 - 2.25)}^2}}}{{2 - 1}}$

$\frac{{{{(3 - 3.3333333)}^2} + {{(5 - 3.3333333)}^2} + {{(0.5 - 3.3333333)}^2} + {{(3.5 - 3.3333333)}^2} + {{(3.5 - 3.3333333)}^2} + {{(4.5 - 3.3333333)}^2}}}{{6 - 1}} = 2.4666666$

$\frac{{{{(3.5 - 2.75)}^2} + {{(2.5 - 2.75)}^2}}}{{2 - 1}}$

$\frac{{{{(5 - 4.25)}^2} + {{(3 - 4.25)}^2}}}{{2 - 1}}$

$\frac{{\left| I \right|}}{{\left| {{I_u} \cap {I_v}} \right|}}$

$\frac{{\left| U \right|}}{{\left| {{U_i} \cap {U_j}} \right|}}$

$\frac{{20}}{6} = 3.333333\dot 3$

$\frac{{20}}{6} = 3.3333333$

$\frac{{3 - 0.5}}{{3 - 0.5}} = 1$

$\frac{{3 - 0.5}}{{5 - 0.5}} = 0.5555556$

$\frac{{6.5}}{3} = 2.166666\dot 6$

$\frac{{90}}{{30}} = 3$

$\frac{1}{{1 + 0.7071067}} = 0.5857864$

$\frac{1}{{1 + 2.2360679}} = 0.309017$

$\gamma $

$\lambda 1 = 0$

$\lambda 1 = 25$

$\lambda 2 = 0$

$\lambda 2 = 10$

$\lambda 2 = 25$

$\lambda 2$

$\lambda 3 = 0$

$\lambda 3 = 10$

$\lambda 3$

$\left( { - 0.8589557 \times  - 1.1547005} \right) + \left( {0.7027819 \times 0.5773503} \right)$

$\left( { - 1.375 \times  - 1.6666667} \right) + \left( {1.125 \times 0.8333333} \right)$

$\left| {{\rm{ }} \cdot {\rm{ }}} \right|$

$\left| {{U_i}} \right|$

$\left| {1 - 3} \right| + \left| {3 - 2} \right| + \left| {4 - 3} \right| = 2 + 1 + 1$

$\left| D \right|$

$\left| T \right|$

$\left\| {\bf{x}} \right\|$

$\max \left| {R'} \right| < 1$

$\mu $

$\Rightarrow$

$\sigma $

$\sigma (X)$

$\sigma (X,Y)$

$\sqrt { - {{0.375}^2} +  - {{0.875}^2}} $

$\sqrt { - {{0.5}^2} +  - {{1.1666667}^2}} $

$\sqrt { - {{0.8589557}^2} + {{0.7027819}^2}} $

$\sqrt { - {{1.1547005}^2} + {{0.5773503}^2}} $

$\sqrt { - {{1.6666667}^2} + {{0.8333333}^2}} $

$\sqrt {[ - {{1.6666667}^2} + {{0.8333333}^2} + {0^2} + {{0.8333333}^2} + {0^2}} $

$\sqrt {{{(1 - 0.5)}^2} + {{(3.5 - 3)}^2}}  = \sqrt {2.5 + 2.5} $

$\sqrt {{{(1 - 3)}^2} + {{(3 - 2)}^2} + {{(4 - 3)}^2}}  = \sqrt {4 + 1 + 1} $

$\sqrt {{{(5 - 3)}^2} + {{(3.5 - 2.5)}^2}}  = \sqrt {4 + 1} $

$\sqrt {{{\left| {1 - 3} \right|}^2} + {{\left| {3 - 2} \right|}^2} + {{\left| {4 - 3} \right|}^2}}  = \sqrt {4 + 1 + 1} $

$\sqrt {{{\rm{0}}^2}{\rm{ +  - 0}}{\rm{.37}}{{\rm{5}}^2}{\rm{ + 0}}{\rm{.62}}{{\rm{5}}^2}{\rm{ + }}{{\rm{0}}^2}{\rm{ +  - 0}}{\rm{.87}}{{\rm{5}}^2}{\rm{ + 0}}{\rm{.62}}{{\rm{5}}^2}{\rm{ + }}{{\rm{0}}^2}{\rm{ + }}{{\rm{0}}^2}} $

$\sqrt {{{0.5}^2} + {3^2}} $

$\sqrt {{{0.8007411}^2} + {{0.8007411}^2} + {{0.5990107}^2} + {{1.5990107}^2} + {1^2}} $

$\sqrt {{{0.8247105}^2} + {{0.365922}^2} + {{0.4312236}^2}} $

$\sqrt {{{1.0611909}^2} + {{0.1061191}^2}} $

$\sqrt {{{1.375}^2} + {{1.125}^2}} $

$\sqrt {{{1.6666667}^2} + {{1.6666667}^2}} $

$\sqrt {{\rm{ - 0}}{\rm{.333333}}{{\rm{3}}^{\rm{2}}}{\rm{ + 1}}{\rm{.666666}}{{\rm{7}}^{\rm{2}}}{\rm{ + }}{{\rm{0}}^{\rm{2}}}{\rm{ +  - 2}}{\rm{.833333}}{{\rm{3}}^{\rm{2}}}{\rm{ + 0}}{\rm{.166666}}{{\rm{7}}^{\rm{2}}}{\rm{ + }}{{\rm{0}}^{\rm{2}}}{\rm{ + 0}}{\rm{.166666}}{{\rm{7}}^{\rm{2}}}{\rm{ + 1}}{\rm{.166666}}{{\rm{7}}^{\rm{2}}}} $

$\sqrt {{0^2} + {1^2} + {0^2} + {0^2} + {1^2}} $

$\sqrt {{0^2} + {1^2} + {0^2} + {1^2} + {0^2}} $

$\sqrt {{0^2} + {1^2} + {1^2} + {0^2} + {0^2} + {1^2} + {0^2} + {0^2}} $

$\sqrt {{1^2} + {{3.5}^2}} $

$\sqrt {{1^2} + {1^2} + {0^2} + {0^2} + {1^2} + {0^2} + {1^2} + {1^2}} $

$\sqrt {{3^2} + {{2.5}^2}} $

$\sqrt {{5^2} + {{3.5}^2}} $

$\sqrt {0.125} $

$\sqrt {1.125} $

$\sqrt {1.7931034} = 1.3390681$

$\sqrt {2.0833333}  = 1.4433757$

$\sqrt {3.125} $

$\sum $

$0 \le {\mathop{\rm dist}\nolimits} (x,y) \le 1$

$0 \le {\mathop{\rm dist}\nolimits} (x,y)$

$0 \le {\mathop{\rm sim}\nolimits} (x,y) \le 1$

$1 - pearson({{\bf{x}}_a},{{\bf{x}}_b})$

$1$

$5 - 1 = 4$

$a$

$A$

$A{A^T}$

$a+b$

$a=d$

$AS$

$b$

$b+d$

$c$

$c+d$

$D = \{ {d_1},{d_2},{d_3}, \cdots ,{d_m}\} $

$d = \frac{{1 - s}}{s}$

$d = \sqrt {1 - s} $

$d = \sqrt {2(1 - {s^2})} $

$d = 1 - s$

$d$

$D$

$dist({{\bf{x}}_a},{{\bf{x}}_b}) = 1 - sim({{\bf{x}}_a},{{\bf{x}}_b})$

$f$

$f(u,i)$

$I - {I_u}$

$i \ne j$

$I = \{ {i_1},{i_2},{i_3}, \cdots ,{i_m}\} $

$i$

$I$

$if \ {\rm{ }}X{\rm{ }} \ then{\rm{ }} \ Y$

$j$

$k \le \min \{ m,n\} $

$k \times k$

$k = 3$

$k$

$m \times k$

$m \times m$

$m \times n$

$m > n$

$m$

$M$

$n \times k$

$n \times n$

$N = 3$

$n$

$N$

$n=a+b+c+d$

$n-1$

$p \to \infty $

$p = 1$

$p = 2$

$p > 0$

$p > 1$

$p$

$pearson({{\bf{x}}_a},{{\bf{x}}_b})$

$PS$

$R - B$

$R = U \times I\$

$R$

$R'$

$s$

$S$

$SF$

$sim({{\bf{x}}_a},{{\bf{x}}_b}) = \frac{1}{{1 + dist({{\bf{x}}_a},{{\bf{x}}_b})}}$

$T = \{ {t_1},{t_2},{t_3}, \ldots ,{t_n}\} $

$t$

$T$

$U - {U_i}$

$u \ne v$

$U = \{ {u_1},{u_2}, \cdots ,{u_m}\} $

$u$

$U$

$v$

$V$

$w$

$X \cap Y = \emptyset $

$X \Rightarrow Y$

$X \subseteq {t_i}$

$x = y \leftrightarrow {\mathop{\rm dist}\nolimits} (x,y) = 0$

$x = y \to {\mathop{\rm dist}\nolimits} (x,y) = 0$

$x = y \to {\mathop{\rm sim}\nolimits} (x,y) = 1$

$x$

$X$

$Y \subseteq {t_i}$

$y$

$Y$

$z$

$가 변하는 정도를 나타내는 표본 공분산(Covariance), $

$가 변할 때 $

$가 아이템 $

$가 평가한 아이템 집합(사용자 $

$과 $

$는 사용자 $

$는 아이템 $

$는 항목 집합 $

$로 구성됩니다. $

$로 두 벡터의 내적(Dot Product), $

$번째 값, $

$에 대한 평점 기준선은 $

$에 대한 평점 잔차는 원본 평점에 평점 기준선을 뺀 $

$에 매긴 평점 $

$와 $

$은 $

$의 $

$의 아이템 $

$의 아이템 특징 벡터 $

$이 되고, 아이템 기준선과 사용자 기준선의 정규화 매개변수가 $

$이고 사용자 $

$이고, $

$이면 추정된 평점 기준선은 2.4666667으로 사용자 $

$이면 추정된 평점 기준선은 3.0348793으로 사용자 $
