# Install

Versions 4.0.x of R are supported only.

```r
install.packages(
  'hivEstimatesAccuracy2', 
  repo = 'http://www.nextpagesoft.net/hivEstimatesAccuracy2/repo/'
)
```

This command installs also the latest version of `hivModelling` package. Example of using that package is also shown in this document.

# hivModelling

## Script

```r
library(data.table)
library(hivModelling)

GetFilePath <- function(fileName) {
  path <- system.file('TestData', package = 'hivModelling')
  filePath <- file.path(path, fileName)
  return(filePath)
}

# RUN ----------------------------------------------------------------------------------------------
context <- GetRunContext(
  settings = list(
    InputDataPath = GetFilePath('Test_1.zip')
  ),
  parameters = list(
    INCIDENCE = list(
      ModelNoKnots = 6
    )
  )
)

data <- GetPopulationData(context)
mainResults <- PerformMainFit(
  context,
  data,
  maxRunTime = as.difftime(Inf, units = 'secs'),
  attemptSimplify = FALSE
)

plots <- CreateOutputPlots(mainResults)

# RECONCILE ----------------------------------------------------------------------------------------
newVer <- mainResults$MainOutputs
newVer[, Version := 'R']
oldVer <- fread(GetFilePath('Test_1_-_Windows_results.csv'))
oldVer[, ':='(
  Version = 'C',
  Timestamp = NULL
)]
setnames(oldVer, old = c('run', 'year'), new = c('Run', 'Year'))

compareDT <- rbind(newVer, oldVer)
keyCols <- c('Version', 'Run', 'Year')
numCols <- setdiff(colnames(compareDT), keyCols)
compareDT <- compareDT[, lapply(.SD, sum), .SDcols = numCols, by = .(Version)]
compareDT <- melt(compareDT, id.vars = 'Version', variable.name = 'Column', value.name = 'Value')
compareDT <- dcast(compareDT, Column ~ Version, value.var = 'Value')
compareDT[, Difference := R - C]
compareDT[, DifferencePerc := Difference / C]
compareDT[, DifferencePercStr := sprintf('%.2f%%', DifferencePerc * 100)]
errors <- compareDT[abs(DifferencePerc) > 1e-3]
if (nrow(errors) > 0) {
  hivModelling:::PrintAlert('Reconciliation failed:', type = 'danger')
  print(errors)
} else {
  hivModelling:::PrintAlert('Reconciliation successful', type = 'success')
}

```

# hivEstimatesAccuracy

## Script

```r
library(hivModelling)
library(hivEstimatesAccuracy2)

# STEP 1 - Load case-based dataset -----------------------------------------------------------------

appMgr <- AppManager$new()
appMgr$ReadCaseBasedData('D:/VirtualBox_Shared/dummy_miss1.zip')
appMgr$PreProcessCaseBasedData()
appMgr$ApplyOriginGrouping('REPCOUNTRY + UNK + OTHER')

# STEP 2 - Perform MI as usual to obtain M pseudo-complete datasets --------------------------------

adjustmentSpecs <- GetAdjustmentSpecs(c(
  'Multiple Imputation using Chained Equations - MICE'
))
appMgr$AdjustCaseBasedData(miCount = 10, adjustmentSpecs)

# STEP 3 - Fit the model to M pseudo-complete datasets get the estimates ---------------------------

appMgr$FitHIVModelToAdjustedData(settings = list(Verbose = FALSE))

# STEP 4 - Fit the model to M x B pseudo-complete bootstrapped datasets get the estimates ----------

appMgr$FitHIVModelToBootstrapData(bsCount = 10, verbose = FALSE)

# STEP 5 - Calculate statistics for every output column --------------------------------------------

appMgr$ComputeHIVBootstrapStatistics()

# STEP 6 - Explore ---------------------------------------------------------------------------------

# All data sets
hist(appMgr$HIVBootstrapStatistics$RunTime)
table(appMgr$HIVBootstrapStatistics$Converged)

# Successful fits only data sets
appMgr$HIVBootstrapStatistics$Beta
pairs(appMgr$HIVBootstrapStatistics$Beta)
appMgr$HIVBootstrapStatistics$BetaStats

appMgr$HIVBootstrapStatistics$Theta
pairs(appMgr$HIVBootstrapStatistics$Theta)
appMgr$HIVBootstrapStatistics$ThetaStats

appMgr$HIVBootstrapStatistics$MainOutputsStats$N_HIV_Obs_M
appMgr$HIVBootstrapStatistics$MainOutputsStats$N_HIVAIDS_M
```

## Results

### Beta

#### Scatter plots

