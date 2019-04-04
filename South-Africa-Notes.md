## Overall
 - Collect a combo of daily, weekly, and bi-weekly data (see below for list)
 - Each partner has their own file (on Google Drive), which is has tabs for each indicator & wide by date

## Standardization Notes and Questions
 - only importing a handful of indicators: HTS_TST_POS, TX_NEW, TX_NEW_SAMEDAY, cLTFU, uLTFU, TX_CURR_28 
 - readjusting geography, snu1 = Province, pnsu = District, community = `Sub-district`
 - dropping TIER and Siyenza Sites
 - added OU
 - added FY and month
 - added Total Numerator disaggregate

## Available indicators & frequency
Data   code | Description | Frequency
-- | -- | --
HTS_TST_POS | # of positive tests | Daily
HTS_TST_POS_Extended | # of positive tests during   extended hours  (subset of HTS_TST_POS) | Daily
HTS_TST_POS_IP | # of positive tests done by IP   staff. (subset of HTS_TST_POS) | Daily
TX_NEW | # of new ART initiations | Daily
TX_NEW_SAMEDAY | # of new initiations on the same   day as test. (subset of TX_NEW) | Daily
TX_NEW__Extended | # of new ART initiations done   during extended hours (subset of TX_NEW) | Daily
TX_NEW_IP | # of new initiations done by IP   staff. (subset of TX_NEW) | Daily
EARLYMISSED | # patients who have not honoured   their appointment in 2-3 weeks | Weekly
LATEMISSED | # patients who have not honoured   their appointment in 2-3 months | Weekly
uLTFU | # of unconfirmed Loss to follow   up that week. | Weekly
cLTFU | Confirmed Loss to Follow-up | Weekly
TPT intitiated | Measure of all ART clients that   started IPT within the reporting period | Weekly
CURR_DATA | # of data quality corrections   done at sites that resulted in an increase in TX_CURR | Weekly
CURR_BTC | # patient tracing that resulted in an increase in TX_CURR | Weekly
TX_CURR_28 | TX_CURR using 28 day period | Bi-weekly
TX_CURR_90 | TX_CURR using 90 day period | Bi-weekly
CCMDD_PUP_assessed | Number of CCMDD Pick Up Points   assessed in the repoting period | Weekly
CCMDD_PUP_submitted | Number of CCMDD Pick Up Point   applications submitted in the repoting period | Weekly
CCMDD_PUP_approved | Number of CCMDD Pick Up Points   approved in the repoting period | Weekly