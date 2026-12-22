# **Implementation Log**

**Project: Bitwarden Credential Management**

This document records the implementation, testing, troubleshooting, and verification activities performed throughout the project.

## **Stage 1: Project Initialization**

### Objective

Establish a structured GitHub project for documenting the deployment and management of a secure credential and account information repository.

### Environment

**Platform:** GitHub

**Repository:** Home Infrastructure

**Project:** Bitwarden Credential Management

### Actions Performed

- Accessed the existing Home Infrastructure repository.

- Created the Bitwarden-Credential-Management folder.

- Created the project README.md.

- Documented the project scenario and objectives.

- Established the initial project structure.

### Expected Result:
A dedicated Bitwarden project folder containing a README.md file should be available in GitHub.

**Actual Result:**
Successfully created the Bitwarden project folder and README within the existing Home Infrastructure repository.

**Issues Encountered:**
None.

**Troubleshooting Performed:**
Not required. The project structure was created successfully.

### Verification: Navigated to the Bitwarden project folder and confirmed that the README displayed correctly.

**Evidence:**
01-GitHub-Project-Structure.png

**Lessons Learned:**
Learned how to organize multiple infrastructure projects within a single GitHub repository using dedicated project folders and Markdown documentation.

**Status:**
Completed

## Stage 2: Installation and Initial Configuration

### Objective

Deploy Bitwarden Free and verify functionality across the desktop application and browser extension.

### Environment

**Operating System:**
Windows

**Password Manager:**
Bitwarden Free

**Browser:**
FireFox

### Actions Performed

1. Created Bitwarden Free account.
   
2. Installed browser extension.
   
3. Installed Windows desktop application.
   
4. Signed into both applications.
   
5. Created a fictional test account.
    
6. Verified synchronization.

### Expected Result

Bitwarden should be accessible through both the desktop application and browser extension.

Saved test records should synchronize.

### Actual Result

Successfully created a Bitwarden Free account and installed the browser extension and Windows desktop application.

Both applications were accessible using the same account. Created a fictional test account and confirmed that the saved information synchronized between both applications.

### Issues Encountered

No issues were encountered during account creation, installation, or initial configuration.

### Troubleshooting Performed

No troubleshooting was required during this stage. All installation and initial configuration steps completed successfully.

### Verification:
1. Successfully signed into the Bitwarden desktop application.
2. Confirmed that the browser extension was installed and accessible.
3. Created a fictional test login in the desktop application.
4. Opened the browser extension and confirmed the test login appeared.
5. Verified that the test account information was consistent between both applications.
   
The successful synchronization confirmed that both applications were connected to the same Bitwarden vault.

### Verification Evidence

**Test:** Vault Synchronization

**Objective:** Verify that a saved login is accessible through both the Bitwarden desktop application and browser extension.

Test Performed: Created a fictional login in the desktop application and checked whether the same record appeared in the browser extension.

**Expected Result:** The fictional account should appear in both applications.

**Actual Result:** The fictional account appeared in both applications, confirming successful synchronization.

### Screenshot:

![Bitwarden Synchronization Test](../Screenshots/04-Bitwarden-Synchronization-Test.png)

**Conclusion:** The test confirmed that a saved credential could be accessed through both the desktop application and browser extension.

### Evidence:

- 02-Bitwarden-Vault-Created.png

- 03-Bitwarden-Browser-Extension.png

- 04-Bitwarden-Synchronization-Test.png

### Lessons Learned:

During this stage, I learned how Bitwarden provides a centralized solution for securely managing account credentials across multiple applications.

I gained a better understanding of how the desktop application and browser extension work together to provide access to the same encrypted vault.

Testing synchronization with a fictional account demonstrated the importance of verifying functionality before storing sensitive credentials.

I also recognized the importance of securing the vault with additional protections, such as multifactor authentication and automatic vault locking, before migrating personal account information.

**Status:**
Completed

## Stage 3: Security Hardening

### Objective

Implement additional security controls to protect
the Bitwarden credential vault from unauthorized access.

