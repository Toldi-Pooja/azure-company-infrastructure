# Azure Company Infrastructure – Troubleshooting Log

## 1. SSH Private Key Permission Error

**Issue:** SSH connection to the Application VM failed because Windows private-key permissions were too open.

**Resolution:**
- Opened PowerShell as Administrator.
- Updated ownership and file permissions using `takeown` and `icacls`.
- Successfully connected to the Application VM.

## 2. Database Connection Authentication Error

**Issue:** MySQL returned `ERROR 1045 – Access denied` when connecting as `appuser`.

**Investigation:**
- Verified the MySQL user and allowed host on the Database VM.
- Checked MySQL user grants.
- Confirmed that `appuser` had privileges on `companydb`.

**Resolution:**
- Reset the password for `appuser` on the Database VM.
- Retried authentication from the Application VM.
- Successfully connected to MySQL.

## 3. SSH Connection to Database VM Timed Out

**Issue:** SSH from the local Windows machine to `10.1.1.4` timed out.

**Cause:** The Database VM has no public IP address. Its private IP is reachable within the Azure virtual network, not directly from the local computer over the internet.

**Resolution:**
- Used Azure Portal → Database VM → Run Command → RunShellScript for database administration.
- Used the Application VM for private database connectivity testing.

## 4. Database Connectivity Verification

**Test:** Connected from the Application VM to the Database VM using MySQL.

**Command:**
`mysql -h 10.1.1.4 -u appuser -p companydb`

**Result:** Successful authentication.

**Additional validation:**
- Created the `connection_test` table.
- Inserted a test record.
- Retrieved the inserted record using SELECT.

**Outcome:** Application-to-database communication and actual database read/write operations were successfully verified.
