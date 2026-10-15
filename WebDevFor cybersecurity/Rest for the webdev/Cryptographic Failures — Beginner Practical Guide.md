# Cryptographic Failures — Beginner Practical Guide

## 1. What You Will Learn

- Understand cryptographic failures in web applications.
    
- Differentiate encryption, hashing, encoding, and digital signatures.
    
- Understand HTTPS, password storage, and secret management.
    
- Identify common cryptographic weaknesses during authorized testing.
    
- Learn how developers prevent these vulnerabilities.
    

## 2. What Are Cryptographic Failures?

Cryptographic failures happen when an application fails to protect sensitive information because cryptography is missing, weak, outdated, or incorrectly implemented.

Sensitive information includes:

- Passwords
    
- Session tokens
    
- Personal information
    
- Payment details
    
- API keys
    
- Private files and messages
    

**Example:** An application stores user passwords as plain text. If its database is exposed, attackers can immediately read the passwords.

Another application uses encryption but stores the encryption key in the same publicly accessible location as the encrypted data. The encryption may be strong, but its implementation is unsafe.

## 3. Four Important Concepts

### A. Encryption

Encryption transforms readable data into ciphertext using a key. The appropriate key is required to decrypt it.

Example:

`Hello → encrypted ciphertext`

**Purpose:** Protect data confidentiality.

Common algorithms include AES-GCM for symmetric encryption and established public-key cryptographic systems for specific use cases.

### B. Hashing

Hashing transforms data into a fixed-length digest. A secure hash function is designed to make recovering the original input computationally impractical.

Example:

`hello → hash digest`

Hashing is generally one-way; it is not the same as encryption.

**Password storage:** Use a password-hashing algorithm such as Argon2id, scrypt, or bcrypt with appropriate settings and salts. A fast general-purpose hash such as SHA-256 alone is not suitable for storing passwords.

### C. Encoding

Encoding changes data into another representation. It is **not encryption** and does not protect confidentiality.

Examples:

- Base64
    
- URL encoding
    
- Hexadecimal
    

Example: Base64 can represent text in a different format, but anyone can decode it without a secret key.

### D. Digital Signatures

Digital signatures help verify that data was signed by the holder of a private key and that it has not been altered, subject to the signature scheme and key validation.

They provide integrity and authenticity, not automatic confidentiality.

## 4. Where Cryptographic Failures Occur

### A. Data in Transit

Data in transit moves between a browser and a server.

**Potential weakness:** A website transmits sensitive information over unprotected HTTP.

**Why it matters:** Someone able to observe or manipulate the network traffic may read or modify the information.

**Protection:** Use HTTPS with correctly configured TLS, valid certificates, and modern protocol settings.

### B. Data at Rest

Data at rest includes information stored in databases, files, backups, and storage systems.

**Potential weakness:** Sensitive records are stored without appropriate protection.

**Protection:** Encrypt sensitive stored data when appropriate, control access, and protect the encryption keys separately.

Remember: encryption at rest does not replace access control or secure application design.

### C. Weak Password Storage

Unsafe example:

```
password = "MyPassword123"
save_to_database(password)
```

This stores the original password rather than a password hash.

A safer conceptual approach is:

```
password_hash = argon2_hash(password)
save_to_database(password_hash)
```

Here, `argon2_hash()` represents a suitable password-hashing library operation, not a built-in Python function. Real implementations should use a maintained library and its recommended verification method.

### D. Hardcoded Secrets

Unsafe example:

```
API_KEY = "secret_key_123"
```

If this code reaches a public repository, the key may be exposed.

**Protection:**

- Use a secret manager or suitable environment-based configuration.
    
- Never commit real secrets to Git.
    
- Restrict permissions and rotate exposed keys.
    
- Remember that environment variables also need appropriate access controls.
    

### E. Weak Key Management

Even a strong algorithm can become ineffective if its keys are mishandled.

Common problems include:

- Predictable or weak keys.
    
- Keys committed to source control.
    
- Keys shared with unauthorized users.
    
- Encryption keys stored beside encrypted data without adequate protection.
    
- Reusing a nonce with an algorithm that requires nonce uniqueness, such as AES-GCM.
    

**Protection:** Use a cryptographically secure random generator, follow the algorithm's key and nonce requirements, and use an established cryptographic library rather than implementing cryptography yourself.

### F. Outdated Algorithms and Incorrect TLS

Using obsolete algorithms, insecure protocol configurations, or improperly validating certificates can weaken protection.

**Protection:** Follow current platform and cryptographic-library recommendations, maintain certificates, and validate certificate chains and hostnames correctly.

## 5. How to Recognize Cryptographic Weaknesses During Testing

Only test systems you own or have explicit authorization to assess.

### Step 1: Inspect the Connection

Open browser Developer Tools and inspect the site's security information.

Check:

- Does the site use HTTPS?
    
- Is the certificate valid for the hostname?
    
- Are sensitive pages or resources being loaded over HTTP?
    

A valid HTTPS connection is important, but it does not prove that the entire application is secure.