### Environment

- Platform: Bitwarden Free
- Operating System: Windows
- Authentication Method: TOTP
- Authenticator: Microsoft Authenticator

### Security Controls Implemented

1. Enabled authenticator-based MFA.
2. Secured the MFA recovery code offline.
3. Configured automatic vault locking.
4. Tested MFA authentication.
5. Tested vault timeout behavior.

### Expected Result

Bitwarden should require a second authentication factor
during a new login.

The vault should automatically lock after five minutes
of inactivity.

### Actual Result

Successfully configured multifactor authentication (MFA)
using an authenticator application to provide an additional
layer of protection for the Bitwarden vault.

Obtained the Bitwarden two-step login recovery code and
stored it securely offline to support account recovery
if access to the authenticator is lost.

Configured the browser extension and Windows desktop
application to automatically lock the vault after
five minutes of inactivity.

Verified that MFA was required during a new login
and that the vault automatically locked after the
configured timeout period.

Both security controls functioned as expected.

### Issues Encountered

No issues were encountered while configuring
multifactor authentication, recovery options,
or automatic vault locking.

### Troubleshooting Performed

No troubleshooting was required during this stage.

All security controls were configured successfully
and functioned as expected during verification testing.

### Verification

1. Confirmed that authenticator-based MFA was enabled
   in the Bitwarden security settings.
 
2. Opened a new private browser session and verified
   that Bitwarden requested an authentication code
   during login.
 
3. Successfully authenticated using the configured
   authenticator application.
 
4. Confirmed that the recovery code was securely
   stored outside the Bitwarden vault.
 
5. Verified that the browser extension automatically
   locked after five minutes of inactivity.
 
6. Verified that the Windows desktop application
   automatically locked after the configured timeout.
 
The tests confirmed that the implemented security
controls were functioning as intended.


### Verification Evidence

**Test 1:** Multifactor Authentication

**Objective:**
Verify that MFA is required during a new login.

**Expected Result:**
Bitwarden requests an authentication code.

**Actual Result:**
Successfully verified that Bitwarden required an
additional authentication factor during login.

Used Microsoft Authenticator to generate a verification
code and successfully authenticated into the Bitwarden
vault.

This confirmed that MFA was functioning as expected.

**Screenshot:**

![Bitwarden MFA Enabled](../Screenshots/05-Bitwarden-MFA-Enabled.png)

**Test 2:** Automatic Vault Locking

**Objective:**
Verify that the vault automatically locks after
five minutes of inactivity.

**Expected Result:**
Bitwarden requires the vault to be unlocked again.

**Actual Result:**
Successfully verified that both the Bitwarden browser
extension and Windows desktop application automatically
locked after five minutes of inactivity.

Both applications required the vault to be unlocked
before accessing stored credentials.

This confirmed that the configured vault timeout
settings were functioning as expected.

**Screenshot:**

![Bitwarden Vault Timeout](../Screenshots/06-Bitwarden-Vault-Timeout.png)

### Recovery Preparation

- Recovery code obtained: Yes
- Recovery code securely stored offline: Yes
- Recovery procedure reviewed: Yes

The Bitwarden two-step login recovery code was obtained
and securely stored offline to provide an alternative
method of regaining access if the configured
authentication device becomes unavailable.

The recovery code was not stored in GitHub or
within the Bitwarden vault.

### Lessons Learned

During this stage, I gained a better understanding
of how multiple security controls work together
to protect a centralized credential repository.

Implementing multifactor authentication demonstrated
how an additional authentication factor can reduce
the risk of unauthorized access if a master password
is compromised.

Configuring automatic vault locking reinforced the
importance of protecting sensitive information when
a workstation is left unattended.

I also learned that account recovery planning is
an essential part of security implementation.
Enabling MFA without securely preserving recovery
information could result in permanent loss of access
to the credential vault.

Testing each security control helped reinforce the
importance of validating configurations rather than
assuming that enabling a setting guarantees

### Status

Completed
