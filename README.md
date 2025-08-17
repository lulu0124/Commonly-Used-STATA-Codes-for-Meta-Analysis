# Commonly-Used-STATA-Codes-for-Meta-Analysis
Commonly Used STATA Codes for Meta-Analysis

# Random Effects Model, Continuous Variables, Meta-analysis Including Subgroups
metan n1 mean1 sd1 n2 mean2 sd2, label(namevar=author, yearvar=year) by(sample) random cohen 
# Publication Bias: Begg's and Egger's Tests
metabias6 _ES _seES
metabias _ES _seES, egger graph
metafunnel _ES _seES
# Meta-regression
metareg _ES sample, wsse(_seES) bsest(reml)
