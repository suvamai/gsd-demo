# DMI Database
The DMI database is a multi-tenant IBM iSeries Db2 database that is primarily made up of multi-member DDS-defined database files. Via SQL, we access the members of these database files using SQL aliases. 
eg. for member id `C00M71D` for database file dmigpls.fndemail, use `dmigpls.fndemail_C00M71D`.
* In general this database doesnot accept null values.
* All character columns that are no required have defaults of an empty string, and all integer columns that are not required has a default value of 0.

## Database Purpose
This database is used as the application database for a web based CRM. This web based CRM is used by the non-profit organisations to manage their Donor and donation records. 

This database is also used for various direct mail data processing workloads. The difference between an implementation for CRM and an implementation for data processing is that CRM implementations are constantly changing through insert, update and delete statements, while data processing implementations are regularly truncated and replaced with fresh data from an external source.

## Clearing a database file member
Truncate statements are not supported in this database and delete statements must be used to clear records from a given member.

## Use of EAV Schemas
The database uses EAV schemas to support custome fields at donor and donation levels. The donor level custom field schema is know as "additional codes" while the donation level custom field schema are know as "gift attributes". 


# Database Library (Schema): DMIGPLS

## Tables

### Table: DMIGPLS.MF1NAME

#### Description
mf1name has donor level information

#### Columns

| Column Name | Data Type | Length | Precision | Description |
|------------|----------|--------|-----------|-------------|
| CORPID | CHAR | 2 |  | CORPORATION ID |
| CUSTNO | CHAR | 3 |  | CUSTOMER NUMBER |
| CLTCDE | CHAR | 1 |  | CLIENT CODE |
| ACOUNT | DECIMAL | 9 | 0 | ACCOUNT NUMBER |
| CHKDGT | DECIMAL | 1 | 0 | CHECK DIGIT |
| HEADER | DECIMAL | 2 | 0 | HEADER FLAG CODE |
| ACTCD1 | CHAR | 1 |  | ACCOUNT CODE 1 |
| ACTCD2 | CHAR | 1 |  | ACCOUNT CODE 2 |
| ACTCD3 | CHAR | 2 |  | ACCOUNT CODE 3 |
| ACTCD4 | CHAR | 2 |  | ACCOUNT CODE 4 |
| ACTCD5 | CHAR | 2 |  | ACCOUNT CODE 5 |
| SEXCDE | CHAR | 1 |  | PRIMARY SEX |
| AUXSEX | CHAR | 1 |  | 2ND NAME SEX |
| BIRTHY | DECIMAL | 8 | 0 | DATE OF BIRTH |
| INCOME | CHAR | 1 |  | INCOME LEVEL |
| EDUCT | CHAR | 2 |  | EDUCATION LEVEL |
| OCCUPY | DECIMAL | 3 | 0 | OCCUPTION CODE |
| CNGDS1 | CHAR | 2 |  | CONGRESSIONAL DISTRICT 1 |
| CNGDS2 | CHAR | 2 |  | CONGRESSIONAL DISTRICT 2 |
| FLAGS | CHAR | 5 |  | FLAG CODES |
| ARECOD | DECIMAL | 3 | 0 | AREA CODE |
| PHONE | DECIMAL | 7 | 0 | PHONE NUMBER |
| NM1TYT | CHAR | 2 |  | TITLE CODE |
| NM1FIR | CHAR | 25 |  | FIRST NAME |
| NM1LAS | CHAR | 25 |  | LAST NAME |
| NM1SFX | CHAR | 15 |  | SUFFIX |
| NM2TYT | CHAR | 2 |  | 2ND NAME TITLE |
| NM2FIR | CHAR | 25 |  | 2ND NAME FIRST |
| NM2LAS | CHAR | 25 |  | 2ND NAME LAST |
| NM2SFX | CHAR | 15 |  | 2ND NAME SUFFIX |
| COMPANY | CHAR | 50 |  | COMPANY |
| EXTADR | CHAR | 50 |  | EXTRA ADDRESS |
| PRIADR | CHAR | 50 |  | PRIMARY ADDRESS |
| CITYNAME | CHAR | 25 |  | CITY |
| STATE | CHAR | 2 |  | STATE |
| CUNTRY | CHAR | 3 |  | COUNTRY CODE |
| ZIPCOD | CHAR | 5 |  | ZIP CODE |
| ZIP4 | CHAR | 4 |  | EXTENDED ZIP |
| DPBC | CHAR | 3 |  | DPBC |
| ROUTE | CHAR | 4 |  | ROUTE |
| SRCHKY | CHAR | 10 |  | SEARCH KEY |
| UPDNME | CHAR | 4 |  | LAST UPDATE NAME |
| UPDATE | DECIMAL | 8 | 0 | LAST UPDATE |
| UPDCDE | DECIMAL | 1 | 0 | LAST UPDATE CODE |
| MATCHK | CHAR | 10 |  | MATCH KEY |
| MATCHK2 | CHAR | 10 |  | MATCH KEY |
| TADR1 | CHAR | 1 |  | TEMP ADDR 1 EXISTS |
| TADR2 | CHAR | 1 |  | TEMP ADDR 2 EXISTS |
| ADDATE | DECIMAL | 8 | 0 | DATE ADDED |
| ALTID# | CHAR | 15 |  | ALTERNATE ID |
| NAMFLD1 | CHAR | 1 |  |  |
| NAMFLD2 | CHAR | 1 |  |  |
| NAMFLD3 | CHAR | 1 |  |  |
| NAMFLD4 | CHAR | 1 |  |  |
| NAMFLD5 | CHAR | 1 |  |  |
| IDENTITY | BIGINT | 8 | 0 |  |
| CREATEDDATE | BIGINT | 8 | 0 |  |
| LASTMODIFIEDDATE | BIGINT | 8 | 0 |  |

