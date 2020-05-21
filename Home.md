# Data Sources
Through examination of the contained files within the repository the following data sources have been identified:

|**File**|**Description**|**Source**|
|---|---|---|
|`covidm/data/structure_UK.rds`| Dataframe is created from the UK Mid Year Estimates 2019<br/> (2020 LAD Codes)</br> spreadsheet (sheet: 'MYE2-Persons'), <br/>_Office for National Statistics_|[.xls](https://www.ons.gov.uk/file?uri=%2fpeoplepopulationandcommunity%2fpopulationandmigration%2fpopulationestimates%2fdatasets%2fpopulationestimatesforukenglandandwalesscotlandandnorthernireland%2fmid2019april2020localauthoritydistrictcodes/ukmidyearestimates20192020ladcodes.xls)|
|`covidm/data/wpp2019_pop2020.rds`|World population data taken from the World Population Prospects 2019|Female [.xlsx ](https://population.un.org/wpp/Download/Files/1_Indicators%20(Standard)/EXCEL_FILES/1_Population/WPP2019_POP_F07_3_POPULATION_BY_AGE_FEMALE.xlsx)<br/>Male [.xlsx ](https://population.un.org/wpp/Download/Files/1_Indicators%20(Standard)/EXCEL_FILES/1_Population/WPP2019_POP_F07_2_POPULATION_BY_AGE_MALE.xlsx)|

# Parameters

|**Parameter**|**Description**|**Value**|**Source**|**Comments**|
|:---:|---|---|---|---|
|<img src="https://render.githubusercontent.com/render/math?math=d_E"> | Latent period | ![\Gamma(\mu=4.0,k=4)](https://render.githubusercontent.com/render/math?math=%5CGamma(%5Cmu%3D4.0%2Ck%3D4)) | [2][3] | Stated in Table S1 in Paper [1] | 
|<img src="https://render.githubusercontent.com/render/math?math=d_P"> | Pre-Clinical Infectiousness Duration | ![\Gamma(\mu=1.5,k=4)](https://render.githubusercontent.com/render/math?math=%5CGamma(%5Cmu%3D1.5%2Ck%3D4)) | X | Stated in Table S1 in Paper [1] |
|<img src="https://render.githubusercontent.com/render/math?math=d_C"> | Clinical Infectiousness Duration | ![\Gamma(\mu=3.5,k=4)](https://render.githubusercontent.com/render/math?math=%5CGamma(%5Cmu%3D3.5%2Ck%3D4)) | X | Stated in Table S1 in Paper [1] |
|<img src="https://render.githubusercontent.com/render/math?math=d_S"> | Subclinical Infectiousness Duration | ![\Gamma(\mu=5.0,k=4)](https://render.githubusercontent.com/render/math?math=%5CGamma(%5Cmu%3D5.0%2Ck%3D4)) | X | Stated in Table S1 in Paper [1] |

## References
1. [_The effect of non-pharmaceutical interventions on COVID-19 cases, deaths and demand for hospital services in the UK: a modelling study_, N. G. Davies et. al, 2020](https://cmmid.github.io/topics/covid19/uk-scenario-modelling.html), Table S1, pg. 23

2. _Early Transmission Dynamics in Wuhan China, of Novel Coronavirus-Infected Pneumonia_, L. Q. Guan et. al., 2020, N Engl J Med. 2020;382: 1199-1207.

3. _Epidemiology and Transmission of COVID-19 in Shenzhen China: Analysis of 391 cases and 1,286 of their close contacts_, medRxiv. 2020;2020.03.03.20028423.

4. _Serial interval of novel coronavirus (2019-nCoV) infections_, medRxiv. 2020; 2020.02.03.20019497