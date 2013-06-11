# PKCS#11 Module Specification

The PKCS#11 Module implements read/only access to keys and certificates stored on a SmartCard-HSM.

### PKCS#11 Interface
The following functions are implemented at the PKCS#11 interface
#### C_Initialize
C_Initialize does not evaluate a passed CK_C_INITIALIZE_ARGS argument.
#### C_Finalize
Terminate module and free allocated resources
#### C_GetInfo
Obtain information about the module
#### C_GetFunctionList
Get list of exported module functions
#### C_GetSlotList
Return the current list of slots, which may grow when new token or readers are attached to the system.
#### C_GetSlotInfo
Return information about a slot identified by it's slot id.
#### C_GetTokenInfo
Return information about a token inserted into a slot.
#### C_GetMechanismList
Return list of mechanisms supported by token.
The SmartCard-HSM supports
* CKM_RSA_X_509
* CKM_RSA_PKCS
* CKM_SHA1_RSA_PKCS
* CKM_SHA256_RSA_PKCS
* CKM_SHA1_RSA_PKCS_PSS
* CKM_SHA256_RSA_PKCS_PSS
* CKM_ECDSA
* CKM_ECDSA_SHA1

with RSA key sizes 1024,1536 and 2048 as well as ECDSA key sizes 196,224,256 and 320 bits.
#### C_GetMechanismInfo
Return information about a specific mechanism
#### C_InitToken
Implemented, but does not provide any functionality
#### C_InitPIN
Implemented, but does not provide any functionality
#### C_SetPIN
Implemented, but does not provide any functionality
#### C_OpenSession
Supports all types of sessions, but does not support session notifications with arguments pApplication and Notify.
#### C_CloseSession
Close a single session.
#### C_CloseAllSessions
Close all sessions.
#### C_GetSessionInfo
Get information about a specific session.
#### C_GetOperationState
Not supported
#### C_SetOperationState
Not supported
#### C_Login
Login as user (CKU_USER) or security officer (CKU_SO). Login with CKU_SO is supported but does not verify the provided code against the initialization code of the SmartCard-HSM.
#### C_Logout
Logout user or security officer
