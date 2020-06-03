# Script

```r
library(hivModelling)
library(hivEstimatesAccuracy2)

# Define count of MI data sets
M <- 2

# Define count of bootstrap data sets
B <- 5

# STEP 1 - Load case-based dataset -----------------------------------------------------------------

appMgr <- AppManager$new()
appMgr$ReadCaseBasedData('D:/VirtualBox_Shared/dummy_miss1.zip')
appMgr$PreProcessCaseBasedData()
appMgr$ApplyOriginGrouping('REPCOUNTRY + UNK + OTHER')

# STEP 2 - Perform MI as usual to obtain M pseudo-complete datasets --------------------------------

adjustmentSpecs <- GetAdjustmentSpecs(c(
  'Multiple Imputation using Chained Equations - MICE'
))
appMgr$AdjustCaseBasedData(adjustmentSpecs, miCount = M)

# STEP 3 - Fit the model to M pseudo-complete datasets get the estimates ---------------------------

appMgr$FitHIVModelToAdjustedData(settings = list(Verbose = FALSE))

# STEP 4 - Generate B bootstrapped case-based datasets for each pseudo-complete datasets -----------

appMgr$GenerateBoostrapCaseBasedDataSets(bsCount = B)

# STEP 5 - Fit the model to M x B bootstrapped case-based datasets ---------------------------------

appMgr$FitHIVModelToBootstrapData()

# STEP 6 - Calculate statistics for every output column --------------------------------------------

appMgr$ComputeHIVBootstrapStatistics()

# STEP 7 - Explore ---------------------------------------------------------------------------------

# Extract betas and plot scatter plots pair-wise
betas <- t(sapply(appMgr$GetFlatHIVBootstrapResults('Param'), '[[', 'Beta'))
colnames(betas) <- sprintf('Beta%d', seq_len(ncol(betas)))
pairs(betas)

# Extract thetas and plot scatter plots pair-wise
thetas <- t(sapply(appMgr$GetFlatHIVBootstrapResults('Param'), '[[', 'Theta'))
colnames(thetas) <- sprintf('Theta%d', seq_len(ncol(thetas)))
pairs(thetas)

# Check statistics (quantiles, means)
appMgr$HIVBootstrapStatistics$Beta
appMgr$HIVBootstrapStatistics$Theta
appMgr$HIVBootstrapStatistics$MainOutputs$N_HIV_Obs_M
```

# Results

## Beta

### Scatter plots

![](http://nextpagesoft.net/hiv-estimates-accuracy/betas.png)

### Statistics

```r
> appMgr$HIVBootstrapStatistics$Beta
$Beta1
       2.5%         50%       97.5%        Mean 
-0.03053895 -0.02542638 -0.01847173 -0.02487343 

$Beta2
     2.5%       50%     97.5%      Mean 
0.2016746 0.2152728 0.2590743 0.2201170 

$Beta3
      2.5%        50%      97.5%       Mean 
0.02878103 0.07686893 0.09802870 0.07147900 

$Beta4
     2.5%       50%     97.5%      Mean 
0.1062911 0.1296373 0.1663905 0.1334033 
```

## Theta

### Scatter plots

![](http://nextpagesoft.net/hiv-estimates-accuracy/thetas.png)

### Statistics

```r
> appMgr$HIVBootstrapStatistics$Theta
$Theta1
 2.5%   50% 97.5%  Mean 
    0     0     0     0 

$Theta2
      2.5%        50%      97.5%       Mean 
  15.64139  812.98228 1778.34502  722.56003 

$Theta3
     2.5%       50%     97.5%      Mean 
 963.5728 1306.4078 2291.4940 1384.6834 

$Theta4
     2.5%       50%     97.5%      Mean 
-734.6230 -510.7833 -445.4302 -536.2933 

$Theta5
    2.5%      50%    97.5%     Mean 
778.9435 830.6931 961.2690 846.4308 

$Theta6
    2.5%      50%    97.5%     Mean 
159.4192 208.6250 269.1591 214.3332 

$Theta7
     2.5%       50%     97.5%      Mean 
 79.71533 104.32552 134.59786 107.17763 

$Theta8
 2.5%   50% 97.5%  Mean 
    0     0     0     0 
```

## Main outputs

```r
> appMgr$HIVBootstrapStatistics$MainOutputs$N_HIV_Obs_M
              2.5%          50%        97.5%         Mean
 [1,] 3.222465e-02    0.3421499    0.7304825    0.3082005
 [2,] 7.605954e-01    4.3451973    9.0108109    3.9751219
 [3,] 3.835299e+00   15.5523410   31.1787223   14.4743910
 [4,] 1.114066e+01   35.3200732   68.3256377   33.4448651
 [5,] 2.056462e-01    1.6074763   37.1320983   11.8271219
 [6,] 6.075988e+00   15.3660441   74.5051983   29.4988714
 [7,] 1.721940e+01   38.2973744  122.6116985   55.1637572
 [8,] 3.481639e+01   68.4545837  178.0591964   88.2118772
 [9,] 5.890332e+01  104.1695274  236.8462249  127.2567330
[10,] 8.877547e+01  147.1992201  294.9741945  170.1961474
[11,] 1.226668e+02  196.1062610  348.8995421  214.4302453
[12,] 1.094941e+03 1378.4365532 2146.3002929 1532.6976891
[13,] 9.364286e+02 1137.7762025 1743.1706020 1264.0498056
[14,] 7.775601e+02  928.2653815 1380.1814261 1018.3664812
[15,] 6.268988e+02  743.6843854 1062.1739732  801.1596159
[16,] 4.920023e+02  584.2553772  796.5872918  618.6460291
[17,] 3.847841e+02  457.0744043  590.0772156  476.0686025
[18,] 3.108803e+02  365.6735161  444.1926695  375.2089707
[19,] 2.697508e+02  309.9887269  355.9787094  314.4214432
[20,] 3.282984e+02  350.3361128  384.2078710  353.9944465
[21,] 3.301458e+02  340.3696858  363.5338888  343.7138862
[22,] 3.474986e+02  362.6028275  376.7592127  362.9275411
[23,] 3.779778e+02  398.0746096  406.8818660  396.5954202
[24,] 4.093517e+02  433.7895699  448.8059787  431.5398832
[25,] 4.348190e+02  460.0806383  481.9680055  458.7143432
[26,] 4.493513e+02  472.6502636  498.7464350  473.0939816
[27,] 4.508247e+02  471.1808851  497.2625781  472.7756954
[28,] 5.682953e+02  625.4408481  652.3527544  616.8485596
[29,] 4.898206e+02  528.4546454  540.3608016  521.9110898
[30,] 4.188525e+02  440.9771144  461.4692821  439.8698747
[31,] 3.551646e+02  363.2537785  394.1689130  368.8232647
[32,] 2.912277e+02  306.2144815  335.7443064  307.3900468
[33,] 2.328144e+02  253.8952970  283.3040475  253.9373397
[34,] 1.834693e+02  206.7451395  234.9946859  206.6385784
[35,] 1.411441e+02  162.8000397  188.8877682  163.5483393
[36,] 1.036442e+02  122.5195790  143.0128352  122.6505185
> 
```