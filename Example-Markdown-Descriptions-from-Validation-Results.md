### E3000 Description
* Any 'unique identifier' may **not** be used in more than one record within a small business lending application register.

### E0001 Description
* 'Unique identifier' must be at least 21 characters in length and at most 45 characters in length.

### E0002 Description
* 'Unique identifier' may contain any combination of numbers and/or uppercase letters (i.e., 0-9 and A-Z), and must **not** contain any other characters.

### W0003 Description
* The first 20 characters of the 'unique identifier' should match the Legal Entity Identifier (LEI) for the financial institution.

### E0020 Description
* 'Application date' must be a real calendar date using YYYYMMDD format.

### E0040 Description
* 'Application method' must equal 1, 2, 3, or 4.

### E0060 Description
* 'Application recipient' must equal 1 or 2.

### E0080 Description
* 'Credit product' must equal 1, 2, 3, 4, 5, 6, 7, 8, 977, or 988.

### E0100 Description
* 'Free-form text field for other credit products' must **not** exceed 300 characters in length.

### E2000 Description
* When 'credit product' does **not** equal 977 (other), 'free-form text field for other credit products' must be blank.
* When 'credit product' equals 977, 'free-form text field for other credit products' must **not** be blank.


### E0120 Description
* Each value in 'type of guarantee' (separated by semicolons) must equal 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 977, or 999.

### E0121 Description
* 'Type of guarantee' must contain at least one and at most five values, separated by semicolons.

### W0123 Description
* 'Type of guarantee' should **not** contain duplicated values.

### W0122 Description
* When 'type of guarantee' contains 999 (no guarantee), 'type of guarantee' should **not** contain more than one value.

### E0140 Description
* 'Free-form text field for other guarantee' must **not** exceed 300 characters in length.

### E2001 Description
* When 'type of guarantee' does **not** contain 977 (other), 'free-form text field for other guarantee' must be blank.
* When 'type of guarantee' contains 977, 'free-form text field for other guarantee' must **not** be blank."


### W2002 Description
* 'Type of guarantee' and 'free-form text field for other guarantee' combined should **not** contain more than five values. Code 977 (other), within 'type of guarantee', does **not** count toward the maximum number of values for the purpose of this validation check.

### E0160 Description
* 'Loan term: NA/NP flag' must equal 900, 988, or 999.

### E2003 Description
* When 'credit product' equals 1 (term loan - unsecured) or 2 (term loan - secured), 'loan term: NA/NP flag' must **not** equal 999 (not applicable).
* When 'credit product' equals 988 (not provided by applicant and otherwise undetermined), 'loan term: NA/NP flag' must equal 999.


### E0180 Description
* When present, 'loan term' must be a whole number.

### E2004 Description
"* When 'loan term: NA/NP flag' does **not** equal 900 (applicable and reported), 'loan term' must be blank.
* When 'loan term: NA/NP flag' equals 900, 'loan term' must **not** be blank.


### E0181 Description
* When present, 'loan term' must be greater than or equal to 1.

### W0182 Description
* When present, 'loan term' should be less than 1200 (100 years).

### E0200 Description
* Each value in 'credit purpose' (separated by semicolons) must equal 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 977, 988, or 999.

### E0201 Description
* 'Credit purpose' must contain at least one and at most three values, separated by semicolons.

### W0202 Description
* When 'credit purpose' contains 988 (not provided by applicant and otherwise undetermined) or 999 (not applicable), 'credit purpose' should **not** contain more than one value.

### W0203 Description
* 'Credit purpose' should **not** contain duplicated values.

### E0220 Description
* 'Free-form text field for other credit purpose' must **not** exceed 300 characters in length.

### E2005 Description
* When 'credit purpose' does **not** contain 977 (other), 'free-form text field for other credit purpose' must be blank.
* When 'credit purpose' contains 977 (other), 'free-form text field for other credit purpose' must **not** be blank."


### W2006 Description
* 'Credit purpose' and 'free-form text field for other credit purpose' combined should **not** contain more than three values. Code 977 (other), within 'credit purpose', does **not** count toward the maximum number of values for the purpose of this validation check.

### E0240 Description
* 'Amount applied For: NA/NP flag' must equal 900, 988, or 999.

### E0260 Description
* When present, 'amount applied for' must be a numeric value.

