# Introduction

Migration modelling is implemented in a form of 3 functions:
1. [GetMigrantParams](https://github.com/nextpagesoft/hivEstimatesAccuracy2/blob/migrant/Server/R/GetMigrantParams.R) - returns all parameters for migrant modelling in a form of a list. No input arguments needed. All parameters are embedded in the package.
2. [PrepareMigrantData](https://github.com/nextpagesoft/hivEstimatesAccuracy2/blob/migrant/Server/R/PrepareMigrantData.R) - takes case-based data as input and returns a list of two data tables, AIDS and CD4VL. Supports input data before and after adjustments.
3. [PredictInf](https://github.com/nextpagesoft/hivEstimatesAccuracy2/blob/migrant/Server/R/PredictInf.R) - takes parameters returned by GetMigrantParams and case-based data prepared by PrepareMigrantData as an input. Determines probability of migration per key Imputation, RecordId.

This is a script snippet implementing all the steps:
```r
> params <- GetMigrantParams()
> data <- copy(appMgr$CaseMgr$Data)
> input <- hivPlatform::PrepareMigrantData(data)

── Checking data structure validity ──

✔ Data valid

>  output <- hivPlatform::PredictInf(input, params)

── Processing AIDS data ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
ℹ Start time: 2022-05-09 12:40:28
✔  100.00% (8/8) - [29ms]
ℹ End time: 2022-05-09 12:40:28

── Processing CD4VL data ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
ℹ Start time: 2022-05-09 12:40:28
✔   77.22% (1000/1295) - [22.4s]
✔  100.00% (1295/1295) - [29.1s]
ℹ End time: 2022-05-09 12:40:57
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

## data

It is case-based data formatted according to the requirements of the HIV Platform tool, ie. after attributes mapping. The primary key in this data is UniqueId or Imputation and RecordId.

```r
> head(data, 3)
   Imputation RecordId UniqueId FinalData ReportingCountry Gender FirstCD4Count LatestCD4Count LatestVLCount AcuteInfection  Art HIVStatus   
1:          0    17958        1     FALSE               BE      M            NA             NA            NA           <NA> <NA>      <NA>   
2:          0     3554        2     FALSE               BE      F            NA             NA            NA           <NA> <NA>      <NA>   
3:          0    18945        3     FALSE               BE      M            NA             NA            NA           <NA> <NA>      <NA>
   CountryOfBirth CountryOfNationality RegionOfOrigin DateOfNotification DateOfHIVDiagnosis DateOfAIDSDiagnosis DateOfFirstCD4Count
1:             BE                 <NA>     REPCOUNTRY         2006-02-23         2006-02-23          2011-04-24          2006-02-23
2:           <NA>                 <NA>         SUBAFR         1989-06-30         1989-06-30          1991-01-07          1989-06-30
3:           <NA>                 <NA>           <NA>         2007-04-12         2007-04-12          2006-04-15          2007-04-12
   DateOfLatestCD4Count DateOfLatestVLCount DateOfDeath DateOfArrival DateOfArt PlaceOfNotification PlaceOfResidence RegionOfBirth
1:                 <NA>                <NA>        <NA>          <NA>      <NA>                <NA>             <NA>    REPCOUNTRY
2:                 <NA>                <NA>        <NA>    1989-07-02      <NA>                <NA>             <NA>          <NA>
3:                 <NA>                <NA>        <NA>          <NA>      <NA>                <NA>             <NA>          <NA>
   RegionOfNationality FullRegionOfOrigin YearOfHIVDiagnosis     AIDS NotificationTime DiagnosisTime MinNotificationTime
1:                <NA>         REPCOUNTRY               2006  AIDS-No         2006.125      2006.125            1985.125
2:                <NA>             SUBAFR               1989  AIDS-No         1989.375      1989.375            1985.125
3:                <NA>               <NA>               2007 AIDS-Yes         2007.375      2007.375            1985.125
   MaxNotificationTime VarX TweakedVarX MaxPossibleDelay TweakedMaxPossibleDelay Weight CD4Category HIVToAIDSDaysCount
1:            2017.875    0        0.01               47                      47      1  HIV_CD4_NA               1886
2:            2017.875    0        0.01              114                     114      1  HIV_CD4_NA                556
3:            2017.875    0        0.01               42                      42      1  HIV_CD4_NA               -362
   HIVToFirstCD4DaysCount YearOfAIDSDiagnosis YearOfDeath Age SqCD4 Transmission GroupedRegionOfOrigin MigrantRegionOfOrigin
1:                      0                2011          NA  36    NA          MSM            REPCOUNTRY            REPCOUNTRY
2:                      0                1991          NA  23    NA       HETERO    SUB-SAHARAN AFRICA                AFRICA
3:                      0                2006          NA  36    NA         <NA>                  <NA>                  <NA>
```

## input

A list with "Data" (three data tables: copy of data, and one for cases having enough information to model migration with CD4/VL models, and one for case-based data where modelling is based on AIDS data) and "Stats" (detailed statistics of data). The primary key in "Data" is UniqueId. However, a combination of Imputation, RecordId, Ord is also unique. 

Only details used in the models are kept in these tables to carry as little data as possible.

```r
> lapply(input$Data, head, 3)
$Input
   UniqueId DateOfArrival                                                                    Excluded KnownPrePost
1:      501          <NA> Not considered a migrant, because region of origin is the reporting country         <NA>
2:      502    1989-07-02                                                                        <NA>          Pre
3:      503    2006-05-01                                                                        <NA>      Unknown

$CD4VL
   UniqueId Indi DateOfExam     YVar Imputation RecordId Gender Transmission Age DateOfArrival HIVStatus MigrantRegionOfOrigin
1:      502  CD4 1989-06-30  6.63325          1     3554      F       HETERO  23    1989-07-02       UNK                AFRICA
2:      504  CD4 2011-12-02 23.60085          1    23920      M          MSM  30    2011-06-13       UNK  EUROPE-NORTH AMERICA
3:      507  CD4 1989-01-23 23.06513          1     3616      M          MSM  26    1969-04-12       UNK  EUROPE-NORTH AMERICA
   DateOfHIVDiagnosis AcuteInfection FirstCD4Count LatestCD4Count DateOfFirstCD4Count DateOfLatestCD4Count LatestVLCount
1:         1989-06-30            UNK            44             NA          1989-06-30                 <NA>            NA
2:         2011-12-02            UNK           557             NA          2011-12-02                 <NA>            NA
3:         1989-01-23            UNK           532             NA          1989-01-23                 <NA>            NA
   DateOfLatestVLCount DateOfArt DateOfAIDSDiagnosis YearOfHIVDiagnosis DateOfBirth AtRiskDate         U Excluded YearsToArrival
1:                <NA>      <NA>          1991-01-07               1989  1966-06-30 1980-01-01  9.494867     <NA>       23.00548
2:                <NA>      <NA>                <NA>               2011  1981-12-01 1991-12-02 20.000000     <NA>             NA
3:                <NA>      <NA>                <NA>               1989  1963-01-23 1980-01-01  9.062286     <NA>             NA
   PropBeforeArrival ImputeData PropBeforeArrivalLogit PropBeforeArrivalImputed  Calendar          Mig KnownPrePost DTime Consc Consr        
1:          1.000238      FALSE                     NA                       NA  9.494867 -0.005475702          Pre     0     1     0        
2:                NA       TRUE               4.141844                0.9843551 31.917864  0.469345849      Unknown     0     1     0        
3:                NA       TRUE              -1.157387                0.2391424  9.062286 19.782296704         Post     0     1     0        
       Only CobsTime RobsTime RLogObsTime2 Ord
1: CD4 only        0        0            0   1
2: CD4 only        0        0            0   1
3: CD4 only        0        0            0   1

$AIDS
   Imputation RecordId UniqueId Gender Transmission Age DateOfArrival HIVStatus MigrantRegionOfOrigin DateOfHIVDiagnosis AcuteInfection
1:          1    18945      503      M          MSM  36    2006-05-01       UNK                AFRICA         2007-04-12            UNK      
2:          1      390      608      F       HETERO  25    1978-08-14       UNK                AFRICA         1985-09-17            UNK      
3:          2      390     1108      F       HETERO  25    1985-02-23       UNK                AFRICA         1985-09-17            UNK      
   FirstCD4Count LatestCD4Count DateOfFirstCD4Count DateOfLatestCD4Count LatestVLCount DateOfLatestVLCount DateOfArt DateOfAIDSDiagnosis     
1:            26             NA          2007-04-12                 <NA>            NA                <NA>      <NA>          2006-04-15     
2:             0             NA          1985-09-17                 <NA>            NA                <NA>      <NA>          1985-04-15     
3:           165             NA          1985-09-17                 <NA>            NA                <NA>      <NA>          1985-04-15     
   YearOfHIVDiagnosis DateOfBirth AtRiskDate         U Excluded YearsToArrival PropBeforeArrival ImputeData PropBeforeArrivalLogit
1:               2007  1971-04-12 1981-04-11 26.000000     <NA>             NA                NA       TRUE              3.6112542
2:               1985  1960-09-16 1980-01-01  5.711157     <NA>             NA                NA       TRUE              0.9263742
3:               1985  1960-09-16 1980-01-01  5.711157     <NA>             NA                NA       TRUE              3.7709731
   PropBeforeArrivalImputed  Calendar       Mig KnownPrePost DTime
1:                0.9736928 27.277207 0.9470583      Unknown     0
2:                0.7163391  5.711157 7.0915224         Post     0
3:                0.9774888  5.711157 0.5627804      Unknown     0
```

## output

Is a data table with columns: UniqueId, ProbPre and sample of SCtoDiag. 

```r
> head(output, 3)
   UniqueId   ProbPre       Mig ModeSCtoDiag SCtoDiag1 SCtoDiag2 SCtoDiag3 SCtoDiag4 SCtoDiag5 SCtoDiag6 SCtoDiag7 SCtoDiag8 SCtoDiag9       
1:      503 0.9997638 0.1275516     7.188279  1.805597 21.843481  5.003047  7.030094 10.006086 13.387834 22.265579  7.201672  9.263172       
2:      608 0.0000000 7.4390288           NA  0.000000  0.000000  0.000000  0.000000  0.000000  0.000000  0.000000  0.000000  0.000000
3:     1108 0.9724137 0.7683646     5.711157  2.606789  2.338686  4.016769  5.194787  5.287827  3.789528  4.104497  3.627540  4.817930
   SCtoDiag10 SCtoDiag11 SCtoDiag12 SCtoDiag13 SCtoDiag14 SCtoDiag15 SCtoDiag16 SCtoDiag17 SCtoDiag18 SCtoDiag19 SCtoDiag20 SCtoDiag21
1:   3.707389   5.823371  10.425846   4.156746  24.078661  1.9987171  17.301646   8.166050   7.262712  17.799403   6.978285   15.93507
2:   0.000000   0.000000   0.000000   0.000000   0.000000  0.0000000   0.000000   0.000000   0.000000   0.000000   0.000000    0.00000
3:   3.356715   3.742050   1.594585   1.902557   1.870847  0.7093074   4.920762   5.047299   4.238812   2.649953   4.269320    3.44468       
   SCtoDiag22 SCtoDiag23 SCtoDiag24 SCtoDiag25 SCtoDiag26 SCtoDiag27 SCtoDiag28 SCtoDiag29 SCtoDiag30 SCtoDiag31 SCtoDiag32 SCtoDiag33       
1:   6.498547   7.786745   3.856856   4.454027  15.931367   5.763156  17.841036  20.856321  18.936603   7.372056  25.687094  18.869753       
2:   0.000000   0.000000   0.000000   0.000000   0.000000   0.000000   0.000000   0.000000   0.000000   0.000000   0.000000   0.000000
3:   1.428567   4.489829   3.961182   5.423413   3.354722   5.171499   2.905924   4.138425   2.209331   4.263089   1.771283   4.133201       
   SCtoDiag34 SCtoDiag35 SCtoDiag36 SCtoDiag37 SCtoDiag38 SCtoDiag39 SCtoDiag40 SCtoDiag41 SCtoDiag42 SCtoDiag43 SCtoDiag44 SCtoDiag45       
1:   3.785474  16.966624  10.452118   8.922668   11.46175  22.314643   4.540744   7.257248   7.870412   1.406374 21.1247764   5.758607       
2:   0.000000   0.000000   0.000000   0.000000    0.00000   0.000000   0.000000   0.000000   0.000000   0.000000  0.0000000   0.000000       
3:   4.928113   3.014707   4.227029   5.584659    5.42676   3.364456   5.222370   3.949678   2.477796   5.418941  0.9121602   5.102636       
   SCtoDiag46 SCtoDiag47 SCtoDiag48 SCtoDiag49 SCtoDiag50
1:  16.731103  12.243034  10.471318   1.982863   7.938066
2:   0.000000   0.000000   0.000000   0.000000   0.000000
3:   2.373088   4.506592   1.389232   2.448794   1.907688
```

The result is merged with the input data by UniqueId.

```r
data[output, ProbPre := i.ProbPre, on = .(UniqueId)]
```

# Testing

The same data has been modelled in an original code delivered by Nikos Pantazis and the code implemented in the HIV Platform tool:
```r
library(data.table)
params <- hivPlatform::GetMigrantParams()

# Recon data set
reconAIDS <- data.table::setDT(haven::read_dta('D:/VirtualBox_Shared/Migrant_test/baseAIDS.dta'))
reconCD4VL <- data.table::setDT(haven::read_dta('D:/VirtualBox_Shared/Migrant_test/baseCD4VL.dta'))

# Create inputs for testing
baseAIDS <- reconAIDS[, 1:18]
isLabelled <- sapply(baseAIDS, haven::is.labelled)
colNames <- names(isLabelled[isLabelled])
baseAIDS[, (colNames) := lapply(.SD, haven::as_factor), .SDcols = colNames]
setnames(
  baseAIDS,
  c(
    'RecordId', 'Gender', 'Transmission', 'Age', 'MigrantRegionOfOrigin', 'Calendar', 'Art',
    'DateOfArt', 'DateOfHIVDiagnosis', 'DateOfAIDSDiagnosis', 'DateOfArrival', 'DateOfBirth',
    'AtRiskDate', 'U', 'Mig', 'KnownPrePost', 'UniqueId', 'DTime'
  )
)
currentLevels <- levels(baseAIDS$Gender)
newLevels <- c('M', 'F')
levels(baseAIDS$Gender) <- newLevels[match(currentLevels, c('Male', 'Female'))]
baseAIDS[, Ord := rowid(UniqueId)]

baseCD4VL <- reconCD4VL[, 1:27]
isLabelled <- sapply(baseCD4VL, haven::is.labelled)
colNames <- names(isLabelled[isLabelled])
baseCD4VL[, (colNames) := lapply(.SD, haven::as_factor), .SDcols = colNames]
setnames(
  baseCD4VL,
  c(
    'RecordId', 'DateOfExam', 'YVar', 'Indi', 'Gender', 'Transmission', 'Age',
    'MigrantRegionOfOrigin', 'Calendar', 'Art', 'DateOfArt', 'DateOfHIVDiagnosis',
    'DateOfAIDSDiagnosis', 'DateOfArrival', 'DateOfBirth', 'AtRiskDate', 'U', 'Mig', 'KnownPrePost',
    'DTime', 'UniqueId', 'Consc', 'Consr', 'CobsTime', 'RobsTime', 'RLogObsTime2', 'Only'
  )
)
currentLevels <- levels(baseCD4VL$Gender)
newLevels <- c('M', 'F')
levels(baseCD4VL$Gender) <- newLevels[match(currentLevels, c('Male', 'Female'))]
baseCD4VL[, Ord := rowid(UniqueId)]
baseCD4VL[, UniqueId := UniqueId + max(baseAIDS$UniqueId)]
input <- list(
  Data = list(
    AIDS = baseAIDS,
    CD4VL = baseCD4VL
  )
)

# Create test dataset
test <- hivPlatform::PredictInf(input, params = GetMigrantParams())

# Reconcile
recon <- rbind(
  unique(reconAIDS[, .(UniqueId = id, ProbPre)]),
  unique(reconCD4VL[, .(UniqueId = id + max(reconAIDS$id), ProbPre)])
)

compare <- merge(
  recon,
  test,
  by = c('UniqueId'),
  suffix = c('.Recon', '.Test'),
  all = TRUE
)
compare[, Diff := ProbPre.Recon - ProbPre.Test]

# Show differences
compare[abs(Diff) > 1e-3]
compare[is.na(ProbPre.Test)]
```