\>0 \>0

Getting started {#getting-started .unnumbered}
===============

download the github repo and place it on your path

\>0

Simple two-factor example {#simple-two-factor-example .unnumbered}
-------------------------

load('/Users/mortenarendtrasmussen/Dropbox/Backup/MyDocumentsOnC/MATLAB/mytools/ASCA/data/BeerData.mat')

x = myscale(lgX.data); D = \[lgX.class1,1' lgX.class1,2'\];

\>0

MODEL {#model .unnumbered}
-----

M = \[1 0; 0 1\];

\>0

ASCA settings {#asca-settings .unnumbered}
-------------

plotit=0; opt = ASCAcat('options'); opt.nperm = 1000; opt.showtable = 1;

\>0

Compute ASAC model {#compute-asac-model .unnumbered}
------------------

res1= ASCAcat(x,D,M,'Enzyme','Hops', opt);

![image](figure_0.png){width="\\ifdim\\linewidth>56.196688409433015em 56.196688409433015em\\else\\linewidth\\fi"}

\>0

Plot the model {#plot-the-model .unnumbered}
--------------

figure subplot(2,2,1); plotASCAscores(res1,1) subplot(2,2,2);
plotASCAscores(res1,2) subplot(2,2,3); plotASCAloads(res1,1,lgX.label2)
subplot(2,2,4); plotASCAloads(res1,2,lgX.label2)

![image](figure_1.eps){width="\\ifdim\\linewidth>56.196688409433015em 56.196688409433015em\\else\\linewidth\\fi"}