### E2007 Description
* When 'amount applied for: NA/NP flag' does **not** equal 900 (applicable and reported), 'amount applied for' must be blank.
* When 'amount applied for: NA/NP flag' equals 900, 'amount applied for' must **not** be blank.


### E0261 Description
* When present, 'amount applied for' must be greater than 0.

### E0280 Description
* When present, 'amount approved or originated' must be a numeric value.

### E0281 Description
* When present, 'amount approved or originated' must be greater than 0.

### E2008 Description
* When 'action taken' does **not** equal 1 (originated) or 2 (approved but not accepted), 'amount approved or originated' must be blank.
* When 'action taken' equals 1 or 2, 'amount approved or originated' must **not** be blank.


### E0300 Description
* 'Action taken' must equal 1, 2, 3, 4, or 5.

### E2014 Description
When 'action taken' equals 3 (denied), 4 (withdrawn by applicant), or 5 (incomplete), the following fields must all equal 999 (not applicable):
* 'Interest rate type'
* 'MCA/sales-based: additional cost for merchant cash advances or other sales-based financing: NA flag'
* 'Prepayment penalty could be imposed'
* 'Prepayment penalty exists'

And the following fields must all be blank:

* 'Total origination charges'
* 'Amount of total broker fees'
* 'Initial annual charges'


### E2015 Description
When 'action taken' equals 1 (originated) or 2 (approved but not accepted), the following fields all must **not** be blank:
* 'Total origination charges'
* 'Amount of total broker fees'
* 'Initial annual charges'

And the following fields must **not** equal 999 (not applicable):

* 'Prepayment penalty could be imposed'
* 'Prepayment penalty exists'"


### E0320 Description
* 'Action taken date' must be a real calendar date using YYYYMMDD format.

### E0321 Description
* The date indicated by 'action taken date' must occur within the current reporting period: October 1, 2024 to December 31, 2024.

### E2009 Description
* The date indicated by 'action taken date' must occur on or after 'application date'.

### W2010 Description
* The date indicated by 'application date' should generally be less than two years (730 days) before 'action taken date'.

### E0340 Description
* Each value in 'denial reason(s)' (separated by semicolons) must equal 1, 2, 3, 4, 5, 6, 7, 8, 9, 977, or 999.

### E0341 Description
* 'Denial reason(s)' must contain at least one and at most four values, separated by semicolons.

### E2011 Description
* When 'action taken' equals 3, 'denial reason(s)' must **not** contain 999.
* When 'action taken' does **not** equal 3 (denied), 'denial reason(s)' must equal 999 (not applicable).


### W0340 Description
* When 'denial reason(s)' contains 999 (not applicable), 'denial reason(s)' should **not** contain more than one value.

### W0341 Description
* 'Denial reason(s)' should **not** contain duplicated values.

### E0360 Description
* 'Free-form text field for other denial reason(s)' must **not** exceed 300 characters in length.

### E2012 Description
* When 'denial reason(s)' does **not** contain 977 (other), field 'free-form text field for other denial reason(s)' must be blank.
* When 'denial reason(s)' contains 977, 'free-form text field for other denial reason(s)' must **not** be blank.


### W2013 Description
* 'Denial reason(s)' and 'free-form text field for other denial reason(s)' combined should **not** contain more than four values. Code 977 (other), within 'Denial reason(s)', does **not** count toward the maximum number of values for the purpose of this validation check.

### E0380 Description
* 'Interest rate type' must equal 1, 2, 3, 4, 5, 6, or 999.

### E0400 Description
* When present, 'adjustable rate transaction: initial rate period' must be a whole number.

### E2016 Description
* When 'interest rate type' does **not** equal 3 (initial rate period > 12 months, adjustable interest),                         4 (initial rate period > 12 months, fixed interest), 5 (initial rate period <= 12 months, adjustable interest),                         or 6 (initial rate period <= 12 months, fixed interest), 'initial rate period' must be blank.
* When 'interest rate type' equals 3, 4, 5, or 6, 'initial rate period' must **not** be blank.


### E0401 Description
* When present, 'adjustable rate transaction: initial rate period' must be greater than 0.

### E0420 Description
* When present, 'fixed rate: interest rate' must be a numeric value.

### E2017 Description
* When 'interest rate type' does **not** equal 2 (fixed interest rate, no initial rate period),                         4 (initial rate period > 12 months, fixed interest rate), or 6 (initial rate period <= 12 months, fixed                         interest rate), 'fixed rate: interest rate' must be blank.
* When 'interest rate type' equals 2, 4, or 6, 'fixed rate: interest rate' must **not** be blank.


