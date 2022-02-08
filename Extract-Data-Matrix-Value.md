# GS1 specifications
[GS1 General Specifications](https://gs1go2.azureedge.net/cdn/ff/anGYyA0tjGnAKfVZnVnt_sUznX6Wlkm_mUPNFBELYy0/1635150541/public/2021-07/gs1_general_specifications.pdf)

[GS1 Data Matrix Guideline](https://www.gs1.org/docs/barcodes/GS1_DataMatrix_Guideline.pdf)
# Usage
`d2:extractDataMatrixValue( <gs1Key>, <gs1Value> )`

|Parameter|Supported values|
|---------|----------------|
|gs1Key[^1]   |A string of any application identifier (ai) from figure 3.2-1 in the GS1 General Specification doc.<br>Any of the GS1 data matrix string keys[^2] |
|gs1Value|GS1 formatted string (Hardcoded, rule variable or rule expression)|

[^1]: Data Matrix specific identifiers as seen in table 2-1 in GS1 Data Matrix Standard doc have been coded to allow both the numeric and named key.

[^2]: gtin, lot number, batch number, production date, best before date, expiration date, serial number

## Usage example
Given the value `]d20108470006991541211008199619525610DXB200517220228`
|gs1Key|value returned|
|-----|-----|
|01|08470006991541|
|gtin|08470006991541|
|serial number|10081996195256|
|best before date|empty string|

# Code in the rule engine