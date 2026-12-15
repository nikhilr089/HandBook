# SSL, TLS, and Digital Certificates

## What are SSL and TLS?

SSL (Secure Sockets Layer) and TLS (Transport Layer Security) are cryptographic protocols that protect communication over a network.

When a browser shows a padlock and uses `https://`, it is generally using TLS to provide:

- **Privacy:** Encrypts data such as passwords and payment information.
- **Integrity:** Detects whether data was altered during transmission.
- **Authentication:** Helps verify that the client is communicating with the intended server.

## What is the difference between SSL and TLS?

| Feature | SSL | TLS |
|---|---|---|
| Status | Deprecated and insecure | Modern security standard |
| History | Created by Netscape in the 1990s | Developed by the IETF |
| Security | Vulnerable to historical attacks | TLS 1.2 and TLS 1.3 provide modern security |
| Common usage | Legacy systems only | HTTPS, email, VPNs, APIs, and other services |

TLS is the successor to SSL and is the protocol used on modern websites. The term **SSL certificate** is still common, but a certificate used today generally establishes a TLS connection.

## How does a TLS handshake work?

A TLS handshake establishes the secure session before application data is exchanged.

1. **Client Hello:** The browser says which TLS versions and cipher suites it supports.
2. **Server Hello:** The server selects a TLS version and encryption configuration.
3. **Certificate exchange:** The server presents its certificate chain.
4. **Authentication:** The browser verifies the server certificate and domain name.
5. **Key exchange:** The browser and server establish shared session secrets.
6. **Encrypted communication:** Both sides use session keys for symmetric encryption.

```text
Browser
  1. Client Hello
  2. Validate server certificate
  3. Establish shared session key
  4. Encrypt application data

Server
  1. Server Hello
  2. Send certificate chain
  3. Establish shared session key
  4. Decrypt application data
```

TLS 1.3 makes key negotiation faster and improves forward secrecy.

## Why are digital certificates needed?

A TLS certificate binds a public key to an identity, usually a domain name.

Certificates provide three main capabilities:

| Purpose | What it does |
|---|---|
| Encryption | Protects transmitted data from passive interception |
| Authentication | Helps prove that the server owns the claimed domain |
| Trust and integrity | Allows trusted CAs to attest to the server identity and certificate contents |

At a banking site, for example, the certificate and the padlock indicate that the browser verified the server and established a protected connection.

## How does Company X prepare a certificate?

Company X generally follows this setup process:

1. **Generate a key pair**

   The server creates a private key and a public key.

   - The private key remains secret on the server.
   - The public key is included in the certificate request.

2. **Create a certificate signing request (CSR)**

   Company X combines its public key and identity information, such as domain names, into a CSR.

3. **Choose a certificate authority (CA)**

   The CSR is sent to a trusted CA such as DigiCert or Let's Encrypt.

4. **Complete domain or organization validation**

   The CA verifies control of the domain and, when required, additional organization information.

5. **Receive and install the certificate**

   The CA issues a signed certificate. Company X installs:

   - The server certificate
   - The intermediate certificate chain
   - The matching private key

The private key is never sent to the CA.

## What is an ACME certificate lifecycle?

ACME (Automatic Certificate Management Environment) allows compatible systems to automatically request, validate, install, and renew certificates.

Automated renewal reduces downtime caused by expired certificates and helps enforce shorter certificate lifetimes.

## What is the trusted root store?

The trusted root store is a collection of CA certificates maintained by an operating system or browser.

It contains the public keys and certificate identities of trusted root CAs.

Examples include:

- DigiCert
- Sectigo
- Microsoft
- Apple
- Mozilla

Some browsers use the operating system trust store, while browsers such as Firefox also maintain their own trust configuration.

## How do root, intermediate, and server certificates form a chain?

The chain of trust usually has three levels:

```text
Root CA
  ↑ signs
Intermediate CA
  ↑ signs
Company X server certificate
```

| Certificate | Role |
|---|---|
| Root CA | Trust anchor stored in the device's root store |
| Intermediate CA | Issued and signed by the root; performs routine certificate issuance |
| Company X | Issued and signed by an intermediate; identifies the website |

The root private key is normally kept highly protected and mostly offline. Intermediate CAs operate with more limited, but still securely managed, private keys.

## Why does a certificate chain have intermediate CAs?

Intermediate CAs reduce the risk associated with direct server certificate issuance.

If an intermediate is compromised:

1. The intermediate certificate can be revoked or removed.
2. The root remains safe.
3. Devices do not need to replace the root certificate.

If the root private key were compromised, the impact could be much larger.

