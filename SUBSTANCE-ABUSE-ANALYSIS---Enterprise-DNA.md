
# Brief Introduction:
Substance abuse refers to the harmful or hazardous use of psychoactive substances, including alcohol and illicit drugs. One of the key impacts of illicit drug use on society is the negative health consequences experienced by its members. Drug use also puts a heavy financial burden on individuals, families and society.

# Aim of Case Study:
The dataset is based on information regarding patients who consume substances that are not appropriate for the human body.
This analysis aims at providing insights on the substances that are most consumed by patients, average recovery rate and how best to help these individuals (patients) to recover.

# Phase 1: Ask
Here, we asked the following questions:
* What are key drivers of different types of primary mental health diagnosis?
* What are the different demographic types present in this analysis and how do they affect the primary mental health diagnosis?
* Between the male and female gender, who is more prone to substance abuse?
* What age category consumes more harmful substance?
* What substance(s) are consumed the most?

# Phase 2: Prepare
The dataset used to provide the insights for this case study was gotten from the Enterprise DNA Challenge Platform. It is a dataset that provides just enough information about patients that consume harmful substances. In this phase, the dataset that will be used will be sourced and carefully studied.

## Guiding Questions:

**Where is the dataset located?**

The dataset is located on the Enterprise DNA Challenge Platform.

**How is the dataset arranged and organized?**

The dataset used for this analysis upon the initial uncleaned form, comes in a csv format with about 479 of rows.

**Are there issues with bias or credibility in this data? Does your data ROCCC?**

No, there is no issue with bias or credibility of this data. It was gotten directly from the source.

**How are you addressing licensing, privacy, security, and accessibility?**

For the licensing, the dataset was made public directly by Enterprise DNA Challenge Platform, which therefore means that it is open to the public to use for the analysis.

**How did you verify the data’s integrity?**

For this dataset, I ensured to check the dataset for accuracy, completeness, consistency, and trustworthiness of the data throughout its lifecycle and by doing this, it shows that the dataset has consistent columns, and each column has the essential type of data required.

**Are there any problems with the data?**

Personally, I would have preferred that the dataset had more insightful data that could be used to aid the analysis.


# Phase 3: Process
This phase will prepare the dataset for analysis and ensure that data has been compiled, filtered, sorted, and cleaned appropriately.

## Tools used for this analysis are:
* Microsoft SQL Server Management Studio
* VSCode
* Microsoft Power BI

## Cleaning Activities:
**Step 1:** Download substance abuse dataset from the Enterprise DNA Challenge Platform.

**Step 2:** Import dataset into Microsoft SQL Server Management Studio for database setup.

**Step 3:** Open a new query in VSCode and link database from SQL Server Management Studio to VSCode.

**Step 4:** Clean and arrange dataset in VSCode by renaming column names, reformatting the date column and adding a new column called Age Range for better analysis.

**Step 5:** Perform a sense check to ensure that the dataset has all the necessary info required for the analysis.

**NOTE: For a better understanding of the new column created, here are the different age ranges with their respective ages.**

**Age Range:**

**18-19 = Teenager**

**20-39 = Young Adult**

**40-59 = Adult**

**60 > = Senior Citizen**


# Phase 4: Analyze
I was able to comprehend the different columns in the “cleaned dataset” in order to generate insights that would be necessary and beneficial to stakeholders.

In this case study, I was able to find relevant information/insights from the dataset to support my analysis.

These are the different inferences I could make from the data provided.

## Analysis Insights - Code to support the different inferences:

* Highest Admission Count

