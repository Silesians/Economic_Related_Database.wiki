Welcome to the Holder-Requestor-Data wiki!

## *To [README](https://github.com/Silesians/Holder-Requestor-Data/blob/main/README.md)<br>

## 1. Introduction to Dataset:

The Master Account and Services Database provides comprehensive, searchable information on which financial institutions have or have requested access to Federal Reserve Bank financial services.

Financial institutions accessing Reserve Bank financial services can settle transactions either by having their own master account or by using another depository institution's master account.

The Updating Database has two components:

The [Existing Access database](https://www.federalreserve.gov/paymentsystems/master-account-and-services-database-existing-access.htm) consists of financial institutions that have access to Reserve Bank financial services. These institutions either have their own Reserve Bank master account or access Reserve Bank financial services by settling transactions in the master account of another depository institution.

The [Access Requests database](https://www.federalreserve.gov/paymentsystems/master-account-and-services-database-access-requests.htm) consists of financial institutions that have requested access to Reserve Bank financial services after December 23, 2022 (or that had submitted an access request that was pending on December 23, 2022), along with the status of these requests. These institutions either are seeking their own Reserve Bank master account or intend to access Reserve Bank financial services by settling transactions in the master account of another depository institution.
The Federal Reserve Board will update the Database on a quarterly basis.

## 2. Datasets:

For Each Dataset's data elements: <br>
- [Data-Dictionary](./Data‐Dictionary)<br>

For Data Update Log: <br>
- [Data‐Import‐Log](https://github.com/Silesians/Holder-Requestor-Data/blob/main/data_update.log)<br>

Dataset 1: holder-data <br>
- [holder-data](./Holder‐Dataset)<br>

Dataset 2: requestor-data <br>
- [requestor-data](./Requestor-Dataset)<br>

## 3. QBP spreadsheets:

The Quarterly Banking Profile (QBP) dataset, published by the Federal Deposit Insurance Corporation (FDIC), provides comprehensive financial data on the banking industry. It includes detailed statistics on the performance and condition of insured banks and savings institutions in the United States.

For Archived QBP Time Series Spreadsheets: <br>
- [Archived QBP Time Series Spreadsheets](./Archived-QBP-Time-Series-Spreadsheets)<br>

## 4. FDIC Deposit Dataset:

The dataset is derived from the Federal Deposit Insurance Corporation (FDIC) and focuses on bank deposit information across various counties, such as Autauga in Alabama. Key fields in this dataset include:

- Institution Name and ID: Identifiers for the banks.
- Branch Name and Count: Details about individual branches.
- Location Information: State, County, City, ZIP Code, Latitude, and Longitude.
- Financial Data: Deposit Amount, Asset Size, and Banking Market Share.
- Time Period: Year and Quarter, covering trends over six years, particularly from Q4 2018.
- Institution Details: Charter Class, Institution Type, and Parent Company.
- Additional Variables: Total Assets and Institution Class.

For Deposit Dataset: <br>
- [BranchOfficeVariable.csv](https://github.com/Silesians/Holder-Requestor-Data/blob/main/FDIC%20Deposit%20Dataset/BranchOfficeVariable.csv)
- [InstitutionsBranch.csv](https://github.com/Silesians/Holder-Requestor-Data/blob/main/FDIC%20Deposit%20Dataset/InstitutionsBranch.csv)
- [MandateData.csv](https://github.com/Silesians/Holder-Requestor-Data/blob/main/FDIC%20Deposit%20Dataset/MandateData.csv)