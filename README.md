# Oracle Pluggable Database Management – Assignment II

## Student Information
- Name: [Tumayine desire]
- Student ID: [26588]
- Course: Database Development with PL/SQL (INSY 8311)
- Instructor: Eric Maniraguha
---

## Overview

This assignment focused on practical implementation of Oracle Multitenant Architecture.  
The main objectives were:

- Creating and managing Pluggable Databases (PDBs)
- Creating users inside a PDB
- Deleting a PDB
- Accessing Oracle Enterprise Manager (OEM)
- Documenting the process professionally using GitHub

---

## Environment Used

- Oracle Database 21c Express Edition (XE)
- Windows 11
- SQL Developer
- Oracle Enterprise Manager (OEM)
- Browser: [Chrome/Edge/etc.]

---

# Task 1: Create a New Pluggable Database
![alt text](1CON_NAME.png)


### PDB Name Created:
`[tu_pdb_26588]![alt text](<3 PDB creation.png>)

### Username Created Inside the PDB:
![alt text](<8 pls auca as a user.png>)
`[tumayine_plsqlauca_26588]`

### Steps Performed:

1. Connected to the CDB as SYSDBA.
2. Verified current container using:
3. Created the pluggable database using the required naming convention.
4. Opened the PDB.
5. Verified its status using:
6. Switched session to the new PDB.
7. Created the required local user inside the PDB.
8. Granted necessary privileges to the user.

### Result:
The PDB was successfully created and opened in READ WRITE mode.  
![alt text](<5 pdb name and reaf write.png>)

The user was successfully created inside the PDB.
![alt text](<7 SHOW CON_NAME.png>)

Task 2: Create and Delete a Temporary PDB

### Temporary PDB Name:
`[ tu_to_delete_pdb_26588]`
![alt text](110tu_to_delete_pdb_26588.png)

### Steps Performed:

1. Connected to CDB$ROOT.
2. Created the temporary PDB.
3. Verified that it existed using:
4. Closed the temporary PDB.
5. Dropped the temporary PDB completely.
6. Verified that it no longer exists.

### Result:
The temporary PDB was successfully created and completely removed from the system.
![alt text](<12 DROP PLUGGABLE DATABASE tu_to_delete_pdb_26588.png>)


Task 3: Oracle Enterprise Manager (OEM)

### Steps Performed:

1. Accessed OEM via:
https://localhost:5500/em
2. Logged in as SYSDBA.
3. Verified that the dashboard reflects the Oracle environment.
4. Confirmed that the created PDB is visible.

### Result:
OEM dashboard successfully displayed the Oracle database instance and PDB information.
![alt text](fnl.png)

# Challenges Faced

During the assignment, the following challenges were encountered:

- Initially, Oracle Listener was not running.
- FILE_NAME_CONVERT path was incorrect due to Windows directory format.
- Resolved by:
- Starting Oracle services from Windows Services.
- Using correct Windows datafile paths for PDB creation.

All issues were successfully resolved.

---

# Integrity Statement

I confirm that this assignment was completed individually.  
All commands were executed by me, and all screenshots reflect my own work.

---

## Repository Information

Repository Name:
oracle_pdb_ass_II_[26588]_[tumayine]

Visibility:
Public