## Does my computer need to trust every website?

No. Your computer trusts a relatively small set of root CAs. The server presents the intermediate and server certificates during the TLS handshake, allowing the browser to build a path to a trusted root.

The browser performs this sequence:

1. Reads the Company X certificate.
2. Reads the issuer name.
3. Uses the intermediate public key to verify the Company X certificate signature.
4. Verifies that the intermediate is signed by a trusted root.
5. Uses the root public key stored locally to verify the intermediate certificate.
6. Checks the domain name, validity period, revocation status, key usage, and other constraints.

If every check succeeds, the browser considers the server certificate valid.

## How does the browser verify that Company X owns its key?

A valid chain proves that a trusted CA signed a certificate containing Company X's public key. It does not alone prove that the server at the other end controls the matching private key.

During the handshake, the browser challenges the server to prove possession:

1. The browser and server exchange protocol parameters.
2. The server proves it controls the private key associated with the certificate.
3. The browser verifies the proof using the certificate's public key.
4. Both sides derive a shared session key.

Only then does application data begin.

## Can I view a website's certificate chain?

Yes.

In most browsers:

1. Open the website.
2. Click the padlock or connection icon.
3. Open the connection or certificate details.
4. Find **Certificate**, **Certification Path**, or **Certificate Hierarchy**.

The display should show:

```text
Root CA
  └── Intermediate CA
        └── Company X
```

## What cryptographic algorithm does Company X use?

The certificate may use several different algorithms:

| Algorithm | Advantages | Limitations |
|---|---|---|
| RSA | Broad compatibility and simple deployments | Larger keys and generally slower operations |
| ECDSA | Smaller keys and fast signing | Older systems may lack compatibility |
| EdDSA | Fast with small keys | Support is more limited in some environments |

RSA remains common because it works broadly. ECDSA is also widely used for modern, high-performance websites.

## How do RSA and ECDSA key sizes compare?

```text
RSA 2048-bit or 3072-bit key
ECDSA 256-bit key
EdDSA 255/256-bit key
```

The numbers cannot be compared directly, but equivalent security levels can be obtained with much smaller elliptic-curve keys than RSA keys.

## What is the TLS public-key algorithm?

There are two related choices:

- **Certificate signing algorithm:** RSA, ECDSA, or EdDSA signs the certificate.
- **Key exchange algorithm:** ECDHE or ML-KEM may establish the session secret.

A browser can display the certificate's public-key algorithm separately from the handshake's key exchange and bulk encryption algorithms.

## What about post-quantum cryptography?

RSA and elliptic-curve algorithms are vulnerable to a sufficiently powerful quantum computer.

Post-quantum cryptography is designed to resist those attacks. A hybrid approach combines:

- A traditional algorithm, such as ECDSA
- A post-quantum or quantum-resistant algorithm

The goal is to preserve compatibility today while protecting against future cryptographic threats.

## How can I inspect the public-key algorithm in a browser?

1. Click the padlock.
2. Open **Connection is secure** or **Certificate is valid**.
3. Open certificate details.
4. Look for:
   - Public Key Algorithm
   - Public Key Size
   - Signature Algorithm
   - TLS version
   - Cipher suite

The result may show values such as RSA 2048 bits or elliptic curve ECDSA.

## What are the browser's responsibilities?

| Responsibility | Purpose |
|---|---|
| Validate certificate chain | Builds trust toward a configured root |
| Verify domain name | Prevents certificates for one site from being used at another |
| Check validity period | Rejects expired or not-yet-valid certificates |
| Check revocation | Detects certificates that should no longer be trusted |
| Verify algorithms and constraints | Rejects unsafe or unauthorized usage |
| Establish session keys | Creates encrypted communication |

## What are the CA's responsibilities?

The CA verifies domain or organizational identity and signs certificates using an intermediate private key.

The CA should:

- Perform appropriate validation.
- Secure its signing infrastructure.
- Publish certificate status and revocation information.
- Rotate or revoke intermediates when needed.
- Follow applicable CA/B Forum and platform policies.

## What are Company X's responsibilities?

Company X must:

- Protect the server private key.
- Configure the full certificate chain.
- Select secure TLS versions and cipher suites.
- Renew certificates before expiration.
- Revoke certificates if a private key is compromised.
- Disable weak or obsolete protocols.

## What should I remember?

A website does not become trusted merely because it has a public key.

The complete trust process is:

```text
Company X private key
  proves ownership of
Company X public key
  included in
Company X certificate
  signed by
Intermediate CA
  signed by
Root CA
  public key stored in
Browser or operating-system trust store
```