### Step 2: Inspect Application Traffic

Use Burp Suite against an authorized test application.

Observe:

- Login requests and responses.
    
- Password-reset flows.
    
- Session cookies.
    
- API responses containing sensitive data.
    

Look for sensitive information exposed unnecessarily. Avoid copying real credentials or secrets into notes.

### Step 3: Review Cookies

Check whether session cookies have appropriate security attributes:

- `Secure` — sends the cookie only over HTTPS.
    
- `HttpOnly` — prevents JavaScript from reading the cookie directly.
    
- `SameSite` — helps control cross-site cookie sending.
    

These attributes address different risks; none substitutes for proper session management.

### Step 4: Review Exposed Data

Check authorized responses for:

- API keys or credentials accidentally included in client-side code.
    
- Passwords returned in API responses.
    
- Sensitive personal information that should not be exposed.
    
- Debug output revealing secret values.
    

Do not assume that a value is safe simply because it is encoded or difficult to read.

### Step 5: Record the Finding

For each issue, document:

1. **Observation:** What did you discover?
    
2. **Evidence:** Which authorized request or response demonstrates it?
    
3. **Impact:** What could an attacker realistically access or compromise?
    
4. **Root cause:** What design or implementation error caused it?
    
5. **Remediation:** How should the developer fix it?
    

## 6. Practical Lab Exercise

Create a small local demonstration to understand the difference between encoding and hashing.

### Exercise A: Base64 Encoding

```
import base64

message = "hello"
encoded = base64.b64encode(message.encode()).decode()
decoded = base64.b64decode(encoded).decode()

print("Original:", message)
print("Encoded:", encoded)
print("Decoded:", decoded)
```

**Observe:** The encoded value can be reversed without a secret key. Therefore, Base64 is not encryption.

### Exercise B: Hashing

```
import hashlib

message = "hello"
digest = hashlib.sha256(message.encode()).hexdigest()

print("SHA-256:", digest)
```

**Observe:** The program produces a digest. You cannot simply reverse SHA-256 to obtain the original message.

For actual password storage, use Argon2id, scrypt, or bcrypt instead of this SHA-256 demonstration.

### Exercise C: Review a Test Application

Using a local application or an intentionally vulnerable training lab, inspect its login flow and identify:

- Whether HTTPS is used.
    
- Whether secrets appear in responses.
    
- Whether session cookies have suitable attributes.
    
- Whether passwords are handled and stored securely, if you have authorized access to the relevant implementation.
    

Do not try to extract other users' secrets.

## 7. Common Mistakes

- Treating Base64 as encryption.
    
- Storing passwords as plain text.
    
- Using fast general-purpose hashes alone for password storage.
    
- Hardcoding API keys in public repositories.
    
- Assuming HTTPS fixes every security issue.
    
- Designing your own encryption algorithm.
    
- Reusing cryptographic nonces where the algorithm prohibits it.
    
- Logging passwords, session tokens, or encryption keys.
    

## 8. How Developers Prevent Cryptographic Failures

- Use well-maintained cryptographic libraries.
    
- Use modern TLS configurations.
    
- Store passwords with suitable password-hashing algorithms.
    
- Generate keys using cryptographically secure randomness.
    
- Protect keys and secrets with appropriate access controls.
    
- Validate certificates and cryptographic inputs correctly.
    
- Minimize the sensitive information collected, stored, and returned.
    
- Rotate exposed credentials and remove secrets from future code releases.
    
- Test implementations and follow current security guidance.
    

## 9. PortSwigger Practice

Start with the official Web Security Academy:

[https://portswigger.net/web-security](https://portswigger.net/web-security)

Search the topic catalogue for cryptographic issues and related labs. Cryptography is also relevant to authentication, session management, JWTs, and other topics; not every cryptographic weakness has a dedicated lab category.

For each lab, record the vulnerability, evidence, impact, and fix.

## 10. Quick Revision

- **Encryption:** Protects confidentiality and is reversible with the appropriate key.
    
- **Hashing:** Produces a digest; suitable password storage needs a password-hashing algorithm.
    
- **Encoding:** Changes representation, not confidentiality.
    
- **Digital signatures:** Help verify integrity and authenticity.
    
- **HTTPS/TLS:** Protects data in transit when correctly configured.
    
- **Key management:** Protects the keys that make encryption useful.
    
- **Cryptographic failure:** Weakness in the choice, implementation, or management of cryptography.
    

## 11. Completion Checklist

- I can explain encryption, hashing, encoding, and digital signatures.
    
- I understand why passwords need specialized password hashing.
    
- I can explain the role of HTTPS and TLS.
    
- I can identify common secret-management mistakes.
    
- I can inspect authorized HTTP traffic for sensitive-data exposure.
    
- I can document a finding with evidence, impact, and remediation.
    

## What Comes Next?

**Injection Vulnerabilities — Beyond SQL Injection**

You will learn how unsafe input handling can affect operating-system commands, interpreters, and other application components, and how to recognize these weaknesses safely in authorized labs.