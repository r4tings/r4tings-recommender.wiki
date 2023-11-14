
$${\hat r_{4,3}} = 2.375 + 1.600781 \times \frac{{\left( {0.975441 \times \frac{{3 - 2.1666666}}{{1.4433756}}} \right) + \left( {0.343164 \times \frac{{3.5 - 2.5}}{{1.0801234}}} \right) + \left( {0.1104315 \times \frac{{4.5 - 4.3333333}}{{0.7637626}}} \right)}}{{\left| {0.975441} \right| + \left| {0.343164} \right| + \left| {0.1104315} \right|}} = 3.3887394$$

$${\hat r_{4,3}} = 2.375 + \frac{{\left( {0.975441 \times (3 - 2.1666666)} \right) + \left( {0.343164 \times (3.5 - 2.5)} \right) + \left( {0.1104315 \times (4.5 - 4.3333333)} \right)}}{{\left| {0.975441} \right| + \left| {0.343164} \right| + \left| {0.1104315} \right|}} = 3.1968382$$

$${\hat r_{4,3}} = 3.3333333 + 1.5705625 \times \frac{{\left( {0.8499498 \times \frac{{1 - 2.9285714}}{{1.7660825}}} \right) + \left( {0.2260608 \times \frac{{3.5 - 2.7857142}}{{1.149534}}} \right)}}{{\left| {0.8499498} \right| + \left| {0.2260608} \right|}} = 2.1836195$$

$${\hat r_{4,3}} = 3.3333333 + \frac{{\left( {0.8499498 \times (1 - 2.9285714)} \right) + \left( {0.2260608 \times (3.5 - 2.7857142)} \right)}}{{\left| {0.8499498} \right| + \left| {0.2260608} \right|}} = 1.960004$$

$${\hat r_{4,3}} = \frac{{\left( {0.9936053 \times 3} \right) + \left( {0.9847836 \times 4.5} \right) + \left( {0.8185875 \times 3.5} \right)}}{{\left| {0.9936053} \right| + \left| {0.9847836} \right| + \left| {0.8185875} \right|}} = 3.6744673$$

$${\hat r_{4,3}} = \frac{{\left( {0.996473 \times 4} \right) + \left( {0.9478988 \times 1} \right) + \left( {0.8288487 \times 3.5} \right)}}{{\left| {0.996473} \right| + \left| {0.9478988} \right| + \left| {0.8288487} \right|}} = {\rm{2}}{\rm{.825149}}$$

$${\hat r_{u,i}} = \frac{{\sum\nolimits_{j \in {N_u}(i)} {{w_{i,j}}{r_{u,j}}} }}{{\sum\nolimits_{j \in {N_u}(i)} {\left| {{w_{i,j}}} \right|} }} = \frac{{\sum\nolimits_{j \in {N_u}(i)} {{\mathop{\rm sim}\nolimits} (i,j) \cdot {r_{u,j}}} }}{{\sum\nolimits_{j \in {N_u}(i)} {\left| {{\mathop{\rm sim}\nolimits} (i,j)} \right|} }}$$

$${\hat r_{u,i}} = \frac{{\sum\nolimits_{v \in {N_i}(u)} {{w_{u,v}}{r_{v,i}}} }}{{\sum\nolimits_{v \in {N_i}(u)} {\left| {{w_{u,v}}} \right|} }} = \frac{{\sum\nolimits_{v \in {N_i}(u)} {{\mathop{\rm sim}\nolimits} (u,v) \cdot {r_{v,i}}} }}{{\sum\nolimits_{v \in {N_i}(u)} {\left| {{\mathop{\rm sim}\nolimits} (u,v)} \right|} }}$$

$${\hat r_{u4,i5}} = 3.3333333 + 1.5705625 \times \frac{{0.2260608 \times \frac{{4 - 2.7857142}}{{1.149534}}}}{{\left| {0.2260608} \right|}} = 4.9923635$$

$${\hat r_{u4,i5}} = 3.3333333 + \frac{{0.2260608 \times (4 - 2.7857142)}}{{\left| {0.2260608} \right|}} = 4.547619$$

