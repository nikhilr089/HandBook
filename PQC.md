# **Post-Quantum Cryptography (PQC) – Step-by-step explanation**

Let's understand PQC from the basics, then connect it to HTTPS, TLS, and how your browser communicates securely with a website.

## **1. First, what is PQC?**

**PQC stands for Post-Quantum Cryptography.**

It is a new generation of cryptographic algorithms designed to protect information against attacks from both:

- Traditional computers.
- Powerful quantum computers.

To understand why we need PQC, we first need to understand how today's encryption works.

## **2. How does traditional encryption work?**

Imagine you open:

`https://www.example.com`

Your browser needs to communicate securely with the website.

Suppose the website wants to send you a secret message.

Traditional cryptography uses mathematical problems that are extremely difficult for normal computers to solve.

For example, RSA relies on the difficulty of factoring very large numbers.

Imagine:

\\[ N = p \times q \\]

You know `N`, but finding the original prime numbers `p` and `q` is computationally difficult when the numbers are sufficiently large.

This difficulty is one of the foundations of RSA security.

## **3. Why are quantum computers a problem?**

A quantum computer works differently from a traditional computer.

A sufficiently powerful, fault-tolerant quantum computer could use an algorithm called **Shor's algorithm** to efficiently solve certain mathematical problems underlying RSA and elliptic-curve cryptography.

**Traditional computer**

**RSA / ECC attack**

The relevant mathematical problems are believed to be computationally infeasible at appropriate key sizes.

**Powerful quantum computer**

**Shor's algorithm**

Can efficiently break the mathematical foundations of RSA and ECC.

This means some cryptographic systems that are secure today could become insecure.

Importantly, this does not mean quantum computers can break every type of encryption.

For example, AES symmetric encryption is affected differently. Increasing its key size can help maintain security.

## **4. What happens if we don't upgrade?**

Imagine an attacker intercepts your encrypted HTTPS communication today.

They cannot decrypt it using their current computing resources.

However, they save the encrypted data.

Years later, if they gain access to a sufficiently powerful quantum computer, they may be able to decrypt previously recorded traffic if its key exchange used vulnerable cryptography.

This is called:

**Harvest Now, Decrypt Later (HNDL).**

That's one of the major reasons PQC is important even before large-scale quantum computers exist.

## **5. How does PQC solve this problem?**

Instead of relying on mathematical problems that quantum computers can efficiently solve, PQC uses different mathematical foundations.

One important family is **lattice-based cryptography**.

### **What is lattice-based cryptography?**

Imagine a grid of points in a multidimensional mathematical space.

