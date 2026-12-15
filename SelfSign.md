# Self-Signed HTTPS Certificate Setup

## How do you create a simple HTTPS server?

A .NET `HttpListener` can listen for HTTPS traffic on a local port.

```csharp
public class SimpleHttpServer
{
    private HttpListener _listener;

    public void Start()
    {
        _listener = new HttpListener();
        _listener.Prefixes.Add("https://localhost:5000/");
        _listener.Start();

        Task.Run(() =>
        {
            while (_listener.IsListening)
            {
                var context = _listener.GetContext();

                byte[] buffer =
                    Encoding.UTF8.GetBytes("Its working");

                context.Response.ContentType = "text/plain";
                context.Response.OutputStream.Write(
                    buffer,
                    0,
                    buffer.Length);

                context.Response.Close();
            }
        });
    }

    public void Stop()
    {
        _listener.Stop();
        _listener.Close();
    }
}
```

Before this listener is accessible through HTTPS, Windows HTTP.sys must be configured with a certificate binding.

## How do you create a self-signed certificate?

On Windows, use PowerShell:

```powershell
New-SelfSignedCertificate `
    -Subject "CN=api.crt.com" `
    -DnsName "api.crt.com" `
    -CertStoreLocation "cert:\LocalMachine\My" `
    -KeyAlgorithm RSA `
    -KeyLength 2048 `
    -NotAfter (Get-Date).AddYears(100)
```

The command:

- Creates a 2048-bit RSA certificate.
- Adds `api.crt.com` as a DNS subject alternative name.
- Stores the private and public key pair in the Local Machine Personal store.
- Sets a long-lived validity period.

The certificate thumbprint uniquely identifies the certificate in the local certificate store.

Example output:

```text
Thumbprint: E4B55DD2DE49C55C20CE15A03F14E0E4B2797581
Subject:    CN=CRT.Certificate
```

## How do you export a PFX certificate?

A PFX file contains the certificate and private key. It is protected by a password.

```powershell
$pwd = ConvertTo-SecureString `
    "eC@sh001adm1n" `
    -Force `
    -AsPlainText

$cert = Get-ChildItem "cert:\LocalMachine\My" |
    Where-Object {
        $_.Thumbprint -eq
        "E4B55DD2DE49C55C20CE15A03F14E0E4B2797581"
    }

Export-PfxCertificate `
    -Cert $cert `
    -FilePath "C:\certs\crt_selfsign.pfx" `
    -Password $pwd
```

Example result:

```text
File: crt_selfsign.pfx
Size: 2677 bytes
```

Keep PFX files secure because they contain private keys.

## How do you export a CER certificate?

A CER file normally contains the public certificate only:

```powershell
Export-Certificate `
    -Cert $cert `
    -FilePath "C:\certs\crt_selfsign.cer"
```

Example result:

```text
File: crt_selfsign.cer
Size: 788 bytes
```

## What is the difference between PFX and CER?

| Format | Contains private key | Typical use |
|---|---|---|
| PFX/P12 | Yes | Install a certificate on the HTTPS server |
| CER/CRT | No, public certificate only | Install trust or distribute the public certificate |

## Where should certificates be installed?

### Server: Personal store

The server needs the PFX certificate and private key:

```powershell
Import-PfxCertificate `
    -FilePath "C:\certs\kiosk.pfx" `
    -CertStoreLocation "cert:\LocalMachine\My" `
    -Password (
        ConvertTo-SecureString "ecash@098!" `
            -AsPlainText `
            -Force
    )
```

The Personal store is generally the correct location for the server certificate.

### Client: Trusted Root store

If the client must trust a self-signed certificate, install the public CER certificate in the Trusted Root Certification Authorities store:

```powershell
Import-Certificate `
    -FilePath "C:\certs\kiosk.cer" `
    -CertStoreLocation "cert:\LocalMachine\Root"