#### Constrains
- **Primary Key:** `acount` not enforced by the database and its not auto generated.

#### Rules / Notes
- STATE must have a 2 character North America state codes
- NM1TYT contains 2 char title code as per the mappings defined in the table dmigplc.fndtitle and dmigplc.fndtitle_lower

 ---

### Table: DMIGPLS.FNDEMAIL
#### Description
fndemail table contains email address for donors

#### Columns
| Column Name | Data Type | Length | Precision | Description |
|------------|----------|--------|-----------|-------------|
| EDNRID | DECIMAL | 9 | 0 | Donor ID |
| EADDR | CHAR | 60 |  | Email Address |
| EUSER | CHAR | 10 |  | Updated By |
| EUDATE | DECIMAL | 8 | 0 | Updated Date |
| ETYPE | CHAR | 1 |  | Email Type |
| ESUPP | CHAR | 1 |  | Suppression Flag |
| EORIGIN | CHAR | 1 |  | Origin Code |
| IDENTITY | BIGINT | 8 | 0 |  |
| CREATEDDATE | BIGINT | 8 | 0 |  |
| LASTMODIFIEDDATE | BIGINT | 8 | 0 |  |

#### Constrains
- **Primary Key:** Composite key (`ednrid`, `eaddr`) (not enforced by the database)
- **Foreign Key:** `ednrid` → `mf1name.acount`
- **NOT NULL:** `eaddr`, `ednrid` must not be NULL
---

### Table: DMIGPLS.FUNDDNRP

#### Description
funddnrp contains gift transaction information

#### Columns

| Column Name | Data Type | Length | Precision | Description |
|------------|----------|--------|-----------|-------------|
| CORPID | CHAR | 2 |  | CORPORATION ID |
| CUSTNO | CHAR | 3 |  | CUSTOMER NUMBER |
| CLTCDE | CHAR | 1 |  | CLIENT CODE |
| PKGCDE | CHAR | 6 |  | PACKAGE CODE |
| LSTCDE | CHAR | 15 |  | LIST CODE |
| DNRID | DECIMAL | 9 | 0 | DONOR ID |
| DNRDTE | DECIMAL | 8 | 0 | DONOR DATE YYYYMMDD |
| DNR$ | DECIMAL | 13 | 2 | DONOR DOLLARS |
| LSTRF# | CHAR | 6 |  | REFERENCE NUMBER |
| TRNTYP | CHAR | 6 |  | TRANSACTION TYPE |
| BATCH# | DECIMAL | 3 | 0 | BATCH NUMBER |
| TRANS# | DECIMAL | 3 | 0 | BATCH  TRANS NUMBER |
| RAPC | CHAR | 1 |  |  |
| DNRMS1 | CHAR | 10 |  | MISC FIELD1 |
| DNRMS2 | CHAR | 10 |  | MISC FIELD2 |
| DNRFG1 | CHAR | 2 |  | MISC FLAG1 |
| DNRFG2 | CHAR | 2 |  | MISC FLAG2 |
| DNRFG3 | CHAR | 2 |  | MISC FLAG3 |
| DNRFG4 | CHAR | 2 |  | MISC FLAG4 |
| DNRFG5 | CHAR | 2 |  | MISC FLAG5 |
| DNRADAT | DECIMAL | 8 | 0 | ADD DATE |
| DNRFLD1 | CHAR | 1 |  | AUX. FIELD 1 |
| DNRFLD2 | CHAR | 1 |  | AUX. FIELD 2 |
| DNRFLD3 | CHAR | 1 |  | AUX. FIELD 3 |
| DNRFLD4 | CHAR | 1 |  | AUX. FIELD 4 |
| DNRFLD5 | CHAR | 1 |  | AUX. FIELD 5 |
| CRMFG | BIGINT | 8 | 0 | TRANSACTION ID |
| BATCHID | INTEGER | 4 | 0 | BATCH ID |
| IDENTITY | BIGINT | 8 | 0 |  |
| CREATEDDATE | BIGINT | 8 | 0 |  |
| LASTMODIFIEDDATE | BIGINT | 8 | 0 |  |