```SQL
SELECT DISTINCT 
    TOP 10 [Admission Date], 
    DATENAME(MONTH, ([Admission Date])) AS Month, 
    COUNT([Admission Date]) AS Count
FROM SubstanceAbuseProgramme
GROUP BY [Admission Date]
ORDER BY [COUNT] DESC
```
* Gender Count
```SQL
SELECT DISTINCT 
    Gender, 
    COUNT(Gender) AS [Total Count]
FROM SubstanceAbuseProgramme
GROUP BY Gender
```
* Total Count of both Usual Care and Intervention Patients
```SQL
SELECT DISTINCT 
    Program, 
    COUNT(Program) AS [Total Count]
FROM SubstanceAbuseProgramme
GROUP BY Program
GO
```
* Program by Gender
```SQL
-- Number of both Usual Care and Intervention Patients by Gender (Male)
CREATE VIEW VWProgramMale
AS
    SELECT DISTINCT Program, COUNT(Gender) AS [Total No of Male]
    FROM SubstanceAbuseProgramme
    WHERE Gender = 'Male' 
    GROUP BY Program, Gender
GO

-- Run VWProgramMale View
SELECT *
FROM VWProgramMale
GO

-- Number of both Usual Care and Intervention Patients by Gender (Female)
CREATE VIEW VWProgramFemale
AS
    SELECT DISTINCT Program, COUNT(Gender) AS [Total No of Female]
    FROM SubstanceAbuseProgramme
    WHERE Gender = 'Female'
    GROUP BY Program
GO

-- Run VWProgramFemale View
SELECT *
FROM VWProgramFemale
GO

-- Program by Gender (4)
-- Join the VWProgramFemale and the VWProgramMale VIEWS to create a single Table
SELECT 
    M.Program, 
    M.[Total No of Male], 
    F.[Total No of Female], 
    M.[Total No of Male] + F.[Total No of Female] AS [Total Gender]
FROM VWProgramMale M
INNER JOIN VWProgramFemale F
    ON M.Program = F.Program
GO
```
* Program by Race Ethnicity
```SQL
-- Create VIEWS FOR THE FOLLOWING:
-- Number of both Usual Care and Intervention Patients by Race Ethnicity (African American alone non-Hispanic) 
CREATE VIEW VWProgramByRaceEthnicityAfricanAmerican
AS
    SELECT DISTINCT Program, COUNT([Race Ethnicity]) AS [Total No of African American alone non-Hispanic ]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'African American alone non-Hispanic'
    GROUP BY Program
GO

-- Run VWProgramByRaceEthnicityAfricanAmerican View
SELECT *
FROM VWProgramByRaceEthnicityAfricanAmerican
GO

-- Number of both Usual Care and Intervention Patients by Race Ethnicity (Hispanic or Latino) 
CREATE VIEW VWProgramByRaceEthnicityHispanicorLatino
AS
    SELECT Program, COUNT([Race Ethnicity]) AS [Total No of Hispanic or Latino]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'Hispanic or Latino'
    GROUP BY Program
GO

-- Run VWProgramByRaceEthnicityHispanicorLatino View
SELECT *
FROM VWProgramByRaceEthnicityHispanicorLatino
GO

-- Number of both Usual Care and Intervention Patients by Race Ethnicity (Native American) 
CREATE VIEW VWProgramByRaceEthnicityNativeAmerican
AS
    SELECT Program, COUNT([Race Ethnicity]) AS [Total No of Native American]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'Native American'
    GROUP BY Program
GO

-- Run VWProgramByRaceEthnicityHispanicorLatino View
SELECT *
FROM VWProgramByRaceEthnicityNativeAmerican
GO

-- Number of both Usual Care and Intervention Patients by Race Ethnicity (Other) 
CREATE VIEW VWProgramByRaceEthnicityOther
AS
    SELECT Program, COUNT([Race Ethnicity]) AS [Total No of Other]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'Other'
    GROUP BY Program
GO

-- Run VWProgramByRaceEthnicityNativeAmerican View
SELECT *
FROM VWProgramByRaceEthnicityOther
GO

-- Number of both Usual Care and Intervention Patients by Race Ethnicity (White alone non-Hispanic) 
CREATE VIEW VWProgramByRaceEthnicityWhitealonenonHispanic
AS
    SELECT Program, COUNT([Race Ethnicity]) AS [Total No of White alone non-Hispanic]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'White alone non-Hispanic'
    GROUP BY Program
GO

-- Run VWProgramByRaceEthnicityWhitealonenonHispanic View
SELECT *
FROM VWProgramByRaceEthnicityWhitealonenonHispanic
GO

-- Program by Race Ethnicity (5)
-- JOIN VWProgramByRaceEthnicityWhitealonenonHispanic, VWProgramByRaceEthnicityNativeAmerican, VWProgramByRaceEthnicityHispanicorLatino and VWProgramByRaceEthnicityAfricanAmerican VIEWS
SELECT 
    AA.Program, 
    AA.[Total No of African American alone non-Hispanic ],
    HL.[Total No of Hispanic or Latino], 
    NA.[Total No of Native American], 
    O.[Total No of Other], 
    WH.[Total No of White alone non-Hispanic],
    AA.[Total No of African American alone non-Hispanic ] + HL.[Total No of Hispanic or Latino] + NA.[Total No of Native American] + O.[Total No of Other] + WH.[Total No of White alone non-Hispanic] AS [Total Count]
FROM VWProgramByRaceEthnicityAfricanAmerican AS AA
INNER JOIN VWProgramByRaceEthnicityHispanicorLatino AS HL
    ON AA.Program = HL.Program
INNER JOIN VWProgramByRaceEthnicityNativeAmerican AS NA
    ON AA.Program = NA.Program
INNER JOIN VWProgramByRaceEthnicityOther AS O
    ON AA.Program = O.Program
INNER JOIN VWProgramByRaceEthnicityWhitealonenonHispanic AS WH
    ON AA.Program = WH.Program
GO
```
* Program by Age Range
```SQL
-- Create VIEWS FOR THE FOLLOWING:
-- Number of both Usual Care and Intervention Patients by Age Range (Adult)
CREATE VIEW VWProgramByAgeRangeAdult 
AS 
    SELECT DISTINCT Program, COUNT([Age Range]) AS [Total No of Adult Category]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Adult'
    GROUP BY Program
GO

-- Run VWProgramByAgeRangeAdult View
SELECT *
FROM VWProgramByAgeRangeAdult 
GO

-- Number of both Usual Care and Intervention Patients by Age Range (Senior Citizen)
CREATE VIEW VWProgramByAgeRangeSeniorCitizen
AS   
    SELECT Program, COUNT([Age Range]) AS [Total No of Senior Citizen Category]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Senior Citizen'
    GROUP BY Program
GO

-- Run VWProgramByAgeRangeSeniorCitizen View
SELECT *
FROM VWProgramByAgeRangeSeniorCitizen 
GO

-- Number of both Usual Care and Intervention Patients by Age Range (Teenager)
CREATE VIEW VWProgramByAgeRangeTeenager
AS
    SELECT Program, COUNT([Age Range]) AS [Total No of Teenager Category]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Teenager'
    GROUP BY Program
GO

-- Run VWProgramByAgeRangeTeenager View
SELECT *
FROM VWProgramByAgeRangeTeenager 
GO

-- Number of both Usual Care and Intervention Patients by Age Range (Young Adult)
CREATE VIEW VWProgramByAgeRangeYoungAdult
AS
    SELECT Program, COUNT([Age Range]) AS [Total No of Young Adult Category]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Young Adult'
    GROUP BY Program
GO

-- Run VWProgramByAgeRangeYounGAdult View
SELECT *
FROM VWProgramByAgeRangeYoungAdult
GO

-- Program by Age Range (6)
-- JOIN VWProgramByAgeRangeAdult, VWProgramByAgeRangeSeniorCitizen, VWProgramByAgeRangeTeenager AND VWProgramByAgeRangeYoungAdult
SELECT 
    A.Program,
    A.[Total No of Adult Category],
    SC.[Total No of Senior Citizen Category],
    T.[Total No of Teenager Category],
    YA.[Total No of Young Adult Category],
    A.[Total No of Adult Category] + SC.[Total No of Senior Citizen Category] + T.[Total No of Teenager Category] + YA.[Total No of Young Adult Category] AS [Total Count]
FROM VWProgramByAgeRangeAdult AS A
INNER JOIN VWProgramByAgeRangeSeniorCitizen AS SC
    ON A.Program = SC.Program
INNER JOIN VWProgramByAgeRangeTeenager AS T
    ON A.Program =T.Program
INNER JOIN VWProgramByAgeRangeYoungAdult AS YA
    ON A.Program = YA.Program
GO
```
* Race Ethnicity by Gender
```SQL
-- Create View For Just Female Gender in the Race Ethnicity Column
CREATE VIEW VWRaceEthnicityFemale
AS
    SELECT [Race Ethnicity], COUNT(Gender) AS [Female Count]
    FROM SubstanceAbuseProgramme
    WHERE Gender = 'Female'
    GROUP BY [Race Ethnicity]
GO

-- Run VWRaceEthnicityFemale
SELECT *
FROM VWRaceEthnicityFemale

-- Race Ethnicity by Gender (7)
-- JOIN VWRaceEthnicityFemale and VWRaceEthnicityMale
SELECT 
    F.[Race Ethnicity], 
    F.[Female Count], 
    M.[Male Count], 
    F.[Female Count] + M.[Male Count] AS [Total Count]
FROM VWRaceEthnicityFemale AS F
INNER JOIN VWRaceEthnicityMale AS M
ON F.[Race Ethnicity] = M.[Race Ethnicity]
GO
```
* Race Ethnicity by Age Range
```SQL
-- Create View For Just Adult category in the Race Ethnicity Column
CREATE VIEW VWRaceEthnicityAdult
AS
    SELECT [Race Ethnicity], COUNT([Age Range]) AS [Total Count for Adult]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Adult'
    GROUP BY [Race Ethnicity]
GO

-- Run VWRaceEthnicityAdult
SELECT *
FROM VWRaceEthnicityAdult
GO

-- Create View For Just Senior Citizen category in the Race Ethnicity Column
CREATE VIEW VWRaceEthnicitySeniorCitizen
AS
    SELECT [Race Ethnicity], COUNT([Age Range]) AS [Total Count for Senior Citizen]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Senior Citizen'
    GROUP BY [Race Ethnicity]
GO

-- Run VWRaceEthnicitySeniorCitizen
SELECT *
FROM VWRaceEthnicitySeniorCitizen
GO

-- Create View For Just Teenager category in the Race Ethnicity Column
CREATE VIEW VWRaceEthnicityTeenager
AS
    SELECT [Race Ethnicity], COUNT([Age Range]) AS [Total Count for Teenager]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Teenager'
    GROUP BY [Race Ethnicity]
GO

-- Run VWRaceEthnicityTeenager
SELECT *
FROM VWRaceEthnicityTeenager
GO

-- Create View For Just Young Adult category in the Race Ethnicity Column
CREATE VIEW VWRaceEthnicityYoungAdult
AS
    SELECT [Race Ethnicity], COUNT([Age Range]) AS [Total Count for Young Adult]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Young Adult'
    GROUP BY [Race Ethnicity]
GO

-- Run VWRaceEthnicityYoungAdult
SELECT *
FROM VWRaceEthnicityYoungAdult
GO

-- Race Ethnicity by Age Range (8)
-- JOIN VWRaceEthnicityAdult, VWRaceEthnicitySeniorCitizen, VWRaceEthnicityTeenager and VWRaceEthnicityYoungAdult VIEWS
SELECT 
    A.[Race Ethnicity],
    A.[Total Count for Adult], 
    SC.[Total Count for Senior Citizen], 
    T.[Total Count for Teenager],
    YA.[Total Count for Young Adult],
    A.[Total Count for Adult] + SC.[Total Count for Senior Citizen] + T.[Total Count for Teenager] + YA.[Total Count for Young Adult] AS [Total Count]
FROM VWRaceEthnicityAdult AS A
INNER JOIN VWRaceEthnicitySeniorCitizen AS SC
    ON A.[Race Ethnicity] = SC.[Race Ethnicity]
INNER JOIN VWRaceEthnicityTeenager AS T
    ON A.[Race Ethnicity] = T.[Race Ethnicity]
INNER JOIN VWRaceEthnicityYoungAdult AS YA
    ON A.[Race Ethnicity] = YA.[Race Ethnicity]
GO
```
* MHDX By Gender
```SQL
-- Create VIEW for the Female Count
CREATE VIEW VWMHDXFemaleCount
AS 
    SELECT DISTINCT MHDx, COUNT(Gender) AS [Female Count]
    FROM SubstanceAbuseProgramme
    WHERE Gender = 'Female'
    GROUP BY MHDx
GO

-- Run VWMHDXFemaleCount
SELECT *
FROM VWMHDXFemaleCount
GO

-- MHDX By Gender (9)
-- JOIN VWMHDXMaleCount and VWMHDXFemaleCount
SELECT 
    MC.MHDx, 
    MC.[Male Count], 
    FC.[Female Count],
    MC.[Male Count] + FC.[Female Count] AS [Total Count]
FROM VWMHDXMaleCount AS MC
INNER JOIN VWMHDXFemaleCount AS FC
    ON MC.MHDx = FC.MHDx
GO
```
* MHDx By Age Range
```SQL
-- MHDX By Age Range (Adult)
-- Create VIEW for the Adult Count
CREATE VIEW VWMHDXAdult
AS    
    SELECT DISTINCT MHDx, COUNT([Age Range]) AS [Adult Count]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Adult'
    GROUP BY MHDx
GO

-- Run VWMHDXAdult
SELECT *
FROM VWMHDXAdult
GO
```
* MHDx By Race Ethnicity
```SQL
-- MHDX By Race Ethnicity (African American alone non-Hispanic)
-- Create VIEW for the African American alone non-Hispanic Count
CREATE VIEW VWMHDXAfricanAmerican
AS
    SELECT MHDx, COUNT([Race Ethnicity]) AS [African American Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'African American alone non-Hispanic'
    GROUP BY MHDx
GO

-- Run VWMHDXAfricanAmerican
SELECT *
FROM VWMHDXAfricanAmerican
GO

-- Create VIEW for the Hispanic or Latino Count
CREATE VIEW VWMHDXHispanicorLatino
AS
    SELECT MHDx, COUNT([Race Ethnicity]) AS [Hispanic or Latino Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'Hispanic or Latino'
    GROUP BY MHDx
GO

-- Run VWMHDXHispanicorLatino
SELECT *
FROM VWMHDXHispanicorLatino
GO

-- Create VIEW for the Hispanic or Latino Count
CREATE VIEW VWMHDXNativeAmerican
AS
    SELECT MHDx, COUNT([Race Ethnicity]) AS [Native American Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'Native American'
    GROUP BY MHDx
GO

-- Run VWMHDXNativeAmerican
SELECT *
FROM VWMHDXNativeAmerican
GO

-- Create VIEW for the Other Count
CREATE VIEW VWMHDXOther
AS
    SELECT MHDx, COUNT([Race Ethnicity]) AS [Other Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'Other'
    GROUP BY MHDx
GO

-- Run VWMHDXOther
SELECT *
FROM VWMHDXOther
GO

-- Create VIEW for the White alone non-Hispanic Count
CREATE VIEW VWMHDXWhitenonHispanic
AS
    SELECT MHDx, COUNT([Race Ethnicity]) AS [White alone non-Hispanic Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'White alone non-Hispanic'
    GROUP BY MHDx
GO

-- Run VWMHDXWhitenonHispanic
SELECT *
FROM VWMHDXWhitenonHispanic
GO

-- MHDx By Race Ethnicity (11)
-- JOIN VWMHDXWhitenonHispanic, VWMHDXOther, VWMHDXNativeAmerican, VWMHDXHispanicorLatino and VWMHDXAfricanAmerican
SELECT 
    WH.MHDx, 
    WH.[White alone non-Hispanic Count],
    O.[Other Count],
    NA.[Native American Count],
    HL.[Hispanic or Latino Count],
    AA.[African American Count]
FROM VWMHDXWhitenonHispanic AS WH
INNER JOIN VWMHDXOther AS O
    ON WH.MHDx = O.MHDx
INNER JOIN VWMHDXNativeAmerican AS NA
    ON WH.MHDx = NA.MHDx
INNER JOIN VWMHDXHispanicorLatino AS HL
    ON WH.MHDx = HL.MHDx
INNER JOIN VWMHDXAfricanAmerican AS AA
    ON WH.MHDx = AA.MHDx
GO
```
* SUDx by Gender
```SQL
-- SUDx by Gender (Male)
-- CREATE VIEW
CREATE VIEW VWSUDXMALE
AS  
    SELECT SUDx, COUNT(Gender) AS [Male Count]
    FROM SubstanceAbuseProgramme
    WHERE Gender = 'Male'
    GROUP BY SUDx
GO

-- Run VWSUDXMALE
SELECT *
FROM VWSUDXMALE
GO

-- SUDx by Gender (Female)
-- CREATE VIEW
CREATE VIEW VWSUDXFEMALE
AS  
    SELECT SUDx, COUNT(Gender) AS [Female Count]
    FROM SubstanceAbuseProgramme
    WHERE Gender = 'Female'
    GROUP BY SUDx
GO

-- RUN VWSUDXFEMALE
SELECT *
FROM VWSUDXFEMALE

-- SUDx by Gender (12)
-- JOIN VWSUDXFEMALE and VWSUDXMALE
SELECT SF.SUDx, SF.[Female Count], SM.[Male Count]
FROM VWSUDXFEMALE AS SF
INNER JOIN VWSUDXMALE AS SM
    ON SF.SUDx = SM.SUDx
GO
```
* SUDx by Age Range
```SQL
-- SUDx by Age Range (Adult)
-- CREATE VIEW
CREATE VIEW VWSUDXAdult
AS    
    SELECT DISTINCT SUDx, COUNT([Age Range]) AS [Adult Count]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Adult'
    GROUP BY SUDx
GO

-- RUN VWSUDXAdult
SELECT *
FROM VWSUDXAdult
GO

-- SUDx by Age Range (Senior Citizen)
-- CREATE VIEW
CREATE VIEW VWSUDXSeniorCitizen
AS    
    SELECT DISTINCT SUDx, COUNT([Age Range]) AS [Senior Citizen Count]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Senior Citizen'
    GROUP BY SUDx
GO

-- RUN VWSUDXSeniorCitizen
SELECT *
FROM VWSUDXSeniorCitizen
GO

-- SUDx by Age Range (Teenager)
-- CREATE VIEW
CREATE VIEW VWSUDXTeenager
AS    
    SELECT DISTINCT SUDx, COUNT([Age Range]) AS [Teenager Count]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Teenager'
    GROUP BY SUDx
GO

-- RUN VWSUDXTeenager
SELECT *
FROM VWSUDXTeenager
GO

-- SUDx by Age Range (Young Adult)
-- CREATE VIEW
CREATE VIEW VWSUDXYoungAdult
AS    
    SELECT DISTINCT SUDx, COUNT([Age Range]) AS [Young Adult Count]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Young Adult'
    GROUP BY SUDx
GO

-- RUN VWSUDXYoungAdult
SELECT *
FROM VWSUDXYoungAdult
GO

-- SUDx by Age Range (13)
-- JOIN VWSUDXYoungAdult, VWSUDXTeenager, VWSUDXSeniorCitizen and VWSUDXAdult
SELECT 
    SA.SUDx, 
    SA.[Adult Count], 
    SC.[Senior Citizen Count],
    ST.[Teenager Count],
    SY.[Young Adult Count]
FROM VWSUDXAdult AS SA
INNER JOIN VWSUDXSeniorCitizen AS SC
    ON SA.SUDx = SC.SUDx
INNER JOIN VWSUDXTeenager AS ST
    ON SA.SUDx = ST.SUDx
INNER JOIN VWSUDXYoungAdult AS SY
    ON SA.SUDx = SY.SUDx
GO
```
* SUDx By Race Ethnicity
```SQL
-- SUDX By Race Ethnicity (African American alone non-Hispanic)
-- Create VIEW for the African American alone non-Hispanic Count
CREATE VIEW VWSUDXAfricanAmerican
AS
    SELECT SUDX, COUNT([Race Ethnicity]) AS [African American Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'African American alone non-Hispanic'
    GROUP BY SUDX
GO

-- Run VWSUDXfricanAmerican
SELECT *
FROM VWSUDXAfricanAmerican
GO

-- Create VIEW for the Hispanic or Latino Count
CREATE VIEW VWSUDXHispanicorLatino
AS
    SELECT SUDx, COUNT([Race Ethnicity]) AS [Hispanic or Latino Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'Hispanic or Latino'
    GROUP BY SUDx
GO

-- Run VWSUDXHispanicorLatino
SELECT *
FROM VWSUDXHispanicorLatino
GO

-- Create VIEW for the Hispanic or Latino Count
CREATE VIEW VWSUDXNativeAmerican
AS
    SELECT SUDx, COUNT([Race Ethnicity]) AS [Native American Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'Native American'
    GROUP BY SUDx
GO

-- Run VWSUDXNativeAmerican
SELECT *
FROM VWSUDXNativeAmerican
GO

-- Create VIEW for the Other Count
CREATE VIEW VWSUDXOther
AS
    SELECT SUDx, COUNT([Race Ethnicity]) AS [Other Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'Other'
    GROUP BY SUDx
GO

-- Run VWSUDXOther
SELECT *
FROM VWSUDXOther
GO

-- Create VIEW for the White alone non-Hispanic Count
CREATE VIEW VWSUDXWhitenonHispanic
AS
    SELECT SUDx, COUNT([Race Ethnicity]) AS [White alone non-Hispanic Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'White alone non-Hispanic'
    GROUP BY SUDx
GO

-- Run VWSUDXWhitenonHispanic
SELECT *
FROM VWSUDXWhitenonHispanic
GO

-- SUDx By Race Ethnicity (14)
-- JOIN VWSUDXWhitenonHispanic, VWSUDXOther, VWSUDXNativeAmerican, VWSUDXHispanicorLatino, VWSUDXAfricanAmerican
SELECT 
    SW.SUDx,
    SW.[White alone non-Hispanic Count],
    SO.[Other Count],
    SN.[Native American Count],
    SH.[Hispanic or Latino Count],
    SA.[African American Count]
FROM VWSUDXWhitenonHispanic AS SW
INNER JOIN VWSUDXOther AS SO
    ON SW.SUDx = SO.SUDx
INNER JOIN VWSUDXNativeAmerican AS SN
    ON SW.SUDx = SN.SUDx
INNER JOIN VWSUDXHispanicorLatino AS SH
    ON SW.SUDx = SH.SUDx
INNER JOIN VWSUDXAfricanAmerican AS SA
    ON SW.SUDx = SA.SUDx
GO
```
* Psych Admit by Gender
```SQL
-- CREATE VIEW
CREATE VIEW VWPSYCHMALE
AS
    SELECT Gender, SUM([Psych Admit]) AS [Psych Count]
    FROM SubstanceAbuseProgramme
    WHERE Gender = 'Male' 
    GROUP BY Gender
GO

-- To ALTER the data, do this
ALTER VIEW VWPSYCHMALE
AS
    SELECT Gender, SUM([Psych Admit]) AS [Psych Count]
    FROM SubstanceAbuseProgramme
    WHERE Gender = 'Male' AND [Psych Admit] != 0
    GROUP BY Gender
GO

-- RUN VWPSYCHMALE
SELECT *
FROM VWPSYCHMALE
GO

-- Psych Admit by Gender (Female)
-- CREATE VIEW
CREATE VIEW VWPSYCHFEMALE
AS
    SELECT Gender, SUM([Psych Admit]) AS [Psych Count]
    FROM SubstanceAbuseProgramme
    WHERE Gender = 'Female'
    GROUP BY Gender
GO

-- To ALTER the data, do this
ALTER VIEW VWPSYCHFEMALE
AS
    SELECT Gender, SUM([Psych Admit]) AS [Psych Count]
    FROM SubstanceAbuseProgramme
    WHERE Gender = 'Female' AND [Psych Admit] != 0
    GROUP BY Gender
GO

-- RUN VWPSYCHFEMALE
SELECT *
FROM VWPSYCHFEMALE
GO

-- Psych Admit by Gender (15)
-- USE UNION TO JOIN VWPSYCHMALE AND VWPSYCHFEMALE
SELECT *
FROM VWPSYCHMALE
UNION
SELECT*
FROM VWPSYCHFEMALE
GO
```
* Psych Admit by Age Range
```SQL
-- Psych Admit by Age Range (Adult)
-- CREATE VIEW
CREATE VIEW VWPSYCHADULT
AS
    SELECT [Age Range], COUNT([Psych Admit]) AS [Adult Count]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Adult' AND [Psych Admit] != 0
    GROUP BY [Age Range]
GO

-- ALTER VIEW
ALTER VIEW VWPSYCHADULT
AS
    SELECT [Age Range], COUNT([Psych Admit]) AS [Psych Count]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Adult' AND [Psych Admit] != 0
    GROUP BY [Age Range]
GO

-- RUN VWPSYCHADULT
SELECT *
FROM VWPSYCHADULT
GO

-- Psych Admit by Age Range (Senior Citizen)
-- CREATE VIEW
CREATE VIEW VWPSYCHSeniorCitizen
AS
    SELECT [Age Range], COUNT([Psych Admit]) AS [Senior Citizen Count]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Senior Citizen' AND [Psych Admit] != 0
    GROUP BY [Age Range]
GO

-- ALTER VIEW
ALTER VIEW VWPSYCHSeniorCitizen
AS
    SELECT [Age Range], COUNT([Psych Admit]) AS [Psych Count]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Senior Citizen' AND [Psych Admit] != 0
    GROUP BY [Age Range]
GO

-- RUN VWPSYCHSeniorCitizen
SELECT *
FROM VWPSYCHSeniorCitizen
GO

-- Psych Admit by Age Range (Teenager)
-- CREATE VIEW
CREATE VIEW VWPSYCHTeenager
AS
    SELECT [Age Range], COUNT([Psych Admit]) AS [Teenager Count]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Teenager' AND [Psych Admit] != 0
    GROUP BY [Age Range]
GO

-- ALTER VIEW
ALTER VIEW VWPSYCHTeenager
AS
    SELECT [Age Range], COUNT([Psych Admit]) AS [Psych Count]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Teenager' AND [Psych Admit] != 0
    GROUP BY [Age Range]
GO

-- RUN VWPSYCHTeenager
SELECT *
FROM VWPSYCHTeenager
GO

-- Psych Admit by Age Range (Young Adult)
-- CREATE VIEW
CREATE VIEW VWPSYCHYoungAdult
AS
    SELECT [Age Range], COUNT([Psych Admit]) AS [Young Adult Count]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Young Adult' AND [Psych Admit] != 0
    GROUP BY [Age Range]
GO

-- ALTER VIEW
ALTER VIEW VWPSYCHYoungAdult
AS
    SELECT [Age Range], COUNT([Psych Admit]) AS [Psych Count]
    FROM SubstanceAbuseProgramme
    WHERE [Age Range] = 'Young Adult' AND [Psych Admit] != 0
    GROUP BY [Age Range]
GO

-- RUN VWPSYCHYoungAdult
SELECT *
FROM VWPSYCHYoungAdult
GO

-- Psych Admit by Age Range (16)
-- JOIN EACH VIEW USING THE UNION SYNTAX
SELECT *
FROM VWPSYCHADULT
UNION
SELECT *
FROM VWPSYCHSeniorCitizen
UNION
SELECT *
FROM VWPSYCHTeenager
UNION
SELECT *
FROM VWPSYCHYoungAdult
GO
```
* Psych Admit by Race Ethnicity
```SQL
-- Psych Admit by Race Ethnicity (African American alone non-Hispanic)
-- CREATE VIEW
CREATE VIEW VWPSYCHAFRICANAMERICAN
AS
    SELECT [Race Ethnicity], COUNT([Psych Admit]) AS [Psych Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'African American alone non-Hispanic' AND [Psych Admit] <> 0
    GROUP BY [Race Ethnicity]
GO

-- RUN VWPSYCHAFRICANAMERICAN
SELECT *
FROM VWPSYCHAFRICANAMERICAN
GO

-- Psych Admit by Race Ethnicity (Hispanic or Latino)
-- CREATE VIEW
CREATE VIEW VWPSYCHHispanicLatino
AS
    SELECT [Race Ethnicity], COUNT([Psych Admit]) AS [Psych Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'Hispanic or Latino' AND [Psych Admit] <> 0
    GROUP BY [Race Ethnicity]
GO

-- RUN VWPSYCHHispanicLatino
SELECT *
FROM VWPSYCHHispanicLatino
GO

-- Psych Admit by Race Ethnicity (Native American)
-- CREATE VIEW
CREATE VIEW VWPSYCHNativeAmerican
AS
    SELECT [Race Ethnicity], COUNT([Psych Admit]) AS [Psych Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'Native American' AND [Psych Admit] <> 0
    GROUP BY [Race Ethnicity]
GO

-- RUN VWPSYCHNativeAmerican
SELECT *
FROM VWPSYCHNativeAmerican
GO

-- Psych Admit by Race Ethnicity (Other)
-- CREATE VIEW
CREATE VIEW VWPSYCHOther
AS
    SELECT [Race Ethnicity], COUNT([Psych Admit]) AS [Psych Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'Other' AND [Psych Admit] <> 0
    GROUP BY [Race Ethnicity]
GO

-- RUN VWPSYCHOther
SELECT *
FROM VWPSYCHOther
GO

-- Psych Admit by Race Ethnicity (White alone non-Hispanic)
-- CREATE VIEW
CREATE VIEW VWPSYCHWhitealone
AS
    SELECT [Race Ethnicity], COUNT([Psych Admit]) AS [Psych Count]
    FROM SubstanceAbuseProgramme
    WHERE [Race Ethnicity] = 'White alone non-Hispanic' AND [Psych Admit] <> 0
    GROUP BY [Race Ethnicity]
GO

-- RUN VWPSYCHWhitealone
SELECT *
FROM VWPSYCHWhitealone

-- Psych Admit by Race Ethnicity (17)
-- JOIN THE VIEWS USING UNION SYNTAX
SELECT *
FROM VWPSYCHAFRICANAMERICAN
UNION
SELECT *
FROM VWPSYCHHispanicLatino
UNION
SELECT *
FROM VWPSYCHNativeAmerican
UNION
SELECT *
FROM VWPSYCHOther
UNION 
SELECT *
FROM VWPSYCHWhitealone
GO
```