```

The trusted-root installation tells Windows to trust the certificate for chain validation.

## Why does a server need a private key?

The server uses the private key to:

- Prove possession of the certificate identity.
- Participate in TLS key exchange.
- Decrypt or sign handshake data, depending on the TLS key exchange.

The private key must never be distributed to clients.

## Why does a client only need the public certificate?

The client uses the public certificate to:

- Verify the server's signed certificate chain.
- Validate the server identity.
- Verify possession of the server private key during the handshake.

## How do you bind a certificate to an HTTPS port?

Windows HTTP.sys can associate a certificate with an IP address and port.

```powershell
netsh http add sslcert `
    ipport=0.0.0.0:5001 `
    certhash=a8624d7282832219d0ffe2bb3094ed1088c916c0 `
    appid="{7efa04ef-2f14-407a-83f5-9c29e61ccf83}"
```

Replace:

- `5001` with the desired port.
- `certhash` with the certificate thumbprint.
- `appid` with a stable application identifier.

The certificate binding associates HTTP.sys traffic on the port with the selected certificate.

## What does `0.0.0.0` mean in the SSL binding?

`0.0.0.0` is a wildcard listener address.

The certificate may be used for requests reaching port 5001 through any IPv4 address accepted by the server.

It does not replace DNS configuration or hostname validation.

## How do you remove an SSL certificate binding?

```powershell
netsh http delete sslcert ipport=0.0.0.0:5001
```

This removes the certificate binding but does not remove the certificate from the certificate store.

## How do you reserve a URL with HTTP.sys?

For HTTP:

```powershell
netsh http add urlacl `
    url=http://sig.crt.com:5001/ `
    user=Everyone
```

This reserves the URL for HTTP.sys and grants access to the specified account.

To delete a reservation:

```powershell
netsh http delete urlacl url=https://+:5001/
```

To show URL reservations:

```powershell
netsh http show urlacl
```

To filter the result:

```powershell
netsh http show urlacl | findstr 5001
```

## How do you resolve a custom hostname?

For local testing, add a host entry to:

```text
C:\Windows\System32\drivers\etc\hosts
```

Example:

```text
127.0.0.1 api.crt.com
```

The hosts file maps a hostname to an IP address. It does not configure the TLS certificate.

The certificate DNS name must match the hostname used by the client.

## What is required on the same server and client machine?

| Requirement | Purpose |
|---|---|
| PFX in Local Machine Personal | HTTPS server must serve the private key |
| CER or PFX in Trusted Root | Client must trust the self-signed identity |
| URL reservation | HTTP.sys or the application is allowed to use the URL |
| SSL certificate binding | HTTP.sys routes HTTPS traffic to the certificate |
| Hosts entry | Resolves a custom test hostname to the local server |

## What certificate thumbprint should be used?

For HTTP.sys SSL bindings, use the certificate thumbprint without spaces.

Example:

```text
A8624D7282832219D0FFE2BB3094ED1088C916C0
```

The thumbprint identifies the exact certificate in the Windows certificate store.

## What are the self-signed certificate trust rules?

| Machine | Install |
|---|---|
| System A, server | PFX, including private key |
| System B, client | CER or public certificate |

Never give the PFX private key to a client.

## Which certificate location should contain the server certificate?

The server certificate belongs in:

```text
Local Machine
  > Personal
  > Certificates
```

The public certificate that acts as the trust anchor belongs in:

```text
Local Machine
  > Trusted Root Certification Authorities
```

## Summary

For a local HTTPS kiosk or service:

1. Create a self-signed RSA certificate.
2. Export PFX for the server.
3. Export CER for client trust.
4. Install PFX in the server's Personal store.
5. Install CER in the client Trusted Root store.
6. Configure a hosts entry if the certificate uses a custom DNS name.
7. Reserve the URL with HTTP.sys.
8. Bind the certificate to the port with `netsh http add sslcert`.
