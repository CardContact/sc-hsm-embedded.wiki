# CSP-Minidriver Specification

The CSP-Minidriver is build on top of the token interface, which is part of the [PKCS#11](wiki/PKCS11) module. It inherits card and crypto support from the PKCS#11 module.

The CSP-Minidriver is a read-only driver that exposes RSA and ECDSA private keys, public keys and certificates at it's interface. The CSP-Minidriver is based on the [Smart Card Minidriver Specification v7.07](https://msdn.microsoft.com/en-us/library/windows/hardware/dn631754(v=vs.85).aspx). It supports Windows 7, Windows 8 (8.1) and Windows 10. As it is a read-only driver, generating keys and writing certificates is not supported. Key and certificate provisioning can be done using OpenSCDP and the Smart Card Shell or via an application that supports the PKCS#11 interface. A read/write CSP for the SmartCard-HSM is available as part of the [OpenSC Project](/OpenSC/OpenSC).




