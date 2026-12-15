Generate RSA Keys - 2048 bit keys length
 
	static void GenerateKeys(string privateKeyPath, string publicKeyPath)
	{
	    using (RSA rsa = RSA.Create(2048)) // Create an RSA key with 2048-bit length
	    {
	        // Export and save the private key
	        var privateKey = rsa.ExportRSAPrivateKey();
	        File.WriteAllBytes($"{AppDomain.CurrentDomain.BaseDirectory}\\privateKey.txt", privateKey);
	 
	        // Export and save the public key
	        var publicKey = rsa.ExportRSAPublicKey();
	        File.WriteAllBytes($"{AppDomain.CurrentDomain.BaseDirectory}\\publicKey.txt", publicKey);
	 
	        Console.WriteLine($"Keys generated successfully!");
	        Console.WriteLine($"Private Key saved at: {privateKeyPath}");
	        Console.WriteLine($"Public Key saved at: {publicKeyPath}");
	        Console.ReadKey();
	    }
	}
To ensure the integrity of your application and verify that it has not been tampered with, you can use RSA digital signatures. The process involves signing your application during the build process and verifying the signature before execution. Here’s how you can implement this:
 
Steps to Implement RSA-Based Integrity Check
1. Generate RSA Keys
You need a private key (to sign the application) and a public key (to verify the application).
	• Use a trusted tool like OpenSSL or any RSA key generator library to create a key pair.
	• The private key should be kept secure and only used during the build process.
	• The public key can be embedded in your application or distributed separately.
 
2. Sign the Build
During the build process:
	1. Hash the build: Use a hashing algorithm like SHA-256 to create a hash of your application or build file.
	2. Sign the hash: Encrypt the hash using your private RSA key to generate a digital signature.
	3. Bundle the signature: Distribute the signature alongside the build (e.g., as a separate file or embedded in the application metadata).
 
3. Embed the Public Key in the Application
The application should have the public key embedded within it or available in a trusted location. This key will be used to verify the signature.
 
4. Verify the Signature at Runtime
When the application is run:
	1. Hash the application: Compute the hash of the application file again (same method as used during signing).
	2. Decrypt the signature: Use the embedded public key to decrypt the signature, which should yield the original hash.
	3. Compare hashes: If the hash matches the one calculated at runtime, the application is verified and untampered. Otherwise, terminate execution.
 
