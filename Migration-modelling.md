# Introduction

Migration modelling is implemented in a form of 3 functions:
1. GetMigrantParams - returns all parameters for migrant modelling in a form of a list. No input arguments needed. All parameters are embedded in the package.
2. PrepareMigrantData - takes case-based data as input and returns a list of two data tables, AIDS and CD4VL. Supports input data before and after adjustments.
3. PredictInf - takes parameters returned by GetMigrantParams and case-based data prepared by PrepareMigrantData as an input. Determines probability of migration per key Imputation, RecordId.

Thus the