### W0420 Description
* When present, 'fixed rate: interest rate' should generally be greater than 0.1.

### E0440 Description
* When present, 'adjustable rate transaction: margin' must be a numeric value.

### E2018 Description
* When 'interest rate type' does **not** equal 1 (adjustable interest rate, no initial rate period),                         3 (initial rate period > 12 months, adjustable interest rate), or 5 (initial rate period <= 12 months, adjustable                         interest rate), 'adjustable rate transaction: margin' must be blank.
* When 'interest rate type' equals 1, 3, or 5, 'adjustable rate transaction: margin' must **not** be blank.


### W0441 Description
* When present, 'adjustable rate transaction: margin' should generally be greater than 0.1.

### E0460 Description
* 'Adjustable rate transaction: index name' must equal 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 977, or 999.

### E2019 Description
* When 'interest rate type' does **not** equal 1 (adjustable interest rate, no initial rate period), 3 (initial rate period > 12                         months, adjustable interest rate), or 5 (initial rate period <= 12 months, adjustable interest rate), 'adjustable                         rate transaction: index name' must equal 999.
* When 'interest rate type' equals 1, 3, or 5, 'adjustable rate transaction: index name' must **not** equal 999.


### E0480 Description
* 'Adjustable rate transaction: index name: other' must **not** exceed 300 characters in length.

### E2020 Description
* When 'adjustable rate transaction: index name' does **not** equal 977 (other), 'adjustable rate transaction: index name: other'                         must be blank.
* When 'adjustable rate transaction: index name' equals 977, 'adjustable rate transaction: index name: other' must **not** be blank.


### E0500 Description
* When present, 'adjustable rate transaction: index value' must be a numeric value.

### E2021 Description
* When 'interest rate type' does **not** equal 1 (adjustable interest rate, no initial rate period),                         or 3 (initial rate period > 12 months, adjustable interest rate), 'adjustable rate transaction: index value'                         must be blank.
* When 'interest rate type' equals 1 or 3, 'adjustable rate transaction: index value' must **not** be blank.


### E0520 Description
* When present, 'total origination charges' must be a numeric value.

### E0540 Description
* When present, 'amount of total broker fees' must be a numeric value.

### E0560 Description
* When present, 'initial annual charges' must be a numeric value.

### E0580 Description
* 'MCA/sales-based: additional cost for merchant cash advances or other sales-based financing: NA flag' must equal 900 or 999.

### E2022 Description
* When 'credit product' does **not** equal 7 (merchant cash advance), 8 (other sales-based financing transaction) or 977 (other), 'MCA/sales-based: additional cost for merchant cash advances or other sales-based financing: NA flag' must be 999 (not applicable).

### E0600 Description
* When present, 'MCA/sales-based: additional cost for merchant cash advances or other sales-based financing' must be a numeric value.

### E2023 Description
* When 'MCA/sales-based: additional cost for merchant cash advances or other sales-based financing: NA flag'                         does **not** equal 900 (applicable), 'MCA/sales-based: additional cost for merchant cash advances or other                         sales-based financing' must be blank.
* When 'MCA/sales-based: additional cost for merchant cash advances or other sales-based financing: NA flag'                         equals 900, 'MCA/sales-based: additional cost for merchant cash advances or other sales-based financing' must **not** be blank.


### E0620 Description
* Prepayment penalty could be imposed' must equal 1, 2, or 999.

### E0640 Description
* 'Prepayment penalty exists' must equal 1, 2, or 999.

### E0660 Description
* 'Census tract: type of address' must equal 1, 2, 3, or 988.

### E0680 Description
* When present, 'census tract: tract number' must be a GEOID with exactly 11 digits.