5. Implementation Example (C#)
Here’s an example using .NET:
Signing the Build
using System;
 using System.IO;
 using System.Security.Cryptography;
public class Signer
 {
     public static void SignFile(string inputFile, string privateKeyFile, string signatureFile)
     {
         using (RSA rsa = RSA.Create())
         {
             // Load private key
             rsa.ImportRSAPrivateKey(File.ReadAllBytes(privateKeyFile), out _);
// Compute hash of the file
             byte[] fileData = File.ReadAllBytes(inputFile);
             byte[] hash = SHA256.Create().ComputeHash(fileData);
// Sign the hash
             byte[] signature = rsa.SignHash(hash, HashAlgorithmName.SHA256, RSASignaturePadding.Pkcs1);
// Save the signature
             File.WriteAllBytes(signatureFile, signature);
         }
     }
 }
Verifying the Signature
using System;
 using System.IO;
 using System.Security.Cryptography;
public class Verifier
 {
     public static bool VerifyFile(string inputFile, string publicKeyFile, string signatureFile)
     {
         using (RSA rsa = RSA.Create())
         {
             // Load public key
             rsa.ImportRSAPublicKey(File.ReadAllBytes(publicKeyFile), out _);
// Compute hash of the file
             byte[] fileData = File.ReadAllBytes(inputFile);
             byte[] hash = SHA256.Create().ComputeHash(fileData);
// Load the signature
             byte[] signature = File.ReadAllBytes(signatureFile);
// Verify the signature
             return rsa.VerifyHash(hash, signature, HashAlgorithmName.SHA256, RSASignaturePadding.Pkcs1);
         }
     }
 }
 
6. Securing Runtime Verification
	• Ensure the public key is hardcoded in a secure way within your application.
	• Use anti-tampering measures (e.g., obfuscation, runtime checks) to protect the verification logic.
 
How It Works
	1. During deployment, you provide the build and the signature to the support guy.
	2. At runtime, the application computes its own hash, verifies it with the public key, and compares it with the decrypted signature.
	3. If any tampering occurs (e.g., modification of the build), the verification will fail, and the application will not run.
This method ensures integrity and prevents unauthorized modifications effectively.
 
From <https://chatgpt.com/c/674fe302-f3f8-800b-80b0-e4a4c064353a> 
To create an RSA certificate and use it for signing and verification, follow these steps. We'll use a self-signed certificate in this example, as it includes both the public key and metadata (such as subject and validity period). The private key is used for signing, and the public key (from the certificate) is used for verification.
 
Step 1: Generate the Certificate
You can create a self-signed RSA certificate using the dotnet SDK, OpenSSL, or PowerShell. Here’s how to do it using OpenSSL.
Using OpenSSL
	1. Generate a Private Key:
 openssl genpkey -algorithm RSA -out private_key.pem -pkeyopt rsa_keygen_bits:2048
	2. Generate a Certificate Signing Request (CSR):
 openssl req -new -key private_key.pem -out request.csr
		○ Fill in the required details (e.g., country, organization, common name).
	3. Create a Self-Signed Certificate:
 openssl x509 -req -in request.csr -signkey private_key.pem -out certificate.crt -days 365
Now you have:
	• private_key.pem: Your private key.
	• certificate.crt: Your self-signed certificate (contains the public key).
 
Step 2: Signing Data with the Private Key
Use the private key to sign data or files.
C# Example for Signing
using System;
 using System.IO;
 using System.Security.Cryptography;
public class RSASignature
 {
     public static byte[] SignData(string filePath, string privateKeyPath)
     {
         // Read the file to sign
         byte[] fileData = File.ReadAllBytes(filePath);
// Compute hash of the file
         byte[] hash = SHA256.Create().ComputeHash(fileData);
// Load the private key
         using (RSA rsa = RSA.Create())
         {
             string privateKeyPem = File.ReadAllText(privateKeyPath);
             rsa.ImportFromPem(privateKeyPem);
// Sign the hash
             return rsa.SignHash(hash, HashAlgorithmName.SHA256, RSASignaturePadding.Pkcs1);
         }
     }
 }
 
Step 3: Verifying the Signature with the Certificate
Use the public key from the certificate to verify the signature.
C# Example for Verification
using System;
 using System.IO;
 using System.Security.Cryptography;
public class RSAVerification
 {
     public static bool VerifyData(string filePath, string certificatePath, byte[] signature)
     {
         // Read the file to verify
         byte[] fileData = File.ReadAllBytes(filePath);
// Compute hash of the file
         byte[] hash = SHA256.Create().ComputeHash(fileData);
// Load the certificate
         using (RSA rsa = RSA.Create())
         {
             string certificatePem = File.ReadAllText(certificatePath);
             rsa.ImportFromPem(certificatePem);
// Verify the signature
             return rsa.VerifyHash(hash, signature, HashAlgorithmName.SHA256, RSASignaturePadding.Pkcs1);
         }
     }
 }
 
Step 4: Use the Functions
Here’s how to use the signing and verification functions.
Signing
string filePath = "application.exe";     // File to sign
 string privateKeyPath = "private_key.pem"; // Path to private key
 string signaturePath = "signature.sig";  // Path to save the signature
// Sign the file
 byte[] signature = RSASignature.SignData(filePath, privateKeyPath);
// Save the signature
 File.WriteAllBytes(signaturePath, signature);
 Console.WriteLine("Signature generated.");
Verification
string filePath = "application.exe";      // File to verify
 string certificatePath = "certificate.crt"; // Path to certificate
 string signaturePath = "signature.sig";   // Path to signature file
// Load the signature
 byte[] signature = File.ReadAllBytes(signaturePath);
// Verify the signature
 bool isValid = RSAVerification.VerifyData(filePath, certificatePath, signature);
Console.WriteLine(isValid ? "Signature is valid." : "Signature is invalid!");
 
Explanation
	1. Self-Signed Certificate:
		○ The certificate.crt contains the public key and metadata.
		○ You distribute this file with your application for verification.
	2. Private Key:
		○ The private_key.pem is used for signing. This must be kept secure and should not be shared.
	3. Signature:
		○ The .sig file is the encrypted hash of the file, signed using the private key.
	4. Verification:
		○ The public key from the certificate is used to verify that the signature matches the hash of the file.
 
Advanced Options
	• Certificate in PEM Format: If you want the certificate in PEM format, you can use the following OpenSSL command:
 openssl x509 -outform pem -in certificate.crt -out certificate.pem
	• Add Certificate Metadata: During the CSR creation, you can specify metadata such as organization name and validity period.
Let me know if you need further clarification!
 

## RSA Encryption

### Steps
1. Choose 2 Prime Numbers called `p` and `q`
2. Multiply them and get Highest Common Factor `HCF` called `N`
3. Get `Φ` value of `N` called Φ(N) here Φ means - No of numbers which are not common factors
4. Find Encryption Key called `e`
5. Find Decryption Key called `d`


### Formula
1. Initialize 2 Prime `p` and `q`
2. Find `N = pq`
3. Find `Φ(N) = (p-1)(q-1)`
4. Encryption key `e` is `1 < e < Φ(N)` and `Co prime with Φ(N) and N`
5. Equation to find `d` is `ed mod Φ(N) = 1`

### Sample
Assume *`p = 13`* and *`q = 23`*

Let's find `N` and `Φ(N)`

*`N = pq = (13 * 23) = 299`*  
*`Φ(N) = (p-1)(q-1) = (12 * 22) = 264`*

Lets find Encryption Key, As per rule, encryption key should be between `1` and `Φ(N)` not inclusive. Also should be `co prime with N and Φ(N)`.
So here I consider *`e = 19`* which satisfy these rules.

Now as per equation `ed mod Φ(N) = 1`, I consider *`d = 139`* which satisfies and resulted as 1.
so *`(19 * 139) mod 264 = 1`*

Finally we got below values  
`p = 13`   
`q = 23`  
`N = 299`  
`Φ(N) = 264`  
`e = 19`  
`d = 139`  

`Note` - `Encrypting value ie integer should be within N`

### Encryption

Formula for encryption is `encrypted = (data ** e) mod N`

### Decryption

Formula for decryption is `decrypted = (encrypted ** d) mod N`  

### Sample Test
Example 1:
Considering *`data = 238`*

`encrypted = (238 ** 19) mod 299 = 4`
`decrypted = (4 ** 139) mod 299 = 238`


Example 2:
Considering *`data = 67`*

`encrypted = (67 ** 19) mod 299 = 89`
`decrypted = (89 ** 139) mod 299 = 67`