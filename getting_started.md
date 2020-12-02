# Getting started


download the github repo and place it on your path


# Simple two-factor example

```matlab:Code
load('/Users/mortenarendtrasmussen/Dropbox/Backup/MyDocumentsOnC/MATLAB/mytools/ASCA/data/BeerData.mat')

x = myscale(lgX.data);
D = [lgX.class{1,1}' lgX.class{1,2}'];
```

# MODEL

```matlab:Code
M = [1 0; 0 1]; % additive model
```

# ASCA settings

```matlab:Code
plotit=0;
opt = ASCAcat('options');
opt.nperm = 1000;
opt.showtable = 1;
```

# Compute ASAC model

```matlab:Code
res1= ASCAcat(x,D,M,{'Enzyme','Hops'}, opt);
```


%![/Users/mortenarendtrasmussen/Dropbox/Backup/MyDocumentsOnC/MATLAB/mytools/ASCA_wiki/ASCA.wiki/getting_started_images/figure_0.png
](getting_started_images//Users/mortenarendtrasmussen/Dropbox/Backup/MyDocumentsOnC/MATLAB/mytools/ASCA_wiki/ASCA.wiki/getting_started_images/figure_0.png
)

# Plot the model

```matlab:Code
figure
subplot(2,2,1);
plotASCAscores(res1,1)
subplot(2,2,2);
plotASCAscores(res1,2)
subplot(2,2,3);
plotASCAloads(res1,1,lgX.label{2}) 
subplot(2,2,4);
plotASCAloads(res1,2,lgX.label{2})
```


%![/Users/mortenarendtrasmussen/Dropbox/Backup/MyDocumentsOnC/MATLAB/mytools/ASCA_wiki/ASCA.wiki/getting_started_images/figure_1.eps
](getting_started_images//Users/mortenarendtrasmussen/Dropbox/Backup/MyDocumentsOnC/MATLAB/mytools/ASCA_wiki/ASCA.wiki/getting_started_images/figure_1.eps
)

