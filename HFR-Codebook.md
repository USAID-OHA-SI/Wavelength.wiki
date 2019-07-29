| Variable Name     | Variable Label                                               | Acceptable Inputs                                                                       |
|-------------------|--------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| operatingunit     | Operating Unit name                                          | OU name as it appears in DATIM                                                          |
| fundingagency     | Funding Agency                                               | Funding Agency as it appears in DATIM, should only be USAID                             |
| date              | HFR Week Start Date                                          | see the HFR reporting period calendar foracceptable dates (Mondays), format: YYYY-MM-DD |
| fy                | Fiscal Year                                                  | reporting fiscal year, format: YYYY                                                     |
| hfr_pd            | HFR Reporting Period                                         | see the HFR reporting period calendar for numbering                                     |
| snu1              | OU defined Sub-National Unit (SNU), 1 level below country    | SNU name as it appears in DATIM                                                         |
| psnu              | OU defined Priority Sub-National Unit (PSNU)                 | PSNU name as it appears in DATIM                                                        |
| community         | OU defined community geographic level                        | Community name as it appears in DATIM                                                   |
| facility          | OU defined facility geographic level                         | Facility name as it appears in DATIM                                                    |
| orgunituid        | Organizational Unit Unique Identifier (UID)                  | Community/Facility UID as it appears in DATIM                                           |
| partner           | Implementing partner (IP) name                               | IP name, preferably as it appears in DATIM                                              |
| mechanismid       | Implementing mechanism ID                                    | Implementing mechanism ID as it appears in DATIM; numbers only, XXXXX                   |
| reporting_freq    | HFR reporting frequency                                      | Weekly/Monthly                                                                          |
| indicator         | HFR indicators                                               | HTS_TST, HTS_TST_POS, TX_NEW, PrEP_NEW, VMMC_CIRC, TX_CURR, TX_MMD                      |
| disaggregate      | HFR disaggregate type                                        | Age/Sex or Period (if Age/Sex or Period does not exist, Total Numerator)                |
| agecoarse         | Coarse Age disaggregates                                     | <15, 15+, Unknown Age                                                                   |
| agesemifine       | Semi Fine Age disaggregate                                   | <01, 01-09, 10-14, 15-19, 20-24, 25-29, 30-34, 35-39, 40-49, 50+                        |
| sex               | Sex disaggregate                                             | Female, Male, Unknown Sex                                                               |
| modality          | HTS Modality disaggregate                                    | Not required, testing modality                                                          |
| otherdisaggregate | Other disaggregate not defined in the specific disaggregates | for Period: 1 month, 2, months, 3 months, 4-5 months, 6 months or more                  |
| resultstatus      | HIV status disaggregate                                      | Positive, Negative                                                                      |
| val               | HFR value reported for a given date                          | [positive number]                                                                       |