![](http://nextpagesoft.net/hivEstimatesAaccuracy2/betas.png)

#### Statistics

```r
> appMgr$HIVBootstrapStatistics$BetaStats
$Beta1
       2.5%         50%       97.5%        Mean         Std 
-0.03083279 -0.02204527  0.04409137 -0.01744925  0.01835223 

$Beta2
      2.5%        50%      97.5%       Mean        Std 
0.18139246 0.21897683 0.26854815 0.22154808 0.02101294 

$Beta3
       2.5%         50%       97.5%        Mean         Std 
0.005469323 0.065783087 0.099997463 0.061078029 0.027655981 

$Beta4
      2.5%        50%      97.5%       Mean        Std 
0.09084549 0.14598225 0.21126945 0.14586377 0.02907442 
```

### Theta

#### Scatter plots

![](http://nextpagesoft.net/hivEstimatesAccuracy2/thetas.png)

#### Statistics

```r
> appMgr$HIVBootstrapStatistics$ThetaStats
$Theta1
 2.5%   50% 97.5%  Mean   Std 
    0     0     0     0     0 

$Theta2
       2.5%         50%       97.5%        Mean         Std 
   2.567562 1069.226969 2240.863724 1101.956723  824.984682 

$Theta3
     2.5%       50%     97.5%      Mean       Std 
 862.1400 1210.0506 2485.6225 1326.5831  473.0993 

$Theta4
      2.5%        50%      97.5%       Mean        Std 
-757.12665 -501.41539 -428.92264 -521.67937   87.89078 

$Theta5
    2.5%      50%    97.5%     Mean      Std 
737.1333 837.8493 958.2630 842.3571  59.9407 

$Theta6
     2.5%       50%     97.5%      Mean       Std 
 72.24906 204.80451 311.95368 201.79151  54.61915 

$Theta7
     2.5%       50%     97.5%      Mean       Std 
 36.13498 102.40442 155.98129 100.90061  27.30893 

$Theta8
 2.5%   50% 97.5%  Mean   Std 
    0     0     0     0     0 
```

### Main outputs

```r
> appMgr$HIVBootstrapStatistics$MainOutputsStats$N_HIV_Obs_M
             2.5%          50%        97.5%         Mean         Std
1980   0.01858306    0.4444179    0.9230694    0.4607497   0.3357888
1981   0.49613459    5.5672433   11.4325432    5.8068654   4.0967639
1982   2.82561307   19.8681741   39.9395162   20.6052500  13.9955992
1983   8.74265886   44.5274126   88.4532990   46.3847556  30.2637535
1984   0.10609478   20.3972445  301.8116913   49.4965268 141.2679481
1985   6.09082534   47.2173321  418.0748775   82.6299928 185.0514292
1986  16.79395426   81.8966325  535.8185723  123.4542344 224.1295387
1987  33.92222667  125.7753602  646.1326029  169.8176470 255.8458501
1988  57.84779581  170.1845409  741.3901961  219.0715088 278.7283842
1989  86.38949423  215.3173549  815.5563322  268.3217640 292.2710670
1990 118.37751643  258.1713283  864.6363865  314.6867384 296.6209598
1991 981.32466959 1594.9910203 3052.1891673 1742.8255800 856.4713523
1992 837.11138784 1287.6776214 2389.4115488 1404.2979434 609.4406501
1993 683.89140122 1018.1302985 1847.5357585 1109.1488118 426.9178366
1994 571.27831537  801.5545149 1395.9648533  858.3478194 292.9668618
1995 451.18328708  619.0336292 1031.2513204  654.0421987 196.5496256
1996 356.52009439  476.5254764  750.8991255  498.0302540 129.8424369
1997 291.69164134  376.1594490  620.9929022  389.3610448  86.2174480
1998 257.43357615  315.8433709  458.6246914  324.3099840  59.0035395
1999 295.05810139  351.5817743  404.9330456  352.8789167  52.8679272
2000 314.29267285  342.2766727  369.0530941  342.9150986  33.2939768
2001 337.43517298  360.9671215  382.6493860  361.2237773  17.5753068
2002 364.19793652  394.9181269  420.3108532  393.3058934  15.7940953
2003 389.47787711  428.8824313  460.5283543  426.4818212  24.9122744
2004 413.95972102  455.4327550  490.9322165  452.0523559  32.3235250
2005 424.81299250  469.3495310  504.9225864  465.1907396  35.4204310
2006 424.23219192  467.6230868  499.9223588  464.0783325  34.3074594
2007 534.09185233  619.9794864  715.2288885  619.0467654  56.4581468
2008 450.92197577  518.1684376  583.7862937  517.8305542  37.8881594
2009 374.79947989  431.3660841  490.1200028  432.6263758  27.9757382
2010 310.53365789  359.2100973  418.9744249  360.2298420  26.5955142
2011 241.63198651  298.3290661  362.4855790  298.4509895  29.1820699
2012 185.25941725  243.7799974  307.4051950  245.1713378  30.9529510
2013 138.70345460  197.5278646  257.4396234  198.2824479  29.8238239
2014 101.59686443  155.4710133  208.1738706  155.6842896  25.3405623
2015  71.88531976  115.7233032  155.2405302  115.2840001  18.4939234
```