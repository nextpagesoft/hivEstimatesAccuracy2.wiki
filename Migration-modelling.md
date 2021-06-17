# Introduction

Migration modelling is implemented in a form of 3 functions:
1. GetMigrantParams - returns all parameters for migrant modelling in a form of a list. No input arguments needed. All parameters are embedded in the package.
2. PrepareMigrantData - takes case-based data as input and returns a list of two data tables, AIDS and CD4VL. Supports input data before and after adjustments.
3. PredictInf - takes parameters returned by GetMigrantParams and case-based data prepared by PrepareMigrantData as an input. Determines probability of migration per key Imputation, RecordId.

This is a script snippet implementing all the steps:
```r
params <- GetMigrantParams()

# Load data from file
data <- ReadDataFile([case-based data file after attribute mapping])
# or get it from the application manager
data <- appMgr$CaseMgr$Data

input <- PrepareMigrantData(data)

result <- PredictInf(input, params)
```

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

It is case-based data formatted according to the requirements of the HIV Platform tool, ie. after attributes mapping. The primary key in this data is Imputation and RecordId.

```r
> data[1:3]
   Imputation RecordId ReportingCountry Gender FirstCD4Count LatestCD4Count LatestVLCount AcuteInfection  Art HIVStatus CountryOfBirth
1:          0        1               BE      M            NA             NA            NA           <NA> <NA>      <NA>             BE
2:          0        2               BE      M            NA             NA            NA           <NA> <NA>      <NA>             BE
3:          0        3               BE      M            NA             NA            NA           <NA> <NA>      <NA>           <NA>
   CountryOfNationality RegionOfOrigin PlaceOfNotification PlaceOfResidence DateOfNotification DateOfHIVDiagnosis DateOfAIDSDiagnosis 
1:                 <NA>     REPCOUNTRY                <NA>             <NA>         1985-06-30         1985-06-30          1989-12-15
2:                 <NA>     REPCOUNTRY                <NA>             <NA>         1985-07-29         1985-07-29          1992-08-14
3:                 <NA>           <NA>                <NA>             <NA>         1985-12-05         1985-12-05                <NA>
   DateOfFirstCD4Count DateOfLatestCD4Count DateOfLatestVLCount DateOfDeath DateOfArrival DateOfArt RegionOfBirth RegionOfNationality
1:                <NA>                 <NA>                <NA>  1990-08-25          <NA>      <NA>    REPCOUNTRY                <NA>
2:                <NA>                 <NA>                <NA>  1995-06-15          <NA>      <NA>    REPCOUNTRY                <NA>
3:                <NA>                 <NA>                <NA>        <NA>          <NA>      <NA>          <NA>                <NA>
   FullRegionOfOrigin     GroupOfOrigin YearOfHIVDiagnosis    AIDS NotificationTime DiagnosisTime MinNotificationTime MaxNotificationTime VarX        
1:         REPCOUNTRY Reporting Country               1985 AIDS-No         1985.375      1985.375            1985.125            2017.875    0        
2:         REPCOUNTRY Reporting Country               1985 AIDS-No         1985.625      1985.625            1985.125            2017.875    0        
3:               <NA>              <NA>               1985 AIDS-No         1985.875      1985.875            1985.125            2017.875    0        
   TweakedVarX MaxPossibleDelay TweakedMaxPossibleDelay Age SqCD4 Transmission GroupedRegionOfOrigin
1:        0.01              130                     130  28    NA          MSM            REPCOUNTRY
2:        0.01              129                     129  40    NA          MSM            REPCOUNTRY
3:        0.01              128                     128  41    NA         <NA>                  <NA>
```

## input

A list of two data tables, one for cases having enough information to model migration with CD4/VL models, and one for case-based data where modelling is based on AIDS data. The primary key is UniqueId. However, a combination of Imputation, RecordId, Ord is also unique. 

Only details used in the models are kept in these tables to carry as little data as possible.