* Maximum and Minimum DLA1 and DLA2 each day of each month
```SQL
SELECT DISTINCT 
    [Admission Date], 
    MIN(DLA1) AS [Minimum DLA1],
    MIN(DLA2) AS [Minimum DLA2], 
    MAX(DLA1) AS [Maximum DLA1], 
    MAX(DLA2) AS [Maximum DLA2],
    ROUND(AVG(DLA1), 2) AS [Average DLA1],
    ROUND(AVG(DLA2), 2) AS [Average DLA2]
FROM SubstanceAbuseProgramme
GROUP BY [Admission Date]
GO
```

# Phase 5: Share (Complete Report)
For the purpose of this analysis, I created a 2 page 16:9 dashboard report as specified by the client.

**Page 1:**

![Health-Substance-Abuse-Analysis - Page 1](https://github.com/donaldebube/Health-Substance-Abuse-Analysis/blob/main/Health-Substance-Abuse-Analysis%20Report%20File%20(1).jpg)

**Page 2:**

![Health-Substance-Abuse-Analysis - Page 2](https://github.com/donaldebube/Health-Substance-Abuse-Analysis/blob/main/Health-Substance-Abuse-Analysis%20Report%20File%20(2).jpg)


**For the purpose of verification for the case study, kindly click on the link to go through the live project (dashboard) on the Power BI platform.**

[Health Substance Abuse Analysis Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNzdmODBiN2ItMDcyZi00ZjRkLWEwNWQtZjIzOTlmMDNjNzc2IiwidCI6ImRmODY3OWNkLWE4MGUtNDVkOC05OWFjLWM4M2VkN2ZmOTVhMCJ9&embedImagePlaceholder=true&pageName=ReportSection3f41396d252b6067833a)


# Phase 6: Act

## Findings of the Analysis:

The data provided the following insights based on my analysis of the **SUBSTANCE ABUSE ANALYSIS.**

* Usual Care program accounted for 70.27% of other category in race ethnicity.

* Intervention program had 53 Adult, 51 Young Adult, and 27 Senior Citizen. Usual Care had 201 Adult, 92 Young Adult, and 41 Senior Citizen. Where adult category and total young adult category are positively correlated with each other.

* From the analysis, we can see that more adults, young adults and senior citizens opt for the Usual Care program, rather than the Intervention program, where Usual Care accounted for 79.13% of the adult category.

* The Adult category of the Psych Admits was the highest at 116, followed by Young Adult, Senior Citizen, and Teenager.

* The analysis also shows that Psych Admit for Male Patients (195) was higher than that of Female Patients (99).

* At 95, Depression accounted for 61.02% for male, which was higher than Trauma which was the lowest for male at 59. 

* From the analysis, we can see that more adults are depressed with regards to other age categories. For adults, depression accounted for 32.68%.

* Further analysis shows that depression at 48 had the highest value for the white alone category and was 118.18% higher than trauma, which had the lowest value for the white alone category at 22.

* Opioid was consumed by 34.67% of Male.

* Alcohol accounted for 32.68% of the adult category.

* Alcohol accounted for 41.18% of Native American.