#### Constrains
- **Primary Key:** `crmfg` is not enforced by the database and not automatically generated
- **Foreign Key:** `dnrid` → `mf1name.acount` not enforced by the database.
- **NOT NULL:** `crmfg`, `dnrid` must not be NULL

#### Rules / Notes
- DNRDTE is of the format 'YYYYMMDD'
- although dnrid foreign Key constrain in not enforced, we would not want to insert any transactions record in funddnrp table without the respective donor information in DMIGPLS.MF1NAME table. Some clients will not have any donor information and would want to load only the gift transactions details, in which case we would insert and empty record in the DMIGPLS.MF1NAME table to maintain the refencial integrity. 

---

### Table: DMILIBR.FUNDFLDHP

#### Description
DMILIBR.FUNDFLDHP is the attribute table for the entity DMIGPLS.MF1NAME

#### Columns

| Column Name | Data Type | Length | Precision | Description |
|------------|----------|--------|-----------|-------------|
| CORPID | CHAR | 2 |  | CORPORATION ID |
| CUSTNO | CHAR | 3 |  | CUSTOMER NUMBER |
| CLTCDE | CHAR | 1 |  | CLIENT CODE |
| FIELD# | DECIMAL | 3 | 0 | FIELD# |
| SEQ# | DECIMAL | 3 | 0 | DISPLAY SEQUENCE |
| RECTYP | CHAR | 1 |  | REC H/D/G |
| FLDUSE | CHAR | 1 |  | HOW USED |
| FLDTYP | CHAR | 1 |  | TYPE |
| FLDLEN | DECIMAL | 2 | 0 | MAX LENGTH |
| VALUE | CHAR | 30 |  | VALUE |
| DESCR | CHAR | 30 |  | DESCRIPTION |
| GROUP# | DECIMAL | 3 | 0 | GROUP # |
| DEACTIVE | CHAR | 1 |  | DEACTIVATED |

---

### Table: DMILIBR.FUNDFLDDP

#### Description
DMILIBR.FUNDFLDDP is the value table for the Entity DMIGPLS.MF1NAME and attribute DMILIBR.FUNDFLDHP

#### Columns

| Column Name | Data Type | Length | Precision | Description |
|------------|----------|--------|-----------|-------------|
| Account additional codes file |  |  |  |  |
| CORPID | CHAR | 2 |  | CORPORATION ID |
| CUSTNO | CHAR | 3 |  | CUSTOMER NUMBER |
| CLTCDE | CHAR | 1 |  | CLIENT CODE |
| DNRID | DECIMAL | 9 | 0 | DONOR ID |
| FIELD# | DECIMAL | 3 | 0 | FIELD# |
| VALUE | CHAR | 30 |  | VALUE |
| ACTDTE | DECIMAL | 8 | 0 | ACTIVITY DATE |
| ACNOTE | VARCHAR | 256 |  | NOTES |
| IDENTITY | BIGINT | 8 | 0 |  |
| CREATEDDATE | BIGINT | 8 | 0 |  |
| LASTMODIFIEDDATE | BIGINT | 8 | 0 |  |

#### Constrains
- **Foreign Key:** 
`DNRID` → `mf1name.acount` not enforced by the database.
`FIELD#` → `fundfldhp.FIELD#` not enforced by the database.

---

### Table: DMILIBR.GIFTATTHP

#### Description
DMILIBR.GIFTATTHP is the attribute table for the entity DMIGPLS.FUNDDNRP

#### Columns

| Column Name | Data Type | Length | Precision | Description |
|------------|----------|--------|-----------|-------------|
| ATTRTYP | CHAR | 1 |  | REC H/D/G |
| ATTNUM | DECIMAL | 3 | 0 | ATTRIBUTE NUMBER |
| ATTSEQ | DECIMAL | 3 | 0 | DISPLAY SEQUENCE |
| ATTGRP | DECIMAL | 3 | 0 | GROUP # |
| ATTUSE | CHAR | 1 |  | HOW USED C/V |
| ATTTYP | CHAR | 1 |  | TYPE |
| ATTLEN | DECIMAL | 2 | 0 | MAX LENGTH |
| ATTVAL | CHAR | 50 |  | VALUE |
| ATTDES | CHAR | 50 |  | DESCRIPTION |
| ATTDSP | CHAR | 1 |  | DISPLAY CONTROL |