$${\hat r_{ui}} = {\mu _i} + \frac{{\sum\nolimits_{j \in {N_u}(i)} {{w_{i,j}}{s_{u,j}}} }}{{\sum\nolimits_{j \in {N_u}(i)} {\left| {{w_{i,j}}} \right|} }} = {\mu _i} + \frac{{\sum\nolimits_{j \in {N_u}(i)} {{\mathop{\rm sim}\nolimits} (i,j) \cdot ({r_{u,j}} - {\mu _j})} }}{{\sum\nolimits_{j \in {N_u}(i)} {\left| {{\mathop{\rm sim}\nolimits} (i,j)} \right|} }}$$

$${\hat r_{ui}} = {\mu _i} + {\sigma _i}\frac{{\sum\nolimits_{j \in {N_u}(i)} {{w_{i,j}}{z_{u,j}}} }}{{\sum\nolimits_{j \in {N_u}(i)} {\left| {{w_{i,j}}} \right|} }} = {\mu _i} + {\sigma _i}\frac{{\sum\nolimits_{j \in {N_u}(i)} {{\mathop{\rm sim}\nolimits} (i,j) \cdot (\frac{{{r_{u,j}} - {\mu _j}}}{{{\sigma _j}}})} }}{{\sum\nolimits_{j \in {N_u}(i)} {\left| {{\mathop{\rm sim}\nolimits} (i,j)} \right|} }}$$

$${\hat r_{ui}} = {\mu _u} + \frac{{\sum\nolimits_{v \in {N_i}(u)} {{w_{u,v}}{s_{v,i}}} }}{{\sum\nolimits_{v \in {N_i}(u)} {\left| {{w_{u,v}}} \right|} }} = {\mu _u} + \frac{{\sum\nolimits_{v \in {N_i}(u)} {{\mathop{\rm sim}\nolimits} (u,v) \cdot ({r_{v,i}} - {\mu _v})} }}{{\sum\nolimits_{v \in {N_i}(u)} {\left| {{\mathop{\rm sim}\nolimits} (u,v)} \right|} }}$$

$${\hat r_{ui}} = {\mu _u} + {\sigma _u}\frac{{\sum\nolimits_{v \in {N_i}(u)} {{w_{u,v}}{z_{v,i}}} }}{{\sum\nolimits_{v \in {N_i}(u)} {\left| {{w_{u,v}}} \right|} }} = {\mu _u} + {\sigma _u}\frac{{\sum\nolimits_{v \in {N_i}(u)} {{\mathop{\rm sim}\nolimits} (u,v) \cdot (\frac{{{r_{v,i}} - {\mu _v}}}{{{\sigma _v}}})} }}{{\sum\nolimits_{v \in {N_i}(u)} {\left| {{\mathop{\rm sim}\nolimits} (u,v)} \right|} }}$$

$${\sigma _i}$$

$${\sigma _u}$$

$${s_{u,i}} = {r_{u,i}} - {\mu _i}$$

$${s_{u,i}} = {r_{u,i}} - {\mu _u}$$

$${z_{u,i}} = \frac{{{r_{u,i}} - {\mu _i}}}{{{\sigma _i}}}$$

$${z_{u,i}} = \frac{{{r_{u,i}} - {\mu _u}}}{{{\sigma _u}}}$$

$, $

$N = 3$

$N$

$i \ne j$

$i$

$j$

$k = 3$

$k$

$u \ne v$

$u$

$v$

${I_u}$

${N_i}(u)$

${N_u}(i)$

${U_i}$

${\mu _i}$

${\mu _j}$

${\mu _u}$

${\mu _v}$

${\sigma _i}$

${\sigma _j}$

${\sigma _u}$

${\sigma _v}$

${i_10}$

${i_1}$

${i_2}$

${i_3}$

${i_4}$

${i_5}$

${i_6}$

${i_7}$

${i_8}$

${i_9}$

${i_{10}}$

${r_{u,i}}$

${r_{u,j}}$

${r_{v,i}}$

${s_{u,j}}$

${s_{v,i}}$

${u_1}$

${u_2}$

${u_3}$

${u_4}$

${u_5}$

${w_{i,j}}$

${w_{u,v}}$

${z_{u,j}}$

${z_{v,i}}$
