# Offline Mode Issues

<cite>
**Referenced Files in This Document**   
- [Offline.php](file://application/controllers/Offline.php)
- [Offline_model.php](file://application/models/Offline_model.php)
- [SyncManager.php](file://application/libraries/synchronizer/SyncManager.php)
- [Backup_restore.php](file://application/modules/dashboard/controllers/Backup_restore.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Entering and Exiting Offline Mode](#entering-and-exiting-offline-mode)
3. [Data Synchronization Between Online and Offline States](#data-synchronization-between-online-and-offline-states)
4. [Backup and Restore Failures During Offline Operations](#backup-and-restore-failures-during-offline-operations)
5. [Data Consistency Issues in Offline Transaction Recording](#data-consistency-issues-in-offline-transaction-recording)
6. [Conflict Resolution During Synchronization](#conflict-resolution-during-synchronization)
7. [Troubleshooting Incomplete Offline Data Capture](#troubleshooting-incomplete-offline-data-capture)
8. [Failed Synchronization Attempts](#failed-synchronization-attempts)
9. [Verifying Data Integrity After Returning Online](#verifying-data-integrity-after-returning-online)
10. [Handling Duplicate Transaction Entries](#handling-duplicate-transaction-entries)

## Introduction
The CAD_Account_Project implements an offline mode functionality that allows users to continue accounting operations when internet connectivity is unavailable. This document addresses various issues related to offline mode operations, focusing on the core components that manage offline functionality, data synchronization, backup and restore operations, and data consistency. The analysis covers the Offline.php controller, Offline_model.php model, SyncManager.php library, and Backup_restore.php controller, which collectively handle the offline mode lifecycle, data synchronization, and integrity maintenance.

**Section sources**
- [Offline.php](file://application/controllers/Offline.php#L3-L1895)
- [Offline_model.php](file://application/models/Offline_model.php#L3-L1621)
- [SyncManager.php](file://application/libraries/synchronizer/SyncManager.php#L3-L104)
- [Backup_restore.php](file://application/modules/dashboard/controllers/Backup_restore.php#L3-L307)

## Entering and Exiting Offline Mode
The system manages offline mode through the Offline.php controller and Offline_model.php model. When entering offline mode, the application continues to record transactions while marking them with an `is_online` status flag. The Offline.php controller handles various operations including product listing, customer management, and sales transactions, all of which can be performed in offline mode.

The transition to offline mode is managed by setting the `is_online` field to 2 in the invoice table, indicating offline status. This is evident in multiple queries within the Offline_model.php file that filter records based on `is_online = 2`. When exiting offline mode and returning to online status, the `is_online` field is set to 1, allowing the synchronization process to identify which records need to be synced with the central database.

The system appears to automatically detect connectivity status and adjust the `is_online` flag accordingly, though the specific detection mechanism is not explicitly defined in the provided code. The Offline.php controller methods accept an `is_online` parameter from the client, suggesting that the client application is responsible for determining connectivity status and communicating it to the server.

```mermaid
flowchart TD
A[User Initiates Offline Mode] --> B{Connectivity Check}
B --> |No Connection| C[Set is_online = 2]
B --> |Connection Available| D[Set is_online = 1]
C --> E[Record Transactions Locally]
D --> F[Sync with Central Database]
E --> G[Exit Offline Mode]
G --> H{Connectivity Check}
H --> |No Connection| I[Remain in Offline Mode]
H --> |Connection Available| J[Initiate Synchronization]
J --> K[Update is_online = 1]
K --> L[Verify Sync Completion]
```

**Diagram sources**
- [Offline.php](file://application/controllers/Offline.php#L588)
- [Offline.php](file://application/controllers/Offline.php#L817)
- [Offline_model.php](file://application/models/Offline_model.php#L68)
- [Offline_model.php](file://application/models/Offline_model.php#L82)
- [Offline_model.php](file://application/models/Offline_model.php#L96)

**Section sources**
- [Offline.php](file://application/controllers/Offline.php#L3-L1895)
- [Offline_model.php](file://application/models/Offline_model.php#L3-L1621)

## Data Synchronization Between Online and Offline States
Data synchronization between online and offline states is managed by the SyncManager.php library, which handles the transfer of data between local and remote servers via FTP. The synchronization process involves uploading local data to a remote server and downloading updated data from the server to the local system.

The SyncManager class provides two primary methods: `upload()` and `download()`. The upload method transfers a backup file (backup.sql) from the local outgoing directory to the remote incoming directory, while the download method retrieves data from the remote outgoing directory to the local incoming directory. This bidirectional synchronization ensures that changes made in offline mode can be integrated with the central database when connectivity is restored.

The synchronization process follows a store-and-forward pattern where local changes are packaged into a SQL backup file and transferred to the server. The server then processes this file to update the central database. Similarly, any changes made on the server during the offline period are downloaded to the local system to ensure data consistency.

```mermaid
sequenceDiagram
participant LocalSystem
participant SyncManager
participant FTPServer
participant CentralDB
LocalSystem->>SyncManager : Initiate Upload
SyncManager->>LocalSystem : Create backup.sql
SyncManager->>FTPServer : Connect with credentials
SyncManager->>FTPServer : Upload backup.sql to /incoming/
FTPServer-->>SyncManager : Confirmation
SyncManager->>LocalSystem : Delete local backup.sql
FTPServer->>CentralDB : Process incoming backup
CentralDB-->>FTPServer : Update confirmation
CentralDB->>FTPServer : Create updated backup.sql
FTPServer->>SyncManager : Download from /outgoing/
SyncManager->>LocalSystem : Import downloaded data
LocalSystem-->>SyncManager : Synchronization complete
```

**Diagram sources**
- [SyncManager.php](file://application/libraries/synchronizer/SyncManager.php#L3-L104)

**Section sources**
- [SyncManager.php](file://application/libraries/synchronizer/SyncManager.php#L3-L104)
- [Offline_model.php](file://application/models/Offline_model.php#L3-L1621)

## Backup and Restore Failures During Offline Operations
Backup and restore operations during offline mode are handled by the Backup_restore.php controller, which manages the creation, restoration, and transfer of database backups. The system implements a backup mechanism that generates SQL dump files of the entire database, which can be used for both local restoration and synchronization with remote servers.

The backup process in Backup_restore.php creates a complete SQL dump of the database and saves it as "backup.sql" in the assets/data/backup/ directory. This backup file serves as the primary mechanism for data transfer between offline and online systems. However, potential failure points exist in this process, particularly when disk space is limited or when file permissions prevent write operations.

Restore operations involve reading the SQL backup file and executing its contents as database queries. The restore method in Backup_restore.php processes the file line by line, executing each SQL statement after removing foreign key constraints temporarily. This approach allows for complete database restoration but is vulnerable to failures if the backup file is corrupted or incomplete.

Common failure scenarios include:
- Insufficient disk space for backup file creation
- File permission issues preventing read/write operations
- Network interruptions during FTP transfer of backup files
- Database schema incompatibilities between systems
- Corrupted backup files due to incomplete writes

The system attempts to handle some of these failures by checking file existence and using transaction-safe operations, but comprehensive error handling for all potential failure modes is not evident in the provided code.

```mermaid
flowchart TD
A[Initiate Backup] --> B{Check Disk Space}
B --> |Insufficient| C[Backup Failed]
B --> |Sufficient| D[Generate SQL Dump]
D --> E{Write to backup.sql}
E --> |Write Failed| F[Permission Error]
E --> |Write Success| G[Verify File Integrity]
G --> H[FTP Upload]
H --> I{Upload Complete}
I --> |Failed| J[Retry or Abort]
I --> |Success| K[Delete Local Backup]
L[Initiate Restore] --> M{Check File Exists}
M --> |Not Found| N[Restore Failed]
M --> |Found| O[Read backup.sql]
O --> P{File Corrupted}
P --> |Yes| Q[Restore Failed]
P --> |No| R[Disable Foreign Keys]
R --> S[Execute SQL Statements]
S --> T[Re-enable Foreign Keys]
T --> U[Cleanup]
```

**Diagram sources**
- [Backup_restore.php](file://application/modules/dashboard/controllers/Backup_restore.php#L3-L307)

**Section sources**
- [Backup_restore.php](file://application/modules/dashboard/controllers/Backup_restore.php#L3-L307)

## Data Consistency Issues in Offline Transaction Recording
Data consistency issues in offline transaction recording primarily stem from the decentralized nature of offline operations and the subsequent synchronization process. The system uses an `is_online` field in the invoice table to distinguish between online (value 1) and offline (value 2) transactions, which serves as the basis for synchronization.

Several potential data consistency issues can arise:
- **Timestamp discrepancies**: Offline transactions may have timestamps based on local system time, which could differ from the server time, leading to chronological inconsistencies when synchronized.
- **Reference integrity**: When creating transactions offline, foreign key references (such as customer_id, product_id) must exist locally, but there's a risk that these references might be deleted on the server during the offline period.
- **Concurrent modifications**: If the same record is modified both offline and online during the offline period, conflicts will occur during synchronization.
- **Sequence gaps**: Auto-increment fields like invoice numbers might create gaps or conflicts when offline-generated records are integrated with online records.

The Offline.php controller methods for inserting sales and purchases create comprehensive transaction records with associated accounting entries in the acc_transaction table. However, the system does not appear to implement robust mechanisms to ensure referential integrity across the offline/online boundary or to handle the aforementioned consistency issues.

The use of JSON_UNESCAPED_UNICODE in the response encoding suggests that the system handles multilingual data, which could introduce additional consistency challenges if character encoding differs between systems.

**Section sources**
- [Offline.php](file://application/controllers/Offline.php#L588)
- [Offline.php](file://application/controllers/Offline.php#L817)
- [Offline_model.php](file://application/models/Offline_model.php#L68)
- [Offline_model.php](file://application/models/Offline_model.php#L111)

## Conflict Resolution During Synchronization
The current implementation does not appear to have explicit conflict resolution mechanisms for handling synchronization conflicts when the same data has been modified both offline and online during the offline period. This represents a significant gap in the system's offline capabilities.

When synchronization occurs via the SyncManager.php library, the system transfers complete database dumps rather than incremental changes, which suggests a "last write wins" approach to conflict resolution. This means that if conflicts exist, the most recent synchronization (whether from the offline client or the central system) will overwrite the other, potentially resulting in data loss.

For example, if a customer's balance is updated both offline and online during the offline period, the synchronization process will not detect this conflict and will simply overwrite one version with the other. Similarly, if the same invoice is modified in both environments, the changes from one environment will be lost.

The system would benefit from implementing a more sophisticated conflict resolution strategy, such as:
- Timestamp-based resolution (newest wins)
- Manual conflict resolution prompts
- Three-way merge algorithms
- Operational transformation techniques

Without such mechanisms, users risk losing data when synchronization conflicts occur, particularly in environments with multiple users accessing the same data through different offline instances.

**Section sources**
- [SyncManager.php](file://application/libraries/synchronizer/SyncManager.php#L3-L104)
- [Backup_restore.php](file://application/modules/dashboard/controllers/Backup_restore.php#L3-L307)

## Troubleshooting Incomplete Offline Data Capture
Incomplete offline data capture can occur due to various factors in the CAD_Account_Project system. The primary causes and troubleshooting steps include:

**1. Form Submission Issues**
- Ensure all required fields are populated before submission
- Verify that the client application properly packages all transaction data
- Check for JavaScript errors in the client interface that might prevent complete data submission

**2. Database Write Failures**
- Monitor disk space on the local system
- Verify file and database permissions
- Check database connection stability during offline operations
- Review error logs for database write failures

**3. Network-Related Capture Issues**
- Even in offline mode, some operations might attempt network calls that fail silently
- Ensure the application properly detects offline status before allowing data entry
- Verify that the `is_online` flag is correctly set to 2 during offline operations

**4. Data Validation Problems**
- Confirm that all data validation occurs client-side to prevent rejection of offline entries
- Ensure validation rules are consistent between online and offline modes
- Check for data type mismatches that might cause silent failures

**5. Session and Timeout Issues**
- Verify that user sessions persist during extended offline periods
- Ensure the application doesn't timeout and discard unsaved data
- Check for automatic logout mechanisms that might interfere with offline work

Troubleshooting these issues requires examining the application logs, verifying database integrity, and testing the complete offline workflow under various conditions to identify where data capture might be failing.

**Section sources**
- [Offline.php](file://application/controllers/Offline.php#L3-L1895)
- [Offline_model.php](file://application/models/Offline_model.php#L3-L1621)

## Failed Synchronization Attempts
Failed synchronization attempts in the CAD_Account_Project system can occur due to several factors, primarily related to the FTP-based synchronization mechanism implemented in SyncManager.php. Common causes and solutions include:

**1. Authentication Failures**
- Verify FTP credentials (hostname, username, password) are correct
- Check that the FTP account has appropriate permissions for the specified directories
- Ensure the FTP port is accessible and not blocked by firewalls

**2. Network Connectivity Issues**
- Confirm internet connectivity is stable
- Check for firewall or security software blocking FTP traffic
- Verify the server is reachable and the FTP service is running

**3. File System Problems**
- Ensure sufficient disk space on both client and server
- Verify file permissions allow read/write operations
- Check that the required directory structure exists on both ends

**4. Configuration Errors**
- Validate the project_root configuration points to the correct server directory
- Ensure the incoming and outgoing paths are correctly configured
- Verify the backup filename is consistent across configurations

**5. Data Integrity Issues**
- Check that the backup.sql file is not corrupted
- Verify the database schema is compatible between systems
- Ensure no ongoing database operations are blocking the restore process

The SyncManager.php implementation includes basic error handling that returns false for failed operations, but more detailed error reporting would aid in troubleshooting. Implementing comprehensive logging of synchronization attempts, including error codes and messages, would significantly improve the ability to diagnose and resolve synchronization failures.

**Section sources**
- [SyncManager.php](file://application/libraries/synchronizer/SyncManager.php#L3-L104)
- [Backup_restore.php](file://application/modules/dashboard/controllers/Backup_restore.php#L3-L307)

## Verifying Data Integrity After Returning Online
Verifying data integrity after returning to online mode is critical to ensure that all offline transactions have been properly synchronized and that no data inconsistencies exist. The CAD_Account_Project system should implement several verification steps:

**1. Record Count Verification**
- Compare the number of offline transactions (is_online = 2) before and after synchronization
- Verify that all expected transactions have been marked as online (is_online = 1)
- Check that no transactions were lost during the synchronization process

**2. Financial Balance Reconciliation**
- Run balance verification reports for key accounts (cash, receivables, payables)
- Compare opening and closing balances before and after synchronization
- Verify that all accounting entries have been properly recorded

**3. Referential Integrity Checks**
- Validate that all foreign key relationships are intact
- Check that referenced records (customers, products, suppliers) still exist
- Verify that transaction details properly link to their parent records

**4. Sequence and Numbering Validation**
- Ensure invoice numbers and other sequential identifiers are consistent
- Check for gaps or duplicates in numbering sequences
- Verify that numbering does not conflict with online-generated sequences

**5. Audit Trail Verification**
- Confirm that all transactions have appropriate timestamps and user identifiers
- Verify that audit fields (CreateBy, CreateDate, IsAppove) are properly populated
- Check that no transactions appear to be from the future or past relative to system time

The system could implement automated integrity checks that run after synchronization completes, generating a verification report that confirms the success of the synchronization process and highlights any potential issues that require manual review.

**Section sources**
- [Offline.php](file://application/controllers/Offline.php#L3-L1895)
- [Offline_model.php](file://application/models/Offline_model.php#L3-L1621)
- [SyncManager.php](file://application/libraries/synchronizer/SyncManager.php#L3-L104)

## Handling Duplicate Transaction Entries
Handling duplicate transaction entries is a critical aspect of maintaining data integrity in the CAD_Account_Project system, particularly during the synchronization process. Duplicate entries can occur when:

1. A transaction is submitted multiple times due to network issues
2. Synchronization fails partway through, leading to retransmission
3. The same transaction is created both offline and online during the offline period
4. System errors cause duplicate processing of the same data

The current system appears to rely primarily on the invoice_id field as a unique identifier, which is generated using a timestamp-based approach (date('YmdHis')). While this reduces the likelihood of duplicates, it does not eliminate the risk entirely, especially if multiple transactions are created simultaneously or if system clocks are not properly synchronized.

To prevent and handle duplicate transactions, the system should implement:

**1. Prevention Mechanisms**
- Use UUIDs or other globally unique identifiers for transactions
- Implement client-side tracking of submitted transactions
- Add database constraints to prevent duplicate invoice_id entries
- Use transaction locking during critical operations

**2. Detection Methods**
- Query the database for existing transactions with the same key attributes before insertion
- Implement checksums or hash values for transaction data
- Use database triggers to detect potential duplicates
- Maintain a log of recently processed transactions

**3. Resolution Strategies**
- Automatically reject duplicate transactions with appropriate error messages
- Provide manual review interfaces for potential duplicates
- Implement merge functionality for transactions with similar data
- Create audit trails for all duplicate detection and resolution activities

The Offline.php controller methods should be enhanced to check for existing transactions before creating new ones, particularly for operations like insert_sale and insert_purchase. Additionally, the synchronization process should include duplicate detection to prevent offline transactions from being imported multiple times.

**Section sources**
- [Offline.php](file://application/controllers/Offline.php#L3-L1895)
- [Offline_model.php](file://application/models/Offline_model.php#L3-L1621)