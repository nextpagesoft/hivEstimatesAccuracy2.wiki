# Introduction

Migration modelling is implemented in a form of 3 functions:
1. [GetMigrantParams](https://github.com/nextpagesoft/hivEstimatesAccuracy2/blob/migrant/Server/R/GetMigrantParams.R) - returns all parameters for migrant modelling in a form of a list. No input arguments needed. All parameters are embedded in the package.
2. [PrepareMigrantData](https://github.com/nextpagesoft/hivEstimatesAccuracy2/blob/migrant/Server/R/PrepareMigrantData.R) - takes case-based data as input and returns a list of two data tables, AIDS and CD4VL. Supports input data before and after adjustments.
3. [PredictInf](https://github.com/nextpagesoft/hivEstimatesAccuracy2/blob/migrant/Server/R/PredictInf.R) - takes parameters returned by GetMigrantParams and case-based data prepared by PrepareMigrantData as an input. Determines probability of migration per key Imputation, RecordId.

This is a script snippet implementing all the steps:
```r
params <- GetMigrantParams()

# Load data from file
> inputData <- ReadDataFile([case-based data file after attribute mapping])
# or get it from the application manager
> inputData <- appMgr$CaseMgr$Data

> migrantData <- PrepareMigrantData(inputData)

> result <- PredictInf(migrantData, params)
-- Processing AIDS data -----------------------------------------------------------------------------
i Start time: 2021-06-17 20:52:44
v  100.00% (1/1) - 12ms        
i End time: 2021-06-17 20:52:44

-- Processing CD4VL data ----------------------------------------------------------------------------
i Start time: 2021-06-17 20:52:44
v  100.00% (30/30) - 4s
i End time: 2021-06-17 20:52:49
```

# HIV Platform tool

The migration module is implemented in the HIV Platform tool with web-based user interface. Open the tool and go to tab "Migration" (url: [https://shinyapps.ecdc.europa.eu/shiny/hivPlatform-migrant/](https://shinyapps.ecdc.europa.eu/shiny/hivPlatform-migrant/)).

# Details
This section describes variables appearing in the script.

## params

It is a list of covariates for the migration models.

```r
> params
$bFE
                                           consc                                         Cobstime                                  I(Male * consc)    
                                   26.9347971679                                    -0.5097751104                                    -1.0178374743    
                               I(Europe * consc)                                  I(Asia * consc)                               I(Unknown * consc)    
                                    1.9070948499                                     0.5429707927                                     1.5933520559    
                                  I(IDU * consc)                                   I(MSW * consc)                            I(expo_Other * consc)    
                                    0.5447758432                                    -0.4596731625                                    -0.6608509685    
                         I(age_seroSpl1 * consc)                          I(age_seroSpl2 * consc)                          I(age_seroSpl3 * consc)    
                                   -0.0318768782                                    -0.0198405111                                    -0.0487014606    
                         I(age_seroSpl4 * consc) lspline(I(calendar * consc), knots = c(16, 22))1 lspline(I(calendar * consc), knots = c(16, 22))2    
                                   -0.0292492418                                    -0.1625691953                                    -0.1065445352    
lspline(I(calendar * consc), knots = c(16, 22))3                               I(Male * Cobstime)                             I(Europe * Cobstime)    
                                    0.0199590852                                     0.1309924373                                    -0.3371089569    
                              I(Asia * Cobstime)                            I(Unknown * Cobstime)                                I(IDU * Cobstime)    
                                   -0.2131244050                                    -0.6051718577                                    -0.1840144553    
                               I(MSW * Cobstime)                         I(expo_Other * Cobstime)                       I(age_seroSpl1 * Cobstime)    
                                    0.0381350201                                     0.1309490415                                    -0.0178450023    
                      I(age_seroSpl2 * Cobstime)                       I(age_seroSpl3 * Cobstime)                       I(age_seroSpl4 * Cobstime)    
                                   -0.0160249399                                    -0.0054309850                                    -0.0078644156    
                                           consr                                         Robstime                                  I(Male * consr)    
                                    3.3277039299                                     0.0412550895                                     0.3340036340 
                               I(Europe * consr)                                  I(Asia * consr)                               I(Unknown * consr)    
                                   -0.0603033884                                    -0.0939861133                                    -0.0663532963    
                                  I(IDU * consr)                                   I(MSW * consr)                            I(expo_Other * consr)    
                                   -0.0025488230                                    -0.1072010012                                    -0.1460899405    
                         I(age_seroSpl1 * consr)                          I(age_seroSpl2 * consr)                          I(age_seroSpl3 * consr)    
                                    0.0018806405                                     0.0037837039                                     0.0071524007    
                         I(age_seroSpl4 * consr)                                     RlogObstime2 lspline(I(calendar * consr), knots = c(16, 22))1    
                                    0.0064707546                                    -0.1641121425                                     0.0275064014    
lspline(I(calendar * consr), knots = c(16, 22))2 lspline(I(calendar * consr), knots = c(16, 22))3                               I(Male * Robstime)    
                                    0.0173126340                                     0.0051620155                                    -0.0213043743    
                            I(Europe * Robstime)                               I(Asia * Robstime)                            I(Unknown * Robstime)    
                                    0.0423805068                                     0.0503682639                                     0.1084231628    
                               I(IDU * Robstime)                                I(MSW * Robstime)                         I(expo_Other * Robstime)    
                                    0.0337769832                                     0.0109967165                                     0.0006507574    
                      I(age_seroSpl1 * Robstime)                       I(age_seroSpl2 * Robstime)                       I(age_seroSpl3 * Robstime)    
                                    0.0028969652                                     0.0012535165                                     0.0017906020    
                      I(age_seroSpl4 * Robstime)                           I(Male * RlogObstime2)                         I(Europe * RlogObstime2)    
                                   -0.0007862330                                    -0.0089612313                                    -0.0062619433    
                          I(Asia * RlogObstime2)                        I(Unknown * RlogObstime2)                            I(IDU * RlogObstime2)    
                                   -0.0022000832                                    -0.0878615476                                    -0.1667962624    
                           I(MSW * RlogObstime2)                     I(expo_Other * RlogObstime2)                   I(age_seroSpl1 * RlogObstime2)    
                                   -0.0152158765                                    -0.0470222553                                    -0.0028455537    
                  I(age_seroSpl2 * RlogObstime2)                   I(age_seroSpl3 * RlogObstime2)                   I(age_seroSpl4 * RlogObstime2)    
                                    0.0006864265                                    -0.0035163900                                    -0.0002365724    

$bFECD4
                                           consc                                         Cobstime                                  I(Male * consc)    
                                    26.934797168                                     -0.509775110                                     -1.017837474    
                               I(Europe * consc)                                  I(Asia * consc)                               I(Unknown * consc)    
                                     1.907094850                                      0.542970793                                      1.593352056    
                                  I(IDU * consc)                                   I(MSW * consc)                            I(expo_Other * consc)    
                                     0.544775843                                     -0.459673163                                     -0.660850969    
                         I(age_seroSpl1 * consc)                          I(age_seroSpl2 * consc)                          I(age_seroSpl3 * consc)    
                                    -0.031876878                                     -0.019840511                                     -0.048701461    
                         I(age_seroSpl4 * consc) lspline(I(calendar * consc), knots = c(16, 22))1 lspline(I(calendar * consc), knots = c(16, 22))2    
                                    -0.029249242                                     -0.162569195                                     -0.106544535    
lspline(I(calendar * consc), knots = c(16, 22))3                               I(Male * Cobstime)                             I(Europe * Cobstime)    
                                     0.019959085                                      0.130992437                                     -0.337108957    
                              I(Asia * Cobstime)                            I(Unknown * Cobstime)                                I(IDU * Cobstime)    
                                    -0.213124405                                     -0.605171858                                     -0.184014455    
                               I(MSW * Cobstime)                         I(expo_Other * Cobstime)                       I(age_seroSpl1 * Cobstime)    
                                     0.038135020                                      0.130949041                                     -0.017845002    
                      I(age_seroSpl2 * Cobstime)                       I(age_seroSpl3 * Cobstime)                       I(age_seroSpl4 * Cobstime)    
                                    -0.016024940                                     -0.005430985                                     -0.007864416    

$bFEVL
                                           consr                                         Robstime                                  I(Male * consr)    
                                    3.3277039299                                     0.0412550895                                     0.3340036340    
                               I(Europe * consr)                                  I(Asia * consr)                               I(Unknown * consr)    
                                   -0.0603033884                                    -0.0939861133                                    -0.0663532963    
                                  I(IDU * consr)                                   I(MSW * consr)                            I(expo_Other * consr)    
                                   -0.0025488230                                    -0.1072010012                                    -0.1460899405    
                         I(age_seroSpl1 * consr)                          I(age_seroSpl2 * consr)                          I(age_seroSpl3 * consr)    
                                    0.0018806405                                     0.0037837039                                     0.0071524007    
                         I(age_seroSpl4 * consr)                                     RlogObstime2 lspline(I(calendar * consr), knots = c(16, 22))1    
                                    0.0064707546                                    -0.1641121425                                     0.0275064014    
lspline(I(calendar * consr), knots = c(16, 22))2 lspline(I(calendar * consr), knots = c(16, 22))3                               I(Male * Robstime)    
                                    0.0173126340                                     0.0051620155                                    -0.0213043743    
                            I(Europe * Robstime)                               I(Asia * Robstime)                            I(Unknown * Robstime)    
                                    0.0423805068                                     0.0503682639                                     0.1084231628    
                               I(IDU * Robstime)                                I(MSW * Robstime)                         I(expo_Other * Robstime)    
                                    0.0337769832                                     0.0109967165                                     0.0006507574    
                      I(age_seroSpl1 * Robstime)                       I(age_seroSpl2 * Robstime)                       I(age_seroSpl3 * Robstime)    
                                    0.0028969652                                     0.0012535165                                     0.0017906020    
                      I(age_seroSpl4 * Robstime)                           I(Male * RlogObstime2)                         I(Europe * RlogObstime2)    
                                   -0.0007862330                                    -0.0089612313                                    -0.0062619433    
                          I(Asia * RlogObstime2)                        I(Unknown * RlogObstime2)                            I(IDU * RlogObstime2)    
                                   -0.0022000832                                    -0.0878615476                                    -0.1667962624    
                           I(MSW * RlogObstime2)                     I(expo_Other * RlogObstime2)                   I(age_seroSpl1 * RlogObstime2)    
                                   -0.0152158765                                    -0.0470222553                                    -0.0028455537    
                  I(age_seroSpl2 * RlogObstime2)                   I(age_seroSpl3 * RlogObstime2)                   I(age_seroSpl4 * RlogObstime2)    
                                    0.0006864265                                    -0.0035163900                                    -0.0002365724    

$varCovRE
                  consc   Cobstime      consr    Robstime RlogObstime2
consc        27.3579429 -2.0842754 -1.7237024  0.24253340   0.24716683
Cobstime     -2.0842754  1.4149239 -0.1271617 -0.10546269  -0.13564539
consr        -1.7237024 -0.1271617  0.8577353 -0.13397195   0.15558113
Robstime      0.2425334 -0.1054627 -0.1339720  0.06061840  -0.05125895
RlogObstime2  0.2471668 -0.1356454  0.1555811 -0.05125895   0.17518935

$varCovRECD4
             consc  Cobstime
consc    27.357943 -2.084275
Cobstime -2.084275  1.414924

$varCovREVL
                  consr    Robstime RlogObstime2
consr         0.8577353 -0.13397195   0.15558113
Robstime     -0.1339720  0.06061840  -0.05125895
RlogObstime2  0.1555811 -0.05125895   0.17518935

$sigma2
sigma2CD4  sigma2VL
6.6053501 0.2699966

$sigma2CD4
sigma2CD4
  6.60535

$sigma2VL
 sigma2VL
0.2699966

$betaAIDS
            (Intercept) I(gender == "Male")TRUE                age_sero
            -5.76556091              0.37066449              0.02765685

$kappa
[1] 1.86753
```

## inputData

It is case-based data formatted according to the requirements of the HIV Platform tool, ie. after attributes mapping. The primary key in this data is Imputation and RecordId.

```r
> head(inputData, 3)
   Imputation RecordId ReportingCountry Gender FirstCD4Count LatestCD4Count LatestVLCount AcuteInfection  Art HIVStatus CountryOfBirth
1:          0     9948               BE      M            NA             NA            NA           <NA> <NA>      <NA>           <NA>
2:          0     2910               BE      M            NA             NA            NA           <NA> <NA>      <NA>             BE
3:          0      119               BE      M            NA             NA            NA           <NA> <NA>      <NA>           <NA>
   CountryOfNationality RegionOfOrigin PlaceOfNotification PlaceOfResidence DateOfNotification DateOfHIVDiagnosis DateOfAIDSDiagnosis
1:                 <NA>           <NA>                <NA>             <NA>         1997-12-15         1997-12-15                <NA>
2:                 <NA>     REPCOUNTRY                <NA>             <NA>         1988-01-04         1988-01-04                <NA>
3:                 <NA>         EUROPE                <NA>             <NA>         1985-07-15         1985-07-15                <NA>
   DateOfFirstCD4Count DateOfLatestCD4Count DateOfLatestVLCount DateOfDeath DateOfArrival DateOfArt RegionOfBirth RegionOfNationality
1:                <NA>                 <NA>                <NA>        <NA>          <NA>      <NA>          <NA>                <NA>
2:                <NA>                 <NA>                <NA>        <NA>          <NA>      <NA>    REPCOUNTRY                <NA>
3:                <NA>                 <NA>                <NA>        <NA>          <NA>      <NA>          <NA>                <NA>
   FullRegionOfOrigin     GroupOfOrigin YearOfHIVDiagnosis    AIDS NotificationTime DiagnosisTime MinNotificationTime MaxNotificationTime VarX        
1:               <NA>              <NA>               1997 AIDS-No         1997.875      1997.875            1985.125            2017.875    0        
2:         REPCOUNTRY Reporting Country               1988 AIDS-No         1988.125      1988.125            1985.125            2017.875    0        
3:             EUROPE     Other Country               1985 AIDS-No         1985.625      1985.625            1985.125            2017.875    0        
   TweakedVarX MaxPossibleDelay TweakedMaxPossibleDelay Age SqCD4 Transmission GroupedRegionOfOrigin
1:        0.01               80                      80  37    NA         <NA>                  <NA>
2:        0.01              119                     119  31    NA          MSM            REPCOUNTRY
3:        0.01              129                     129  33    NA         <NA>                EUROPE
```

## migrantData

A list of two data tables, one for cases having enough information to model migration with CD4/VL models, and one for case-based data where modelling is based on AIDS data. The primary key is UniqueId. However, a combination of Imputation, RecordId, Ord is also unique. 

Only details used in the models are kept in these tables to carry as little data as possible.

```r
> migrantData
$CD4VL
    UniqueId Indi DateOfExam      YVar Imputation RecordId Gender Transmission Age DateOfArrival FullRegionOfOrigin DateOfHIVDiagnosis
 1:        1  CD4 2016-03-09 13.856406          0    29465      M          MSM  33    2014-07-02             SUBAFR         2016-03-09
 2:        2  CD4 2011-03-16 20.928450          0    24003      M          MSM  38    2011-07-02             EUROPE         2011-03-16
 3:        3  CD4 2016-08-09 26.720778          0    29477      M          MSM  30    2012-07-02             SUBAFR         2016-08-09
    UniqueId Indi DateOfExam      YVar Imputation RecordId Gender Transmission Age DateOfArrival FullRegionOfOrigin DateOfHIVDiagnosis
    AcuteInfection FirstCD4Count LatestCD4Count DateOfFirstCD4Count DateOfLatestCD4Count LatestVLCount DateOfLatestVLCount DateOfArt
 1:           <NA>           192             NA          2016-03-09                 <NA>            NA                <NA>      <NA>
 2:           <NA>           438             NA          2011-03-16                 <NA>            NA                <NA>      <NA>
 3:           <NA>           714             NA          2016-08-09                 <NA>            NA                <NA>      <NA>
    AcuteInfection FirstCD4Count LatestCD4Count DateOfFirstCD4Count DateOfLatestCD4Count LatestVLCount DateOfLatestVLCount DateOfArt
    DateOfAIDSDiagnosis AtRiskDate         U Ord Mode GroupedRegion  Calendar         Mig KnownPrePost DTime Consc Consr     Only CobsTime RobsTime   
 1:                <NA> 1993-03-09 23.000000   1  MSM        Africa 36.186174  1.68651608      Unknown     0     1     0 CD4 only        0        0   
 2:                <NA> 1983-03-16 28.000000   1  MSM        Europe 31.203285 -0.29568789          Pre     0     1     0 CD4 only        0        0   
 3:                <NA> 1996-08-09 20.000000   1  MSM        Africa 36.605065  4.10403833      Unknown     0     1     0 CD4 only        0        0   
    DateOfAIDSDiagnosis AtRiskDate         U Ord Mode GroupedRegion  Calendar         Mig KnownPrePost DTime Consc Consr     Only CobsTime RobsTime   
    RLogObsTime2
 1:            0
 2:            0
 3:            0
    RLogObsTime2

$AIDS
   Imputation RecordId Gender Transmission Age DateOfArrival FullRegionOfOrigin DateOfHIVDiagnosis AcuteInfection FirstCD4Count LatestCD4Count        
1:          0    23591      F       HETERO  42    2000-07-02             SUBAFR         2011-09-19           <NA>           111             NA        
   DateOfFirstCD4Count DateOfLatestCD4Count LatestVLCount DateOfLatestVLCount DateOfArt DateOfAIDSDiagnosis AtRiskDate        U UniqueId Ord Mode     
1:          2011-09-19                 <NA>            NA                <NA>      <NA>          2002-07-15 1980-01-01 31.71526       16   1  MSW     
   GroupedRegion Calendar      Mig KnownPrePost DTime
1:        Africa 31.71526 11.21424      Unknown     0
```

## result

Is a data table with three columns: Imputation, RecordId, ProbPre. The first two columns allow uniquely identify a record in input data. The last contains probability of migration before HIV diagnosis.

```r
> head(result, 3)
   Imputation RecordId   ProbPre
1:          0    15814 0.1663890
2:          0    12344 0.9421359
3:          0    22348 0.9793698
```

The result is merged with the input data by Imputation and RecordId.

```r
> inputData[result, ProbPre := i.ProbPre, on = .(Imputation, RecordId)]
> head(inputData, 3)
   Imputation RecordId ReportingCountry Gender FirstCD4Count LatestCD4Count LatestVLCount AcuteInfection  Art HIVStatus CountryOfBirth
1:          0     9948               BE      M            NA             NA            NA           <NA> <NA>      <NA>           <NA>
2:          0     2910               BE      M            NA             NA            NA           <NA> <NA>      <NA>             BE
3:          0      119               BE      M            NA             NA            NA           <NA> <NA>      <NA>           <NA>
   CountryOfNationality RegionOfOrigin PlaceOfNotification PlaceOfResidence DateOfNotification DateOfHIVDiagnosis DateOfAIDSDiagnosis
1:                 <NA>           <NA>                <NA>             <NA>         1997-12-15         1997-12-15                <NA>
2:                 <NA>     REPCOUNTRY                <NA>             <NA>         1988-01-04         1988-01-04                <NA>
3:                 <NA>         EUROPE                <NA>             <NA>         1985-07-15         1985-07-15                <NA>
   DateOfFirstCD4Count DateOfLatestCD4Count DateOfLatestVLCount DateOfDeath DateOfArrival DateOfArt RegionOfBirth RegionOfNationality
1:                <NA>                 <NA>                <NA>        <NA>          <NA>      <NA>          <NA>                <NA>
2:                <NA>                 <NA>                <NA>        <NA>          <NA>      <NA>    REPCOUNTRY                <NA>
3:                <NA>                 <NA>                <NA>        <NA>          <NA>      <NA>          <NA>                <NA>
   FullRegionOfOrigin     GroupOfOrigin YearOfHIVDiagnosis    AIDS NotificationTime DiagnosisTime MinNotificationTime MaxNotificationTime VarX        
1:               <NA>              <NA>               1997 AIDS-No         1997.875      1997.875            1985.125            2017.875    0        
2:         REPCOUNTRY Reporting Country               1988 AIDS-No         1988.125      1988.125            1985.125            2017.875    0        
3:             EUROPE     Other Country               1985 AIDS-No         1985.625      1985.625            1985.125            2017.875    0        
   TweakedVarX MaxPossibleDelay TweakedMaxPossibleDelay Age SqCD4 Transmission GroupedRegionOfOrigin   ProbPre
1:        0.01               80                      80  37    NA         <NA>                  <NA> 0.5349823
2:        0.01              119                     119  31    NA          MSM            REPCOUNTRY 0.1093434
3:        0.01              129                     129  33    NA         <NA>                EUROPE 0.2863034
```

# Testing

The same data has been modelled in an original code delivered by Nikos Pantazis and the code implemented in the HIV Platform tool:
```r
> # Migration
  params <- GetMigrantParams()
> # Reconciliations
  reconAIDS <- data.table::setDT(haven::read_dta('D:/VirtualBox_Shared/Migrant_test/baseAIDS.dta'))  
  reconCD4VL <- data.table::setDT(haven::read_dta('D:/VirtualBox_Shared/Migrant_test/baseCD4VL.dta') 
  )
> baseAIDS <- reconAIDS[, 1:18]
> isLabelled <- sapply(baseAIDS, haven::is.labelled)
> colNames <- names(isLabelled[isLabelled])
> baseAIDS[, (colNames) := lapply(.SD, haven::as_factor), .SDcols = colNames]
  setnames(
    baseAIDS,
    c(
      'RecordId', 'Gender', 'Mode', 'Age', 'GroupedRegion', 'Calendar', 'Art', 'DateOfArt',
      'DateOfHIVDiagnosis', 'DateOfAIDSDiagnosis', 'DateOfArrival', 'DateOfBirth', 'AtRiskDate',     
      'U', 'Mig', 'KnownPrePost', 'UniqueId', 'DTime'
    )
  )
  currentLevels <- levels(baseAIDS$Gender)
  newLevels <- c('M', 'F')
  levels(baseAIDS$Gender) <- newLevels[match(currentLevels, c('Male', 'Female'))]
  baseAIDS[, Ord := rowid(RecordId)]
  baseAIDS[, Imputation := 0L]
  baseAIDS[, RecordId := as.character(RecordId)]
  baseCD4VL <- reconCD4VL[, 1:27]
  isLabelled <- sapply(baseCD4VL, haven::is.labelled)
  colNames <- names(isLabelled[isLabelled])
  baseCD4VL[, (colNames) := lapply(.SD, haven::as_factor), .SDcols = colNames]

> setnames(
    baseCD4VL,
    c(
      'RecordId', 'DateOfExam', 'YVar', 'Indi', 'Gender', 'Mode', 'Age', 'GroupedRegion',
      'Calendar', 'Art', 'DateOfArt', 'DateOfHIVDiagnosis', 'DateOfAIDSDiagnosis', 'DateOfArrival',        
      'DateOfBirth', 'AtRiskDate', 'U', 'Mig', 'KnownPrePost', 'DTime', 'UniqueId', 'Consc', 'Consr'       
  ,
      'CobsTime', 'RobsTime', 'RLogObsTime2', 'Only'
    )
  )

> currentLevels <- levels(baseCD4VL$Gender)
> newLevels <- c('M', 'F')
> levels(baseCD4VL$Gender) <- newLevels[match(currentLevels, c('Male', 'Female'))]
> baseCD4VL[, Ord := rowid(RecordId)]
> baseCD4VL[, Imputation := 0L]
> baseCD4VL[, RecordId := as.character(RecordId)]
> input <- list(
    AIDS = baseAIDS,
    CD4VL = baseCD4VL
  )
> test <- PredictInf(input, params)

-- Processing AIDS data -----------------------------------------------------------------------------
i Start time: 2021-06-17 20:57:05
v  100.00% (188/188) - 378ms
i End time: 2021-06-17 20:57:05

-- Processing CD4VL data ----------------------------------------------------------------------------
i Start time: 2021-06-17 20:57:05
v   12.16% ( 500/4113) - 3m 17.6s
v   24.31% (1000/4113) - 6m 41.8s
v   36.47% (1500/4113) - 9m 56.1s
v   48.63% (2000/4113) - 13m 28s
v   60.78% (2500/4113) - 16m 37.1s
v   72.94% (3000/4113) - 19m 54.9s
v   85.10% (3500/4113) - 23m 11.4s
v   97.25% (4000/4113) - 26m 34.2s
v  100.00% (4113/4113) - 27m 20.9s
i End time: 2021-06-17 21:24:26
> recon <- rbind(
    unique(reconAIDS[, .(Imputation = 0L, RecordId = as.character(PATIENT), ProbPre)]),
    unique(reconCD4VL[, .(Imputation = 0L, RecordId = as.character(PATIENT), ProbPre)])
  )
> compare <- merge(
    recon,
    test,
    by = c('Imputation', 'RecordId'),
    suffix = c('.Recon', '.Test'),
    all = TRUE
  )
> compare[, Diff := ProbPre.Recon - ProbPre.Test]
> compare[abs(Diff) > 1e-7]
Empty data.table (0 rows and 5 cols): Imputation,RecordId,ProbPre.Recon,ProbPre.Test,Diff
```