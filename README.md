# CS 305 — Software Security: Portfolio Journal

**Student:** Aqua Cherie Gladden
**Course:** CS 305 — Software Security
**Artifact submitted:** `CS_305_Project_Two_Practices_for_Secure_Software_Report.docx` (Practices for Secure Software Report, Project Two)

This repository contains the completed Practices for Secure Software Report I created for Artemis Financial, along with the refactored code that goes with it. My answers to the journal reflection questions are below.

---

## 1. Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?

Artemis Financial is a financial services company and a client of Global Rain, where I worked as a software developer on the Agile Scrum team for this engagement. Artemis needed its web application to send client communications securely and to prove that data had not been changed while it traveled over the web. The problem was that the application used unencrypted HTTP transport and had no way to verify data integrity, so client information could be read or tampered with in transit. My job was to add secure communications and a cryptographic checksum that lets Artemis verify its data, and to document the process in the Practices for Secure Software Report.

## 2. What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely? What value does software security add to a company's overall well-being?

What I did best was not just running a scanner and accepting its output. I ran OWASP Dependency-Check on the Spring Boot REST service and got 293 findings covering 150 unique CVEs, then I checked every finding against the application's actual code and configuration before deciding what it meant. I suppressed 140 false positives, each with a written reason in `suppression.xml`, and I left the 10 genuine Spring and Tomcat CVEs visible instead of hiding them, with the fix documented as upgrading Spring Boot and embedded Tomcat. Coding securely matters because Artemis handles people's financial records, and one breach can expose client data, trigger regulatory penalties, and destroy trust that took years to build. Security adds value to the whole company: it protects clients, avoids the cost of a breach and the fines that follow, and keeps the business running instead of shutting it down to recover.

## 3. Which part of the vulnerability assessment was challenging or helpful to you?

The hardest part was the volume and the judgment calls. With 293 findings, I had to work through each one and decide whether the vulnerable code was actually reachable in this application. For example, several CVEs involved features the app never uses, such as YAML deserialization or reactive WebFlux, so those were false positives, but I had to prove that from the code rather than guess. The scan itself was also a challenge at first: the project shipped with dependency-check plugin version 5.3.0, which could not run at all because NIST retired the data feeds it downloads, so I had to update the plugin to version 12.1.0 before any scan would work. The most helpful part was having a before report and an after report. Comparing the two made the work checkable: the after report showed only the genuine vulnerabilities left, and every suppression had a reason attached to it.

## 4. How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

I used defense in depth, so no single control carries the whole application. The layers are: HTTPS with TLS 1.2 and TLS 1.3 on port 8443, backed by a 2048-bit RSA self-signed certificate in a PKCS12 keystore; a SHA-256 checksum endpoint (`/hash`) so data integrity can be verified; application hardening, including HTML-escaping user-supplied input to block reflected cross-site scripting, explicit UTF-8 encoding, zero-padded hex digests, and generic error messages that do not leak stack traces; and build-time supply-chain assurance through OWASP Dependency-Check wired into Maven. In the future I would keep using OWASP Dependency-Check with the NVD database and CVSS scores to assess vulnerabilities, then decide the mitigation by checking whether the vulnerable code path is actually reachable in the application. If it is reachable, the fix is to upgrade or patch the dependency; if it is not reachable, I would suppress it only with a documented reason, so the decision can be reviewed later.

## 5. How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

I tested both function and security after refactoring. The project compiled cleanly, the Spring context test passed, and the `/hash` endpoint returned the correct SHA-256 checksum, which I verified independently with Python's `hashlib` and `sha256sum` on the same data string and got an exact match. I also tested a `<script>` input to confirm it was echoed back HTML-escaped, checked that unknown paths return a 404, and confirmed the TLS 1.3 handshake with OpenSSL. To check for new vulnerabilities, I re-ran OWASP Dependency-Check on the refactored code. The scan found zero new vulnerabilities from my changes, because the refactoring added no new dependencies: the only new code is the `/hash` controller using the Java Cryptography Architecture's `MessageDigest` and Spring Web classes that were already on the classpath.

## 6. What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

The main tools were OWASP Dependency-Check (version 12.1.0) with the NVD vulnerability database, Java `keytool` for certificate generation, the Java Cryptography Architecture (`java.security.MessageDigest`) for SHA-256 hashing, and Maven for the build and the scan. The practices I will carry forward are: never write custom cryptography when a standard library exists; avoid broken hashes such as MD5 and SHA-1 and weak protocols such as SSLv3 and TLS 1.0/1.1; use the OWASP Top 10 and NIST guidance (FIPS 180-4 for SHA-256, RFC 8446 for TLS 1.3) as the standard to check against; keep a `suppression.xml` with a written reason for every suppressed finding; and always run a before-and-after scan so the effect of the work is visible.

## 7. Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

I would show the Practices for Secure Software Report itself, because it documents the full process from the vulnerability assessment through the cryptographic design, the certificate, the refactoring, and the verification. I would also show the working result: the `/hash` endpoint served over HTTPS with a verified SHA-256 checksum, and the before-and-after dependency-check reports. Those reports show more than tool output; they show judgment, because I triaged 293 findings down to the 10 genuine vulnerabilities and documented why the rest were false positives instead of hiding anything.