[What is Lattice-based Cryptography? - Utimaco](https://images.openai.com/static-rsc-4/exhQiGbVj_dU8J1hrOkkdMhJtowjhAklteOd_MPknrUX0NAY_quAGrbKmZgoYLaLB-BBhqcrJROOhXFl5ISOrd29Klbjxa5sjyAKyizWOKHhMDrXfZ6ALdr2bjGQqB-NV3ob9Z9h2HQb3mhYg8NaouaAOl06xReXJJNNPotkMlc?purpose=inline)

[utimaco.com](https://utimaco.com/service/knowledge-base/post-quantum-cryptography/what-lattice-based-cryptography?utm_source=chatgpt.com)

Some mathematical problems involving these grids are believed to be difficult for both classical and quantum computers.

PQC algorithms use these problems to build cryptographic systems.

The important distinction:

- RSA: relies on integer factorization.
- ECC: relies on elliptic-curve discrete logarithms.
- Lattice-based PQC: relies on mathematical lattice problems.

PQC is not one algorithm. It is a collection of cryptographic algorithms.

## **6. Three important PQC algorithms**

NIST standardized three major algorithms in August 2024.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://csrc.nist.gov\&sz=32)

CSRC+1



FIPS 203

**ML-KEM – Key establishment**

# **ML-KEM**

Establishes a shared secret between two parties over an insecure network.

Think of it as a quantum-resistant alternative to traditional public-key key exchange.

Earlier name: CRYSTALS-Kyber.

FIPS 204

**ML-DSA – Digital signatures**

# **ML-DSA**

Allows someone to digitally sign data so another party can verify its authenticity and integrity.

Earlier name: CRYSTALS-Dilithium.

FIPS 205

**SLH-DSA – Digital signatures**

# **SLH-DSA**

Another quantum-resistant digital signature algorithm, based on hash functions rather than lattices.

Earlier name: SPHINCS+.

Remember these three:

| Algorithm | Purpose                 |
| --------- | ----------------------- |
| ML-KEM    | Establish shared secret |
| ML-DSA    | Sign and verify         |
| SLH-DSA   | Sign and verify         |

An important distinction: ML-KEM does not directly encrypt your entire HTTP conversation. It helps both parties establish a shared secret, which is then used to derive symmetric encryption keys.

## **7. Let's understand ML-KEM step by step**

Imagine two computers:

- Alice = your browser.
- Bob = the website server.

Alice and Bob want to establish a secret key without sending that secret directly over the internet.

**Alice (Browser)**

**Bob (Server)**

**Step 1 – Bob generates keys**

Bob generates:

- Public key (PK)
- Private key (SK)

Public key – can be shared

Private key – must remain secret

**Step 2 – Bob sends his public key**

Bob sends PK to Alice over the network.

**Step 3 – Alice encapsulates a secret**

Alice uses Bob's public key to generate:

- A shared secret (SS).
- An encapsulation value (C).

**Step 4 – Alice sends C to Bob**

The encapsulation value can safely travel over the public network.

**Step 5 – Bob decapsulates**

Bob uses his private key and C to independently recover the same shared secret.

**Step 6 – Both have the same secret**

**Alice**

**Secret SS**

**Bob**

**Secret SS**

Shared secret established

The important point is that the shared secret itself is never transmitted across the network.

This process is called **Key Encapsulation Mechanism (KEM)**.

## **8. What happens after generating the shared secret?**

Now both computers use that secret to derive symmetric encryption keys.

For example:

- AES-256 encrypts your actual data.
- AES-GCM provides authenticated encryption.
- The same derived key material is used to establish secure communication on both sides.

Why not use ML-KEM to encrypt every message?

Because symmetric encryption algorithms such as AES are generally much faster and more efficient for large amounts of data.

So the architecture looks like this:

**ML-KEM**

Establish shared secret

**Key derivation (KDF)**

Derive encryption keys

**AES-256-GCM**

Encrypt and authenticate data

Secure communication

## **9. How does PQC work with HTTPS?**

Now let's connect everything to something you already use daily.

When you visit `https://www.google.com`, your browser and the server establish a secure TLS connection.

A simplified PQC-enabled TLS handshake looks like this:

## **PQC-enabled HTTPS handshake**

**Browser**

**Web server**

1. **Client Hello**

   Browser tells the server which TLS versions and cryptographic algorithms it supports, including a PQC or hybrid key exchange option.
2. **Server Hello**

   Server selects a mutually supported key exchange method.
3. **PQC key exchange**

   Browser and server perform ML-KEM-based key establishment, potentially combined with traditional ECDH.
4. **Server authentication**

   Browser verifies the server's certificate and signature. PQC digital signatures such as ML-DSA can be used as part of a broader migration.
5. **Session keys**

   Both sides derive matching traffic encryption keys.
6. **Encrypted HTTP traffic**

   Browser and server communicate using symmetric authenticated encryption.

Secure TLS session established

### **What is hybrid cryptography?**

This is particularly interesting.

Instead of immediately replacing traditional cryptography, systems can combine two approaches:

- Traditional ECDH key exchange.
- Quantum-resistant ML-KEM key exchange.

The resulting secret is derived using both contributions.

Why?

If one algorithm turns out to have a weakness, the other can provide protection, assuming the hybrid construction is implemented correctly.

This is called **Hybrid Post-Quantum Cryptography**.

## **10. Traditional HTTPS vs PQC HTTPS**

| Feature            | Traditional                              | PQC-enabled                              |
| ------------------ | ---------------------------------------- | ---------------------------------------- |
| Key exchange       | ECDH                                     | ML-KEM / Hybrid                          |
| Digital signatures | RSA / ECDSA                              | ML-DSA / SLH-DSA                         |
| Data encryption    | AES                                      | AES                                      |
| Quantum resistance | Not against Shor's algorithm for RSA/ECC | Designed to resist known quantum attacks |

PQC does not mean replacing every cryptographic component. It means replacing vulnerable components with quantum-resistant alternatives.

## **11. Where is the technology today?**

As of December 2026, NIST's three principal standards are:

- FIPS 203 – ML-KEM
- FIPS 204 – ML-DSA
- FIPS 205 – SLH-DSA

Organizations are now migrating their infrastructure towards these standards.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://csrc.nist.gov\&sz=32)

CSRC+1



## **12. Let's test your understanding**

**PQC knowledge check**

0/4 answered

**1. Which algorithm is primarily responsible for establishing a shared secret?**

ML-KEM

ML-DSA

AES

**2. Which algorithm is used for digital signatures?**

AES-256

ML-DSA

ML-KEM

**3. Does PQC replace AES completely?**

Yes

No

**4. What is Harvest Now, Decrypt Later?**

Encrypting data twice

Saving encrypted traffic today to decrypt it in the future

Generating quantum keys

Check answers

## **What I suggest learning next**

Since you're working with C# and .NET, I'd recommend learning PQC practically rather than stopping at theory.

A good next exercise would be:

1. Generate ML-KEM public and private keys.
2. Exchange the public key between two C# applications.
3. Generate a shared secret using encapsulation.
4. Recover the secret on the other application.
5. Compare both shared secrets.
6. Use the derived key with AES-256-GCM to encrypt and decrypt a message.

That will give you a real understanding of how quantum-resistant cryptography works inside a software application.


# **3 algorithm**

# **PQC: ML-KEM, ML-DSA and SLH-DSA – Step by Step**

Let's go deeper into the three NIST-standardized Post-Quantum Cryptography algorithms.

We'll use the same two computers throughout:

- **Alice:** Your client application.
- **Bob:** A remote server.

First, understand that these three algorithms solve two different problems:

Key establishment

**ML-KEM (FIPS 203)**

Alice and Bob establish a shared secret without transmitting that secret directly.

Digital signatures

**ML-DSA (FIPS 204)**

Alice digitally signs information. Bob verifies that the signature is valid.

Digital signatures

**SLH-DSA (FIPS 205)**

Alice signs information using a hash-based signature system. Bob verifies it.

# **Part 1 – ML-KEM (Key Encapsulation Mechanism)**

This is probably the most important one to understand first because it is relevant to establishing secure HTTPS connections.

## **Step 1. Bob generates two keys**

Bob generates:

- Public key (PK)
- Private key (SK)

The public key can be shared with anyone.

The private key must remain secret.

**Bob – Server**

**Public key**

Shareable

**Private key**

Secret

## **Step 2. Bob sends the public key to Alice**

Bob sends his public key over the internet.

Alice receives it.

An attacker could also intercept this public key. That's not a problem by itself, because the public key is not secret.

However, Alice still needs to authenticate Bob's identity. ML-KEM alone does not authenticate the server.

## **Step 3. Alice encapsulates a secret**

This is the interesting part.

Alice uses Bob's public key and runs the ML-KEM encapsulation operation.

It produces two outputs:

1. Shared secret (SS)
2. Ciphertext (C)

**Alice – Client**

**Bob's public key**

**Encapsulation**

**Shared secret**

SS

**Ciphertext**

C

Alice keeps the shared secret and sends the ciphertext to Bob.

## **Step 4. Bob decapsulates the ciphertext**

Bob receives the ciphertext from Alice.

He uses:

- His private key.
- The received ciphertext.

He performs the decapsulation operation.

This produces the same shared secret.

**Bob – Server**

**Private key**

**Ciphertext**

**Recovered shared secret**

SS

## **Step 5. Both computers now have the same secret**

**Alice**

# **SS**

Generated through encapsulation

**Bob**

# **SS**

Recovered through decapsulation

Now both sides can derive encryption keys using a key derivation function (KDF).

Those keys can be used with AES-256-GCM to encrypt and authenticate actual application data.

**Important:** ML-KEM establishes a shared secret. It does not directly encrypt all your messages.

# **Part 2 – ML-DSA (Digital Signature Algorithm)**

ML-DSA solves a different problem.

Suppose you develop a C# application and distribute an update to customers.

How can customers confirm that:

- The update genuinely came from you?
- Nobody modified the update?
- The signature was created by someone possessing your private signing key?

ML-DSA provides a quantum-resistant digital signature mechanism.

Its earlier name was **CRYSTALS-Dilithium**.

## **Step 1. Alice generates two keys**

Alice generates:

- Public verification key (PK).
- Private signing key (SK).

**Alice – Software developer**

**Public key**

Distribute

Bob can use this to verify signatures.

**Private key**

Keep secret

Used to create signatures.

## **Step 2. Alice prepares a message**

Suppose Alice wants to distribute:

`MyApplication_v1.0.exe`

She wants to sign this application.

The signing algorithm processes the message and uses the private key to produce a digital signature.

Unlike RSA signatures, ML-DSA uses lattice-based mathematical structures and a signing procedure involving randomness and rejection sampling.

## **Step 3. Alice generates a digital signature**

Conceptually:

\\[ Signature=Sign(SK,Message) \\]

The output is a signature associated with the message.

**Alice's signing process**

**Application file**

**ML-DSA + private signing key**

**Digital signature**

Alice distributes two things:

1. Application file.
2. Digital signature.

The public verification key must also be available to the recipient through a trusted channel.

## **Step 4. Bob verifies the signature**

Bob downloads the application and its signature.

He already has Alice's trusted public key.

He executes the verification operation:

\\[ Verify(PK,Message,Signature) \\]

The algorithm checks whether the signature is valid for that particular message and public key.

**Bob's verification process**

Application + Digital signature

ML-DSA verification + Public key

**Valid**

Signature matches.

**Invalid**

Verification fails.

## **Step 5. What if someone modifies the application?**

Imagine an attacker modifies:

`MyApplication_v1.0.exe`

to:

`MyApplication_v1.0_modified.exe`

Even a small change to the signed content will cause signature verification to fail, except with a negligible probability of a cryptographic collision or forgery.

This protects:

- Software distribution.
- Firmware updates.
- Digital documents.
- Authenticity of signed data.
- Integrity of signed data.

Key concept

ML-DSA does not encrypt the application. Anyone can read it. It proves that the signed content has a valid signature under the trusted public key.

# **Part 3 – SLH-DSA (Stateless Hash-Based Digital Signature)**

Now let's understand the third algorithm.

SLH-DSA also provides digital signatures, but its mathematical foundation is completely different from ML-DSA.

Its earlier name was **SPHINCS+**.

- ML-DSA uses lattice-based cryptography.
- SLH-DSA uses hash-based cryptography.

## **Step 1. Alice generates two keys**

Just like ML-DSA, Alice generates:

- Public key.
- Private key.

However, the construction is based on cryptographic hash functions.

Examples of hash functions used in its standardized parameter sets include SHA-256 and SHAKE256.

## **Step 2. Alice prepares the message**

Suppose Alice wants to sign:

`Firmware_Update_v2.bin`

The algorithm processes the message through cryptographic hash operations.

The hash functions produce fixed-length outputs from the input data.

For example:

\\[ H(Message)=Digest \\]

Even a small change in the message should produce a substantially different digest.

## **Step 3. How does SLH-DSA create signatures?**

This is where SLH-DSA becomes interesting.

It uses several hash-based structures.

Three important building blocks are:

**A. WOTS+ (Winternitz One-Time Signature Plus)**

A hash-based signature mechanism designed for signing messages using a one-time key structure.

**B. FORS (Forest of Random Subsets)**

A few-time signature construction that combines multiple hash-based authentication paths.

**C. XMSS hypertree**

A hierarchical structure of hash-based signature trees that connects the FORS signature to the public key.

[Обзор постквантовых криптостандартов США со схемами и комментариями / Хабр](https://images.openai.com/static-rsc-4/mKbvlKq_DkX292sqXfsMuszfUmcC4VwlORun64IeZJmMsM8QVqjrE3fEbAtW2zaLkLhqOx7-2q7qqUaGQXR0IYQs0QFjHsd5JDOj3RX0qf8djzrVeGj9_Q3m7Wtvi2U5BEwbMOno6exxC1TsRfqP3OYirn6eZ61DO5Pvo6-ehEM?purpose=inline)

[habr.com](https://habr.com/ru/companies/aktiv-company/articles/882490/?utm_source=chatgpt.com)

You don't need to understand every mathematical detail yet. Think of these as layers of hash-based authentication.

## **Step 4. Alice creates the signature**

Conceptually:

\\[ Signature=SLH\text{-}DSA.Sign(SK,Message) \\]

The algorithm uses the private key and hash-based structures to generate a signature.

Alice distributes the message and signature.

## **Step 5. Bob verifies the signature**

Bob uses:

- The original message.
- The signature.
- Alice's public key.

He runs:

\\[ SLH\text{-}DSA.Verify(PK,Message,Signature) \\]

If the verification succeeds, the signature is valid.

If the message has been modified, verification fails.

## **Step 6. Why is it called stateless?**

This is an important distinction.

Some hash-based signature schemes require careful tracking of which one-time signing keys have already been used.

Reusing a one-time signing key incorrectly can compromise security.

SLH-DSA is designed to be stateless: the signer does not need to maintain a persistent counter or track previously used one-time keys between signatures.

This makes its operational model simpler.

However, it has a trade-off: signatures are relatively large and signing can be slower than some alternatives.

# **Part 4 – Compare all three algorithms**

Now you have learned the three algorithms. Let's put them together.

| Feature      | ML-KEM            | ML-DSA            | SLH-DSA           |
| ------------ | ----------------- | ----------------- | ----------------- |
| Standard     | FIPS 203          | FIPS 204          | FIPS 205          |
| Earlier name | Kyber             | Dilithium         | SPHINCS+          |
| Purpose      | Key establishment | Digital signature | Digital signature |
| Foundation   | Lattice           | Lattice           | Hash functions    |
| Produces     | Shared secret     | Signature         | Signature         |
| Verification | Decapsulation     | Public key        | Public key        |

## **Part 5 – How would all three work together in a real application?**

Imagine you build a secure C# client-server application.

You want:

- Secure communication.
- Server authentication.
- Protection against modified software updates.

Here is how you could use them:

## **Your PQC-enabled application**

1\. ML-KEM

**Establish a shared secret**

Client and server establish shared key material.

2\. ML-DSA

**Authenticate the server**

The server can prove possession of its signing key using a digital signature and a trusted certificate.

3\. SLH-DSA

**Verify software updates**

The client can verify firmware or application updates signed using an SLH-DSA private key.

**Quantum-resistant cryptographic components**

These are illustrative roles, not a requirement to use all three together. In practice, a TLS deployment needs a compatible protocol, certificates, trust configuration and supported algorithms.

# **Part 6 – What should you remember?**

Think about these three questions:

1\. **How do two computers establish a secret without directly sending it?**

ML-KEM.

2\. **How do we prove that a message came from someone possessing a particular private signing key?**

ML-DSA or SLH-DSA.

3\. **Why do we need two different digital signature algorithms?**

They use different mathematical foundations. Having lattice-based and hash-based alternatives provides cryptographic diversity.

## **Part 7 – Your next practical learning exercise**

Since you're learning C# and .NET, I'd suggest building a small PQC lab.

## **PQC lab – C# client and server**

Recommended learning project

1. Generate ML-KEM key pairs.
2. Exchange public keys over TCP.
3. Encapsulate and decapsulate a shared secret.
4. Compare the resulting secrets.
5. Use AES-GCM to encrypt messages.
6. Generate ML-DSA signatures.
7. Verify signatures on the receiving application.
8. Repeat signature verification using SLH-DSA.

One implementation note: .NET's built-in cryptography APIs do not provide a universal managed API for all three algorithms across every runtime. We can use a compatible, maintained cryptographic library and check its implementation against the NIST standards.

**My recommendation:** Start by implementing ML-KEM first. Once you understand encapsulation and decapsulation in actual C# code, ML-DSA and SLH-DSA will be much easier to understand.