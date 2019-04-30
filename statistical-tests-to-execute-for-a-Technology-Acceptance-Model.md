
I start with the only TAM I found on gitHub: https://github.com/pafh/master_thesis


## read data
In the example: 
sd <-read.csv(file="~/Desktop/Full_sample_data.csv",head=TRUE) # survey data file
sd
PEOU <- subset(sd, select = c(1,2,3,4)) 
...

## descriptive statistics
In the example:
PEOUavg <- rowMeans(PEOU)
as.matrix(PEOUavg)


## # Pearson's r correlation / # Kendall's tau  / # Spearman's rho correlation: Rangkorrelationen with a t-test
In the example
cor.test(PEOUavg, IBUIavg, alternative = c("greater"), method=c("pearson"))  
cor.test(PEOUavg, IBUIavg,alternative = c("greater"), method=c("kendall"))  
cor.test(PEOUavg, IBUIavg,alternative = c("greater"), method=c("spearman"))  
Videos: 
to differentiate Pearson and Spearman (in SPSS): https://www.youtube.com/watch?v=j1Rd13WMvu8
to have correlations (in R): https://www.youtube.com/watch?v=bYSWm0lddMI (this guy has more tutorials)  

cor.test - Description: Test for association between paired samples, using one of Pearson's product moment correlation coefficient, Kendall's tau or Spearman's rho.

Signifikanztests: Der t-Test prüft, ob signifikatner Einluss der einzelnen vAriablen Xi auf Y besteht. Die Nullhypothese ist, dass in der Grundgesamtheit kein linearer Zusammenhang zwischen X und y besteht. Der F-Test (R² bez. noch besser adj. R²) prüft, ob das für die Stichporbe berechnete Bestimmteitsmaß mehr als zufällig und allgemein gültig ist. https://www.youtube.com/watch?v=2w5iDM6dxkw

## Multiple Regression: 
In the example:
glmstat <- lm(IBUIavg ~ PEOUavg+PUavg+IEavg+INNOavg+PPCavg) # OLS regression <- warum auch immer OLS genannt?
summary(glmstat) # Regression results
Sie kontrollieren, ob ihre eine unabhängige Variable, die auf die abhängige Variable wirkt auch auf eine weitere unabhängige Variable wirkt. Im Beispiel: erhöhte Blutwerte hängen von wahrgenommener Unterstützung und vom Geschlecht ab. Frauen nehmen mehr Unterstützung wahr als Männer. Die unabhängige Variable Gender beeinflusst die andere unabhängige Variable "wahrgenommene Unterstützung". 
Videos: https://www.youtube.com/watch?v=NnSEST7OlEY

lm <- Description: lm is used to fit linear models. It can be used to carry out regression, single stratum analysis of variance and analysis of covariance (although aov may provide a more convenient interface for these).

Report: adjusted R² - goodness of fit (explained variance); significance level and effect of interaction (pos./ neg.)


## Multicolinearity:
In the example:
library("car") # use car package
vif(glmstat) #test for multicolinearity of IV
vif <- Description: Variance Inflation Factors calculates variance-inflation and generalized variance-inflation factors for linear, generalized linear, and other models.