### E2024 Description
* When 'census tract: type of address' equals 988 (not provided by applicant and otherwise undetermined),                         'census tract: tract number' must be blank. 
* When 'census tract: type of address' equals 1 (address or location where the loan proceeds will principally                         be applied), 2 (address or location of borrower's main office or headquarters), or 3 (another address or                         location associated with the applicant), 'census tract: tract number' must **not** be blank.


### W0680 Description
* When present, 'census tract: tract number' should be a valid census tract GEOID as defined by the U.S. Census Bureau.

### E0700 Description
* 'Gross annual revenue: NP flag' must equal 900 or 988.

### E0720 Description
* When present, 'gross annual revenue' must be a numeric value.

### E2025 Description
* When 'gross annual revenue: NP flag' does **not** equal 900 (reported), 'gross annual revenue' must be blank.
* When 'gross annual revenue: NP flag' equals 900, 'gross annual revenue' must **not** be blank.


### E0740 Description
* 'North American Industry Classification System (NAICS) code: NP flag' must equal 900 or 988.

### E0761 Description
* 'North American Industry Classification System (NAICS) code' may only contain numeric characters.

### E0760 Description
* When present, 'North American Industry Classification System (NAICS) code' must be three digits in length.

### W0762 Description
* When present, 'North American Industry Classification System (NAICS) code' should be a valid NAICS code.

### E2026 Description
* When 'North American Industry Classification System (NAICS) code: NP flag' does **not** equal 900 (reported),                         'North American Industry Classification System (NAICS) code' must be blank.
* When 'North American Industry Classification System (NAICS) code: NP flag' equals 900, 'North American Industry                         Classification System (NAICS) code' must **not** be blank.


### E0780 Description
* 'Number of workers' must equal 1, 2, 3, 4, 5, 6, 7, 8, 9, or 988.

### E0800 Description
* 'Time in business: type of response' must equal 1, 2, 3, or 988.

### E0820 Description
* When present, 'time in business' must be a whole number.

### E0821 Description
* When present, 'time in business' must be greater than or equal to 0.

### E2027 Description
* When 'time in business: type of response' does **not** equal 1 (the number of years an applicant has been                         in business is collected or obtained by the financial institution), 'time in business' must be blank.
* When 'time in business: type of response' equals 1, 'time in business' must **not** be blank.


### E0840 Description
* Each value in 'business ownership status' (separated by semicolons) must equal 1, 2, 3, 955, 966, or 988.

### E0841 Description
* 'Business ownership status' must contain at least one value.

### W0842 Description
* 'Business ownership status' should **not** contain duplicated values.

### W0843 Description
* When 'business ownership status' contains 966 (the applicant responded that they did not wish to provide this information) or 988 (not provided by applicant), 'business ownership status' should **not** contain more than one value.

### E0860 Description
* 'Number of principal owners: NP flag' must equal 900 or 988.

### W2035 Description
* When 'number of principal owners' equals 0 or is blank, demographic fields for principal owners 1, 2, 3, and 4 should be blank.

### W2036 Description
* When 'number of principal owners' equals 1, 'ethnicity of principal owner 1', 'race of principal owner 1',                         and 'sex/gender of principal owner 1: NP flag' should **not** be blank.
* Demographic fields for principal owners 2, 3, and 4 should be blank.


### W2037 Description
* When 'number of principal owners' equals 2, 'ethnicity of principal owner 1 and 2',                         'race of principal owner 1 and 2', and 'sex/gender of principal owner 1 and 2:                         NP flag' should **not** be blank.
* Demographic fields for principal owners 3 and 4 should be blank.


### W2038 Description
* When 'number of principal owners' equals 3, 'ethnicity of principal owner 1, 2, and 3',                         'race of principal owner 1, 2, and 3', and 'sex/gender of principal owner 1, 2,                         and 3: NP flag' should **not** be blank.
* Demographic fields for principal owner 4 should be blank.


### W2039 Description
* When 'number of principal owners' equals 4, 'ethnicity of principal owner 1, 2, 3, and 4',                         'race of principal owner 1, 2, 3, and 4', and 'sex/gender of principal owner 1, 2, 3, and 4: NP flag'                         should **not** be blank.


### E0880 Description
* When present, 'number of principal owners' must equal 0, 1, 2, 3, or 4.

### E2028 Description
* When 'number of principal owners: NP flag' does **not** equal 900 (reported), 'number of principal owners' must be blank.
* When 'number of principal owners: NP flag' equals 900, 'number of principal owners' must **not** be blank."


### E0900 Description
* When present, each value in 'ethnicity of principal owner 1' (separated by semicolons) must equal 1, 11, 12, 13, 14, 2, 966, 977, or 988.

### W0901 Description
* 'Ethnicity of principal owner 1' should **not** contain duplicated values.

### W0902 Description
* When 'ethnicity of principal owner 1' contains 966 (the applicant responded that they did not wish to provide this information) or 988 (not provided by applicant), 'ethnicity of principal owner: 1' should **not** contain more than one value.

### E0920 Description
* 'Ethnicity of principal owner 1: free-form text field for other Hispanic or Latino' must **not** exceed 300 characters in length.

### E2040 Description
* When 'ethnicity of principal owner 1' does **not** contain 977 (the applicant responded in the                         free-form text field), 'ethnicity of principal owner 1: free-form text field for other Hispanic                         or Latino' must be blank.
* When 'ethnicity of principal owner 1' contains 977, 'ethnicity of principal owner 1: free-form                         text field for other Hispanic or Latino' must **not** be blank.


### E0940 Description
* When present, each value in 'race of principal owner 1' (separated by semicolons) must equal 1, 2, 21, 22, 23, 24, 25, 26, 27, 3, 31, 32, 33, 34, 35, 36, 37, 4, 41, 42, 43, 44, 5, 966, 971, 972, 973, 974, or 988.

### W0941 Description
* 'Race of principal owner 1' should **not** contain duplicated values.

### W0942 Description
* When 'race of principal owner 1' contains 966 (the applicant responded that they did not wish to provide this information) or 988 (not provided by applicant), 'race of principal owner: 1' should **not** contain more than one value.

### E0960 Description
* 'Race of principal owner 1: free-form text field for American Indian or Alaska Native Enrolled or Principal Tribe' must **not** exceed 300 characters in length.

### E2060 Description
* When 'race of principal owner 1' does **not** contain 971 (the applicant responded in                         the free-form text field for American Indian or Alaska Native Enrolled or Principal Tribe),                         'race of principal owner 1: free-form text field for American Indian or Alaska Native                         Enrolled or Principal Tribe' must be blank.
* When 'race of principal owner 1' contains 971, 'race of principal owner 1: free-form text field                         for American Indian or Alaska Native Enrolled or Principal Tribe' must **not** be blank.


### E0980 Description
* 'Race of principal owner 1: free-form text field for other Asian' must **not** exceed 300 characters in length.

### E2080 Description
* When 'race of principal owner 1' does **not** contain 972 (the applicant responded in the free-form text                         field for other Asian race), 'race of principal owner 1: free-form text field for other Asian' must be blank.
* When 'race of principal owner 1' contains 972, 'race of principal owner 1: free-form text field                         for other Asian' must **not** be blank.


### E1000 Description
* 'Race of principal owner 1: free-form text field for other Black or African American' must **not** exceed 300 characters in length.

### E2100 Description
* When 'race of principal owner 1' does **not** contain 973 (the applicant responded in the free-form text field                         for other Black or African race), 'race of principal owner 1: free-form text field for other Black or African                         American' must be blank.
* When 'race of principal owner 1' contains 973, 'race of principal owner 1: free-form text field for other                         Black or African American' must **not** be blank.


### E1020 Description
* 'Race of principal owner 1: free-form text field for other Pacific Islander race' must **not** exceed 300 characters in length.

### E2120 Description
* When 'race of principal owner 1' does **not** contain 974 (the applicant responded in the free-form text field                         for other Pacific Islander race), 'race of principal owner 1: free-form text field for other Pacific Islander                         race' must be blank.
* When 'race of principal owner 1' contains 974, 'Race of Principal Owner 1: Free-form Text Field for Other                         Pacific Islander race' must **not** be blank."


### E1040 Description
* When present, 'sex/gender of principal owner 1: NP flag' must equal 1, 966, or 988.

### E1060 Description
* 'Sex/gender of principal owner 1: free-form text field for self-identified sex/gender' must **not** exceed 300 characters in length.

### E2140 Description
* When 'sex/gender of principal owner 1: NP flag' does **not** equal 1 (the applicant responded in the                         free-form text field), 'sex/gender of principal owner 1: free-form text field for self-identified                         sex/gender' must be blank.
* When 'sex/gender of principal owner 1: NP flag' equals 1, 'sex/gender of principal owner 1: free-form                         text field for self-identified sex/gender' must **not** be blank.


### E1080 Description
* When present, each value in 'ethnicity of principal owner 2' (separated by semicolons) must equal 1, 11, 12, 13, 14, 2, 966, 977, or 988.

### W1081 Description
* 'Ethnicity of principal owner 2' should **not** contain duplicated values.

### W1082 Description
* When 'ethnicity of principal owner 2' contains 966 (the applicant responded that they did not wish to provide this information) or 988 (not provided by applicant), 'ethnicity of principal owner: 2' should **not** contain more than one value.

### E1100 Description
* 'Ethnicity of principal owner 2: free-form text field for other Hispanic or Latino' must **not** exceed 300 characters in length.

### E2041 Description
* When 'ethnicity of principal owner 2' does **not** contain 977 (the applicant responded in the                         free-form text field), 'ethnicity of principal owner 2: free-form text field for other Hispanic                         or Latino' must be blank.
* When 'ethnicity of principal owner 2' contains 977, 'ethnicity of principal owner 2: free-form                         text field for other Hispanic or Latino' must **not** be blank.


### E1120 Description
* When present, each value in 'race of principal owner 2' (separated by semicolons) must equal 1, 2, 21, 22, 23, 24, 25, 26, 27, 3, 31, 32, 33, 34, 35, 36, 37, 4, 41, 42, 43, 44, 5, 966, 971, 972, 973, 974, or 988.

### W1121 Description
* 'Race of principal owner 2' should **not** contain duplicated values.

### W1122 Description
* When 'race of principal owner 2' contains 966 (the applicant responded that they did not wish to provide this information) or 988 (not provided by applicant), 'race of principal owner: 2' should **not** contain more than one value.

### E1140 Description
* 'Race of principal owner 2: free-form text field for American Indian or Alaska Native Enrolled or Principal Tribe' must **not** exceed 300 characters in length.

### E2061 Description
* When 'race of principal owner 2' does **not** contain 971 (the applicant responded in                         the free-form text field for American Indian or Alaska Native Enrolled or Principal Tribe),                         'race of principal owner 2: free-form text field for American Indian or Alaska Native Enrolled                         or Principal Tribe' must be blank.
* When 'race of principal owner 2' contains 971, 'race of principal owner 2: free-form text field                         for American Indian or Alaska Native Enrolled or Principal Tribe' must **not** be blank.


### E1160 Description
* 'Race of principal owner 2: free-form text field for other Asian' must **not** exceed 300 characters in length.

### E2081 Description
* When 'race of principal owner 2' does **not** contain 972 (the applicant responded in the free-form text                         field for other Asian race), 'race of principal owner 2: free-form text field for other Asian' must be blank.
* When 'race of principal owner 2' contains 972, 'race of principal owner 2: free-form text field for other                         Asian' must **not** be blank."


### E1180 Description
* 'Race of principal owner 2: free-form text field for other Black or African American' must **not** exceed 300 characters in length.

### E2101 Description
* When 'race of principal owner 2' does **not** contain 973 (the applicant responded in the free-form text field                         for other Black or African race), 'race of principal owner 2: free-form text field for other Black or African                         American' must be blank.
* When 'race of principal owner 2' contains 973, 'race of principal owner 2: free-form text field for other                         Black or African American' must **not** be blank.


### E1200 Description
* 'Race of principal owner 2: free-form text field for other Pacific Islander race' must **not** exceed 300 characters in length.

### E2121 Description
* When 'race of principal owner 2' does **not** contain 974 (the applicant responded in the                         free-form text field for other Pacific Islander race), 'race of principal owner 2: free-form                         text field for other Pacific Islander race' must be blank.
* When 'race of principal owner 2' contains 974, 'Race of Principal Owner 2: Free-form Text                         Field for Other Pacific Islander race' must **not** be blank.


### E1220 Description
* When present, 'sex/gender of principal owner 2: NP flag' must equal 1, 966, or 988.

### E1240 Description
* 'Sex/gender of principal owner 2: free-form text field for self-identified sex/gender' must **not** exceed 300 characters in length.

### E2141 Description
* When 'sex/gender of principal owner 2: NP flag' does **not** equal 1 (the applicant responded in the                         free-form text field), 'sex/gender of principal owner 2: free-form text field for self-identified sex/gender'                         must be blank.
* When 'sex/gender of principal owner 2: NP flag' equals 1, 'sex/gender of principal owner 2: free-form text                         field for self-identified sex/gender' must **not** be blank.


### E1260 Description
* When present, each value in 'ethnicity of principal owner 3' (separated by semicolons) must equal 1, 11, 12, 13, 14, 2, 966, 977, or 988.

### W1261 Description
* 'Ethnicity of principal owner 3' should **not** contain duplicated values.

### W1262 Description
* When 'ethnicity of principal owner 3' contains 966 (the applicant responded that they did not wish to provide this information) or 988 (not provided by applicant), 'ethnicity of principal owner: 3' should **not** contain more than one value.

### E1280 Description
* 'Ethnicity of principal owner 3: free-form text field for other Hispanic or Latino' must **not** exceed 300 characters in length.

### E2042 Description
* When 'ethnicity of principal owner 3' does not contain 977 (the applicant responded in the                         free-form text field), 'ethnicity of principal owner 3: free-form text field for other Hispanic                         or Latino' must be blank.
* When 'ethnicity of principal owner 3' contains 977, 'ethnicity of principal owner 3: free-form                         text field for other Hispanic or Latino' must **not** be blank.


### E1300 Description
* When present, each value in 'race of principal owner 3' (separated by semicolons) must equal 1, 2, 21, 22, 23, 24, 25, 26, 27, 3, 31, 32, 33, 34, 35, 36, 37, 4, 41, 42, 43, 44, 5, 966, 971, 972, 973, 974, or 988.

### W1301 Description
* 'Race of principal owner 3' should **not** contain duplicated values.

### W1302 Description
* When 'race of principal owner 3' contains 966 (the applicant responded that they did not wish to provide this information) or 988 (not provided by applicant), 'race of principal owner: 3' should **not** contain more than one value.

### E1320 Description
* 'Race of principal owner 3: free-form text field for American Indian or Alaska Native Enrolled or Principal Tribe' must **not** exceed 300 characters in length.

### E2062 Description
* When 'race of principal owner 3' does **not** contain 971 (the applicant responded in                         the free-form text field for American Indian or Alaska Native Enrolled or Principal Tribe),                         'race of principal owner 3: free-form text field for American Indian or Alaska Native                         Enrolled or Principal Tribe' must be blank.
* When 'race of principal owner 3' contains 971, 'race of principal owner 3: free-form text                         field for American Indian or Alaska Native Enrolled or Principal Tribe' must **not** be blank."


### E1340 Description
* 'Race of principal owner 3: free-form text field for other Asian' must **not** exceed 300 characters in length.

### E2082 Description
* When 'race of principal owner 3' does **not** contain 972 (the applicant responded in the                         free-form text field for other Asian race), 'race of principal owner 3: free-form text field                         for other Asian' must be blank.
* When 'race of principal owner 3' contains 972, 'race of principal owner 3: free-form text                         field for other Asian' must **not** be blank.


### E1360 Description
* 'Race of principal owner 3: free-form text field for other Black or African American' must **not** exceed 300 characters in length.

### E2102 Description
* When 'race of principal owner 3' does **not** contain 973 (the applicant responded in                         the free-form text field for other Black or African race), 'race of principal owner 3:                         free-form text field for other Black or African American' must be blank.
* When 'race of principal owner 3' contains 973, 'race of principal owner 3: free-form text                         field for other Black or African American' must **not** be blank.


### E1380 Description
* 'Race of principal owner 3: free-form text field for other Pacific Islander race' must **not** exceed 300 characters in length.

### E2122 Description
* When 'race of principal owner 3' does **not** contain 974 (the applicant responded in                         the free-form text field for other Pacific Islander race), 'race of principal owner 3:                         free-form text field for other Pacific Islander race' must be blank.
* When 'race of principal owner 3' contains 974, 'Race of Principal Owner 3: Free-form Text                         Field for Other Pacific Islander race' must **not** be blank.


### E1400 Description
* When present, 'sex/gender of principal owner 3: NP flag' must equal 1, 966, or 988.

### E1420 Description
* 'Sex/gender of principal owner 3: free-form text field for self-identified sex/gender' must **not** exceed 300 characters in length.

### E2142 Description
* When 'sex/gender of principal owner 3: NP flag' does **not** equal 1                         (the applicant responded in the free-form text field), 'sex/gender of principal                         owner 3: free-form text field for self-identified sex/gender' must be blank.
* When 'sex/gender of principal owner 3: NP flag' equals 1, 'sex/gender of principal                         owner 3: free-form text field for self-identified sex/gender' must **not** be blank.


### E1440 Description
* When present, each value in 'ethnicity of principal owner 4' (separated by semicolons) must equal 1, 11, 12, 13, 14, 2, 966, 977, or 988.

### W1441 Description
* 'Ethnicity of principal owner 4' should **not** contain duplicated values.

### W1442 Description
* When 'ethnicity of principal owner 4' contains 966 (the applicant responded that they did not wish to provide this information) or 988 (not provided by applicant), 'ethnicity of principal owner: 4' should **not** contain more than one value.

### E1460 Description
* 'Ethnicity of principal owner 4: free-form text field for other Hispanic or Latino' must **not** exceed 300 characters in length.

### E2043 Description
* When 'ethnicity of principal owner 4' does **not** contain 977 (the applicant responded in the                         free-form text field), 'ethnicity of principal owner 4: free-form text field for other Hispanic                         or Latino' must be blank.
* When 'ethnicity of principal owner 4' contains 977, 'ethnicity of principal owner 4: free-form                         text field for other Hispanic or Latino' must **not** be blank.


### E1480 Description
* When present, each value in 'race of principal owner 4' (separated by semicolons) must equal 1, 2, 21, 22, 23, 24, 25, 26, 27, 3, 31, 32, 33, 34, 35, 36, 37, 4, 41, 42, 43, 44, 5, 966, 971, 972, 973, 974, or 988.

### W1481 Description
* 'Race of principal owner 4' should **not** contain duplicated values.

### W1482 Description
* When 'race of principal owner 4' contains 966 (the applicant responded that they did not wish to provide this information) or 988 (not provided by applicant), 'race of principal owner: 4' should **not** contain more than one value.

### E1500 Description
* 'Race of principal owner 4: free-form text field for American Indian or Alaska Native Enrolled or Principal Tribe' must **not** exceed 300 characters in length.

### E2063 Description
* When 'race of principal owner 4' does **not** contain 971 (the applicant responded in                         the free-form text field for American Indian or Alaska Native Enrolled or Principal Tribe),                         'race of principal owner 4: free-form text field for American Indian or Alaska Native Enrolled                         or Principal Tribe' must be blank.
* When 'race of principal owner 4' contains 971, 'race of principal owner 4: free-form text field                         for American Indian or Alaska Native Enrolled or Principal Tribe' must **not** be blank."


### E1520 Description
* 'Race of principal owner 4: free-form text field for other Asian' must **not** exceed 300 characters in length.

### E2083 Description
* When 'race of principal owner 4' does **not** contain 972 (the applicant                         responded in the free-form text field for other Asian race), 'race of principal                         owner 4: free-form text field for other Asian' must be blank.
* When 'race of principal owner 4' contains 972, 'race of principal owner 4:                         free-form text field for other Asian' must **not** be blank.


### E1540 Description
* 'Race of principal owner 4: free-form text field for other Black or African American' must **not** exceed 300 characters in length.

### E2103 Description
* When 'race of principal owner 4' does **not** contain 973 (the applicant                         responded in the free-form text field for other Black or African race),                         'race of principal owner 4: free-form text field for other Black or African                         American' must be blank.
* When 'race of principal owner 4' contains 973, 'race of principal owner 4:                         free-form text field for other Black or African American' must **not** be blank.


### E1560 Description
* 'Race of principal owner 4: free-form text field for other Pacific Islander race' must **not** exceed 300 characters in length.

### E2123 Description
* When 'race of principal owner 4' does **not** contain 974 (the applicant                         responded in the free-form text field for other Pacific Islander race),                         'race of principal owner 4: free-form text field for other Pacific Islander                         race' must be blank.
* When 'race of principal owner 4' contains 974, 'Race of Principal Owner 4:                         Free-form Text Field for Other Pacific Islander race' must **not** be blank.


### E1580 Description
* When present, 'sex/gender of principal owner 4: NP flag' must equal 1, 966, or 988.

### E1600 Description
* 'Sex/gender of principal owner 4: free-form text field for self-identified sex/gender' must **not** exceed 300 characters in length.

### E2143 Description
* When 'sex/gender of principal owner 4: NP flag' does **not** equal 1                         (the applicant responded in the free-form text field), 'sex/gender of                         principal owner 4: free-form text field for self-identified sex/gender'                         must be blank.
* When 'sex/gender of principal owner 4: NP flag' equals 1, 'sex/gender                         of principal owner 4: free-form text field for self-identified sex/gender' must **not** be blank.