```r
> input
$CD4VL
       UniqueId Indi DateOfExam      YVar Imputation RecordId Gender Transmission Age DateOfArrival FullRegionOfOrigin DateOfHIVDiagnosis
    1:        1  CD4 1985-12-09 36.041643          0       65      F       HETERO  18    1983-07-02    NORTHAFRMIDEAST         1985-12-09
    2:        2  CD4 1985-05-24        NA          0       68      F       HETERO  30    1981-07-02             SUBAFR         1985-05-24
    3:        3  CD4 1985-06-30        NA          0      152      M          MSM  38    1980-07-02             EUROPE         1985-06-30
    4:        4  CD4 1985-06-01        NA          0      230      F       HETERO  31    1982-07-02             SUBAFR         1985-06-01
    5:        5  CD4 1985-12-12  3.605551          0      280      M       HETERO  42    1996-07-02             SUBAFR         1985-12-12
   ---
47085:    48092  CD4 2017-09-06  3.162278          5    30608      F       HETERO  26    2017-07-02             EUROPE         2017-09-06
47086:    48093  CD4 2017-03-14 36.027767          5    30609      F       HETERO  36    2017-07-02             EUROPE         2017-03-14
47087:    48094  CD4 2017-08-07 19.000000          5    30614      M          MSM  36    2017-07-02          SOUTHASIA         2017-08-07
47088:    48095  CD4 2017-08-25 16.613248          5    30615      F       HETERO  44    2016-07-02          SOUTHASIA         2017-08-25
47089:    48096  CD4 2017-10-09 13.190906          5    30618      F       HETERO  30    2017-07-02    NORTHAFRMIDEAST         2017-10-09
       AcuteInfection FirstCD4Count LatestCD4Count DateOfFirstCD4Count DateOfLatestCD4Count LatestVLCount DateOfLatestVLCount DateOfArt
    1:           <NA>          1299             NA          1985-12-09                 <NA>            NA                <NA>      <NA>
    2:           <NA>            NA             NA                <NA>                 <NA>            NA                <NA>      <NA>
    3:           <NA>            NA             NA                <NA>                 <NA>            NA                <NA>      <NA>
    4:           <NA>            NA             NA                <NA>                 <NA>            NA                <NA>      <NA>
    5:           <NA>            13             NA          1985-12-12                 <NA>            NA                <NA>      <NA>
   ---
47085:           <NA>            10             NA          2017-09-06                 <NA>            NA                <NA>      <NA>
47086:           <NA>          1298             NA          2017-03-14                 <NA>            NA                <NA>      <NA>
47087:           <NA>           361             NA          2017-08-07                 <NA>            NA                <NA>      <NA>
47088:           <NA>           276             NA          2017-08-25                 <NA>            NA                <NA>      <NA>
47089:           <NA>           174             NA          2017-10-09                 <NA>            NA                <NA>      <NA>
       DateOfAIDSDiagnosis AtRiskDate         U Ord Mode GroupedRegion  Calendar          Mig KnownPrePost DTime Consc Consr     Only CobsTime        
    1:                <NA> 1980-01-01  5.938398   1  MSW        Africa  5.938398   2.43942505      Unknown     0     1     0 CD4 only        0        
    2:          1991-11-15 1980-01-01  5.393566   1  MSW        Africa  5.393566   3.89322382      Unknown     0     1     0 CD4 only        0        
    3:          1995-12-15 1980-01-01  5.494867   1  MSM        Europe  5.494867   4.99383984      Unknown     0     1     0 CD4 only        0
    4:          1985-06-15 1980-01-01  5.415469   1  MSW        Africa  5.415469   2.91581109      Unknown     0     1     0 CD4 only        0        
    5:          1996-04-15 1980-01-01  5.946612   1  MSW        Africa  5.946612 -10.55441478          Pre     0     1     0 CD4 only        0        
   ---
47085:                <NA> 2001-09-06 16.000000   1  MSW        Europe 37.681040   0.18069815      Unknown     0     1     0 CD4 only        0        
47086:                <NA> 1991-03-14 26.000000   1  MSW        Europe 37.199179  -0.30116359          Pre     0     1     0 CD4 only        0        
47087:                <NA> 1991-08-07 26.000000   1  MSM          Asia 37.598905   0.09856263      Unknown     0     1     0 CD4 only        0        
47088:                <NA> 1983-08-25 34.000000   1  MSW          Asia 37.648186   1.14715948      Unknown     0     1     0 CD4 only        0        
47089:                <NA> 1997-10-09 20.000000   1  MSW        Africa 37.771389   0.27104723      Unknown     0     1     0 CD4 only        0        
       RobsTime RLogObsTime2
    1:        0            0
    2:        0            0
    3:        0            0
    4:        0            0
    5:        0            0
   ---
47085:        0            0
47086:        0            0
47087:        0            0
47088:        0            0
47089:        0            0

$AIDS
      Imputation RecordId Gender Transmission Age DateOfArrival FullRegionOfOrigin DateOfHIVDiagnosis AcuteInfection FirstCD4Count LatestCD4Count     
   1:          0     7147      F       HETERO  24    1991-07-02             SUBAFR         1993-01-16           <NA>            NA             NA     
   2:          0     7386      M          MSM  40    1991-07-02             EUROPE         1994-11-15           <NA>            NA             NA     
   3:          0     8034      M       HETERO  36    1996-07-02             EUROPE         1995-06-01           <NA>            NA             NA     
   4:          0     8085      F       HETERO  28    1995-07-02             SUBAFR         1995-12-20           <NA>            NA             NA     
   5:          0     8214      M       HETERO  39    1995-07-02             SUBAFR         1995-09-09           <NA>            NA             NA     
  ---
1003:          5    27483      M       HETERO  27    2014-07-02             SUBAFR         2014-10-02           <NA>           211             NA     
1004:          5    27689      M          IDU  51    2013-07-02             EUROPE         2014-01-15           <NA>           900             NA     
1005:          5    27751      M       HETERO  33    2014-07-02             SUBAFR         2014-10-10           <NA>           254             NA     
1006:          5    28182      M          MSM  33    2012-07-02          SOUTHASIA         2015-05-26           <NA>            13             NA     
1007:          5    28293      F       HETERO  38    2015-07-02             SUBAFR         2015-12-10           <NA>           528             NA     
      DateOfFirstCD4Count DateOfLatestCD4Count LatestVLCount DateOfLatestVLCount DateOfArt DateOfAIDSDiagnosis AtRiskDate        U UniqueId Ord Mode  
   1:                <NA>                 <NA>            NA                <NA>      <NA>          1993-01-01 1980-01-01 13.04312      563   1  MSW  
   2:                <NA>                 <NA>            NA                <NA>      <NA>          1994-10-01 1980-01-01 14.87201      618   1  MSM  
   3:                <NA>                 <NA>            NA                <NA>      <NA>          1995-04-01 1980-01-01 15.41410      791   1  MSW  
   4:                <NA>                 <NA>            NA                <NA>      <NA>          1995-12-13 1980-01-01 15.96715      797   1  MSW  
   5:                <NA>                 <NA>            NA                <NA>      <NA>          1995-08-24 1980-01-01 15.68789      826   1  MSW
  ---
1003:          2014-10-02                 <NA>            NA                <NA>      <NA>          2014-09-29 1997-10-01 17.00000    47110   1  MSW  
1004:                <NA>                 <NA>            NA                <NA>      <NA>          2000-07-01 1980-01-01 34.03970    47176   1  IDU  
1005:          2014-10-10                 <NA>            NA                <NA>      <NA>          2009-07-01 1991-10-10 23.00000    47198   1  MSW  
1006:          2015-05-26                 <NA>            NA                <NA>      <NA>          2015-05-24 1992-05-25 23.00000    47328   1  MSM  
1007:          2015-12-10                 <NA>            NA                <NA>      <NA>          2015-09-15 1987-12-10 28.00000    47368   1  MSW  
      GroupedRegion Calendar        Mig KnownPrePost DTime
   1:        Africa 13.04312  1.5441478      Unknown     0
   2:        Europe 14.87201  3.3730322      Unknown     0
   3:        Europe 15.41410 -1.0869268          Pre     0
   4:        Africa 15.96715  0.4681725      Unknown     0
   5:        Africa 15.68789  0.1889117      Unknown     0
  ---
1003:        Africa 34.75154  0.2518823      Unknown     0
1004:        Europe 34.03970  0.5393566      Unknown     0
1005:        Africa 34.77344  0.2737851      Unknown     0
1006:          Asia 35.39767  2.8966461      Unknown     0
1007:        Africa 35.93977  0.4407940      Unknown     0
```