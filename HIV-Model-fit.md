```r
library(hivModelling)
library(hivEstimatesAccuracy2)

# STEP 1 - Load case-based dataset -----------------------------------------------------------------

appMgr <- AppManager$new()
appMgr$ReadCaseBasedData('D:/VirtualBox_Shared/dummy_miss1.zip')
appMgr$PreProcessCaseBasedData()
appMgr$ApplyOriginGrouping('REPCOUNTRY + UNK + OTHER')

# STEP 2 - Scenario 1: Use non-adjusted case-based data --------------------------------------------

caseBasedData <- appMgr$PreProcessedCaseBasedData$Table

# STEP 2 - Scenario 2: Use adjusted case-based data ------------------------------------------------

adjustmentSpecs <- GetAdjustmentSpecs(c(
  'Multiple Imputation using Chained Equations - MICE'
))
appMgr$AdjustCaseBasedData(miCount = 2, adjustmentSpecs)

caseBasedData <- appMgr$AdjustedCaseBasedData$`1. Multiple Imputation using Chained Equations - MICE`$Table[Imputation == 1]

# STEP 3 - Run fit ---------------------------------------------------------------------------------

aggregatedData <- PrepareDataSetsForModel(
  caseBasedData,
  strata = 'Transmission'
)

context <- GetRunContext(
  data = aggregatedData,
  settings = list(),
  parameters = list()
)

# Select a specific transmission category...
data <- GetPopulationData(context, populationSet = 'MSM')
# ... or select all
data <- GetPopulationData(context)

results <- PerformMainFit(context, data)

plots <- CreateOutputPlots(results)
```