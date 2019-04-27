
I start with the only TAM I found on gitHub: https://github.com/pafh/master_thesis


Rangkorrelationen with a t-test: 
## # Pearson's r correlation / # Kendall's tau  / # Spearman's rho correlation
cor.test(PEOUavg, IBUIavg, alternative = c("greater"), method=c("pearson"))  
cor.test(PEOUavg, IBUIavg,alternative = c("greater"), method=c("kendall"))  
cor.test(PEOUavg, IBUIavg,alternative = c("greater"), method=c("spearman"))  
Videos: 
to differentiate Pearson and Spearman (in SPSS): https://www.youtube.com/watch?v=j1Rd13WMvu8
to have correlations (in R): https://www.youtube.com/watch?v=bYSWm0lddMI (this guy has more tutorials)  

cor.test - Description: Test for association between paired samples, using one of Pearson's product moment correlation coefficient, Kendall's tau or Spearman's rho.