---

### Table: DMILIBR.TRNCHLDHD

#### Description
DMILIBR.TRNCHLDHD is the value table to the entity DMIGPLS.FUNDDNRP and attribute DMILIBR.GIFTATTHP

#### Columns

| Column Name | Data Type | Length | Precision | Description |
|------------|----------|--------|-----------|-------------|
| CHID | BIGINT | 8 | 0 | CHILD ID |
| CHTYPE | CHAR | 1 |  | CHILD TYPE |
| CHDID | DECIMAL | 10 | 0 | DATA ID |
| CHADUSER | CHAR | 10 |  | ADD USER |
| CHADDATE | TIMESTMP | 10 |  | ADD DATE |
| CHUPUSER | CHAR | 10 |  | UPDATE USER |
| CHUPDATE | TIMESTMP | 10 |  | UPDATE DATE |
| CHDATAFLD | CHAR | 50 |  | CHILD DATA FIELD |
| IDENTITY | BIGINT | 8 | 0 |  |
| CREATEDDATE | BIGINT | 8 | 0 |  |
| LASTMODIFIEDDATE | BIGINT | 8 | 0 |  |

---

### Table: DMILIBR.FNDCSTAUX

#### Description
DMILIBR.FNDCSTAUX contains the salutaion for the donors

#### Columns

| Column Name | Data Type | Length | Precision | Description |
|------------|----------|--------|-----------|-------------|
| AUXACT | DECIMAL | 9 | 0 | ACCOUNT NUMBER |
| AUXSAL | CHAR | 80 |  | SALUTATION |
| AUXTYT | CHAR | 2 |  | TITLE CODE |
| AUXFIR | CHAR | 16 |  | FIRST NAME |
| AUXLAS | CHAR | 16 |  | LAST NAME |
| AUXSFX | CHAR | 10 |  | SUFFIX |
| AUXWPH | CHAR | 16 |  | WORK PHONE |
| AUXCPH | CHAR | 10 |  | CELL PHONE |
| AUXFAX | CHAR | 10 |  | FAX NUMBER |
| AUXJOB | CHAR | 80 |  | JOB TITLE |
| AUXEXT | CHAR | 80 |  | EXTRA FIELD |
| AUXSAL2 | CHAR | 80 |  | SECOND SALUTATION |
| AUXEXT2 | CHAR | 80 |  | EXTRA FIELD2 |
| AUXEXT3 | CHAR | 80 |  | EXTRA FIELD3 |
| AUXEXT4 | CHAR | 80 |  | EXTRA FIELD4 |
| IDENTITY | BIGINT | 8 | 0 |  |
| CREATEDDATE | BIGINT | 8 | 0 |  |
| LASTMODIFIEDDATE | BIGINT | 8 | 0 |  |

#### Constrains
- **Foreign Key:** `AUXACT` → `mf1name.acount` not enforced by the database.

---

### Table: DMIGPLC.FNDTITLE 

#### Description
DMIGPLC.FNDTITLE contains the uppercase title and title code mappings

#### Columns
| Column Name | Data Type | Length | Precision | Description |
|------------|----------|--------|-----------|-------------|
| TYTCOD | CHAR | 9 | 0 | TITLE CODE |
| TYTDES | CHAR | 80 |  | TITLE DESCRIPTION |
| TYTGEN | CHAR | 2 |  | TITLE CODE |
| TYTBOS | CHAR | 16 |  | BRANCH OF SERVICE |
| TYTFORMAL | CHAR | 16 |  | FORMAL TITLE |

#### Rules / Notes
- TYTGEN will have gender information F-Female, M-Male and B-Both

---

### Table: DMIGPLC.FNDTITLE_LOWER

#### Description
DMIGPLC.FNDTITLE_LOWER contains the lowercase title and title code mappings  

#### Columns
| Column Name | Data Type | Length | Precision | Description |
|------------|----------|--------|-----------|-------------|
| TYTCOD | CHAR | 9 | 0 | TITLE CODE |
| TYTDES | CHAR | 80 |  | TITLE DESCRIPTION |
| TYTGEN | CHAR | 2 |  | TITLE CODE |
| TYTBOS | CHAR | 16 |  | BRANCH OF SERVICE |
| TYTFORMAL | CHAR | 16 |  | FORMAL TITLE |

#### Rules / Notes
- TYTGEN will have gender information F-Female, M-Male and B-Both

## Gotchas

---
