# Data Dictionary

## Holder Data

| Field Name                | Description                                | Data Type | Example Values        |
|---------------------------|--------------------------------------------|-----------|-----------------------|
| Institution Name          | Name of the bank                           | TXT       | Bank1, Bank2          |
| Data Access Effective     | Date of Access Begin                       | TXT       | MM/DD/YYYY            |
| Federal Deposit Insurance | Deposit Insured by FDIC or NCUA            | TXT       | FDIC, NCUA            |
| City                      | Geographical location of the bank          | TXT       | New York, Los Angeles |
| State                     | Geographical location of the bank          | TXT       | NJ, OH                |
| Reserve Bank District.    | District that institution access           | TXT       | Chicago, New York     |

## Requestor Data

| Field Name   | Description                                | Data Type | Example Values      |
|--------------|--------------------------------------------|-----------|---------------------|
| Requestor ID | Unique identifier for each requestor       | Integer   | 201, 202, 203       |
| Name         | Name of the requestor                      | String    | Requestor A, B      |
| Application  | Status of the application                  | String    | Submitted, Under Review |
| Region       | Geographical region of the requestor       | String    | Midwest, South      |
