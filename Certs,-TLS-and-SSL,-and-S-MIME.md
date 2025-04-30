# SSL/TLS Certificates vs S/MIME Certificates

This document provides a comprehensive comparison between **SSL/TLS certificates** and **S/MIME certificates**, especially in the context of GitHub usage and commit signing.

---

##  Overview

| Feature                        | SSL/TLS Certificate                         | S/MIME Certificate                          |
|-------------------------------|---------------------------------------------|---------------------------------------------|
| **Purpose**                   | Secures data in transit over HTTPS          | Secures email via encryption & digital sig. |
| **Primary Use Case**          | Website security (HTTPS)                    | Email security (authenticity + encryption)  |
| **Common Protocols**          | HTTPS, FTPS, SMTPS                          | SMTP, IMAP, POP (via S/MIME)                |
| **Format**                    | X.509 (.crt/.pem)                           | X.509 (.p7s, .pfx, .pem)                    |
| **Key Pair**                  | Public/Private                              | Public/Private                              |
| **Certificate Authorities (CA)** | Let’s Encrypt, DigiCert, etc.           | Comodo, GlobalSign, Sectigo, etc.           |
| **Common File Extensions**    | `.crt`, `.pem`, `.key`                      | `.p12`, `.pfx`, `.cer`, `.pem`              |
| **Trust Anchor Location**     | OS/browser trusted root store               | Email clients (Outlook, Thunderbird, etc.)  |
| **Revocation**                | CRL, OCSP                                   | CRL, OCSP                                   |
| **Signature Purpose**         | Verify server identity                      | Verify sender identity                      |
| **Encryption Purpose**        | Protect data in transit                     | Protect email content                       |
| **GitHub Use Case**           | HTTPS communication                         | Git commit/email signing (with restrictions)|

---

## 📁 SSL/TLS on GitHub

GitHub uses **TLS certificates** to secure all web traffic on `https://github.com`.

- These certificates are issued by trusted Certificate Authorities (e.g., DigiCert).
- They ensure encrypted communication between your browser and GitHub servers.
- Not used for code or commit signing.

---

## 📧 S/MIME and GitHub

You can use **S/MIME certificates** to sign your Git commits and tags. GitHub will verify them, provided the cert:

- Is issued by a trusted public CA
- Has not expired or been revoked
- Matches the email in your GitHub account

> ℹ️ S/MIME is **less commonly used** than GPG for commit signing on GitHub.

---

## 🧪 How to Sign a Commit with S/MIME

> Requires a valid S/MIME certificate (usually with a `.p12`, `.pfx`, or `.pem` format).

1. Install the certificate on your system.
2. Export the public certificate as `.pem` or `.cer`.
3. Configure Git to use S/MIME:

```bash
# Global Git settings
git config --global user.name "Alice Example"
git config --global user.email "alice@example.com"
git config --global gpg.format smime
git config --global user.signingkey /path/to/cert.pem
```

4. Sign your commit:

```bash
git commit -S -m "Signed with S/MIME"
```

5. Push the commit. GitHub will verify and show the "Verified" badge if successful.

---

## ✅ Example Output on GitHub

When successful, GitHub will show:

```
Verified
This commit was signed with a verified signature.
```

If the cert is not trusted or mismatched:

```
Unverified
The email used in this commit does not match any verified emails on your GitHub account.
```

---

## 🆚 Summary Table

| Use Case                    | SSL/TLS Cert | S/MIME Cert |
|----------------------------|--------------|-------------|
| GitHub website (HTTPS)     | ✅ Yes       | ❌ No        |
| Email signing              | ❌ No        | ✅ Yes       |
| Git commit signing         | ❌ No        | ✅ Yes       |
| Most common on GitHub      | ✅ TLS       | ❌ Rare      |
| Visible "Verified" badge   | ❌ No        | ✅ Yes       |

---

## 📎 See Also

- [GitHub Docs: About commit signature verification](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)
- [OpenSSL for certificate conversion](https://www.openssl.org/docs/)
- [GPG vs S/MIME for Git](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work)

---
