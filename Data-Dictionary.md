# Data Dictionary

## Holder Data

| Field Name                | Description                                | Data Type | Example Values      |
|---------------------------|--------------------------------------------|-----------|---------------------|
| Institution Name          | Unique identifier for each bank            | TXT       | 101, 102, 103       |
| Data Access Effective     | Name of the bank                           | TXT       | Bank A, Bank B      |
| Federal Deposit Insurance | Current status of access                   | TXT       | Active, Pending     |
| City                      | Geographical location of the bank          | TXT       | New York, California|
| State                     |                                            | TXT       |                     |
| Reserve Bank District.    |                                            | TXT       |                     |

## Requestor Data

| Field Name   | Description                                | Data Type | Example Values      |
|--------------|--------------------------------------------|-----------|---------------------|
| Requestor ID | Unique identifier for each requestor       | Integer   | 201, 202, 203       |
| Name         | Name of the requestor                      | String    | Requestor A, B      |
| Application  | Status of the application                  | String    | Submitted, Under Review |
| Region       | Geographical region of the requestor       | String    | Midwest, South      |
