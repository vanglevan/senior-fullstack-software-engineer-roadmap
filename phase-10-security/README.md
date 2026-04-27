# Phase 10 — Security Engineering (Days 101–115)

> **Senior path** | 15 days | Prerequisite: Phase 9

---

## 🎯 Outcome cuối phase

Mentee có thể:
- **Threat model** application với STRIDE — produce security backlog.
- Identify + fix **OWASP Top 10 (2025)** vulnerabilities trong code.
- Implement **secure auth** đầy đủ: OAuth2/OIDC, FIDO2/WebAuthn, MFA.
- Set up **secrets management** với Vault / External Secrets.
- Audit **supply chain** với SBOM, Sigstore, dependency scanning.
- Lead **security review** cho a feature / service.

---

## 📅 Day-by-day Outline

### Tuần 1: Threat Modeling + OWASP (Days 101–107)

**Day 101 — Threat Modeling (STRIDE + Attack Trees)**
- Why threat model + when (early design, not post-launch)
- STRIDE: Spoofing, Tampering, Repudiation, Info Disclosure, DoS, Elevation
- Data flow diagrams (DFD) for security
- Attack trees + abuser stories
- Risk scoring (DREAD or simple H/M/L)
- 🧪 EX: Threat model TaskFlow → produce 20+ threats + mitigations

**Day 102 — OWASP Top 10 (2025) Deep Dive Part 1**
- A01: Broken Access Control (most common)
- A02: Cryptographic Failures
- A03: Injection (SQL, NoSQL, LDAP, OS command, XPath)
- A04: Insecure Design
- A05: Security Misconfiguration
- 🧪 EX: Find + fix 3 OWASP issues in TaskFlow

**Day 103 — OWASP Top 10 Part 2**
- A06: Vulnerable & Outdated Components
- A07: Identification & Auth Failures
- A08: Software & Data Integrity Failures
- A09: Security Logging & Monitoring Failures
- A10: SSRF (Server-Side Request Forgery)
- 🧪 EX: Implement security headers + audit logging

**Day 104 — Authentication Deep**
- Password storage: bcrypt, argon2id, scrypt — picking parameters
- OAuth2 flows: authcode + PKCE, client credentials, device flow
- OIDC vs OAuth2 (purpose, ID token vs Access token)
- SAML (when you'll meet it: enterprise SSO)
- FIDO2 / WebAuthn (passkeys) — passwordless future
- MFA: TOTP, SMS (avoid), push notification, hardware key
- 🧪 EX: Add WebAuthn passkey support to TaskFlow

**Day 105 — Authorization Patterns**
- RBAC: simple but limited
- ABAC: attribute-based, flexible
- ReBAC: relationship-based (Google Zanzibar, OpenFGA)
- Casbin / OPA / Cedar (policy languages)
- Centralized vs decentralized authz
- Permission caching + invalidation
- 🧪 EX: Migrate TaskFlow from RBAC to OPA-based ABAC

**Day 106 — Input Validation + Injection Defense**
- Whitelist > blacklist
- Type-safe parsing (don't trust strings)
- SQL injection: parameterized queries (boring, works)
- NoSQL injection (MongoDB operators in input)
- LDAP injection
- Command injection (Runtime.exec is dangerous)
- Path traversal
- XML/XXE attacks
- Deserialization vulnerabilities (Java's history!)
- 🧪 EX: Build input validation library + apply to TaskFlow

**Day 107 — XSS, CSRF, Clickjacking, CORS**
- XSS types: stored, reflected, DOM-based
- Content Security Policy (CSP) — strict-dynamic, nonces
- CSRF: SameSite cookies, double-submit pattern
- Clickjacking: X-Frame-Options, frame-ancestors
- CORS misconceptions (it's a relax mechanism, not a security feature)
- 🧪 EX: Configure strict CSP cho Angular app + audit

### Tuần 2: Crypto + Supply Chain + Audit (Days 108–115)

**Day 108 — Secrets Management**
- The "never commit secrets" reality (still happens)
- Vault by HashiCorp deep dive
- AWS Secrets Manager, GCP Secret Manager
- External Secrets Operator (k8s)
- Sealed Secrets
- KMS for encryption-at-rest
- Rotation strategies + zero-downtime
- 🧪 EX: Migrate TaskFlow secrets from env vars to Vault

**Day 109 — Cryptography for Engineers**
- "Don't roll your own crypto" — but understand basics
- Hashing: SHA-256, SHA-3, bcrypt, argon2 (when each)
- Symmetric: AES-256-GCM (the boring choice that works)
- Asymmetric: RSA, ECC, Ed25519
- Digital signatures + cert verification
- TLS 1.3 mechanics
- HMAC for API signing
- Common mistakes: ECB mode, weak randomness, broken comparison
- 🧪 EX: Implement signed JWT, signed webhooks, encrypted PII column

**Day 110 — Supply Chain Security**
- Dependency confusion + typosquatting attacks (real history)
- SBOM (Software Bill of Materials): SPDX, CycloneDX
- SLSA framework levels
- Sigstore: cosign, fulcio, rekor (signing without keys)
- Reproducible builds
- Trivy, Snyk, Dependabot, Renovate
- npm/Maven security: lockfiles, audit, pinning
- 🧪 EX: Generate SBOM + sign images + automate dependency updates

**Day 111 — Container Security**
- CIS Docker / Kubernetes benchmarks
- Image scanning (Trivy, Grype)
- Runtime security (Falco)
- Distroless / scratch images
- gVisor, Kata for stronger isolation
- Pod Security Standards (replacing PSP)
- Service mesh mTLS (already covered in Phase 7)
- 🧪 EX: Apply CIS benchmark to TaskFlow k8s deployments

**Day 112 — SAST/DAST/IAST in CI**
- SAST: Semgrep, SonarQube, CodeQL
- DAST: OWASP ZAP, Burp scanner
- SCA (Software Composition): Snyk, Dependabot, OWASP Dependency-Check
- Secret scanning: TruffleHog, gitleaks
- DevSecOps pipeline design
- Triage process: false positive handling
- 🧪 EX: Build complete security CI pipeline cho TaskFlow

**Day 113 — Penetration Testing Basics**
- Recon: subdomain enum, port scan, tech fingerprint
- Burp Suite essentials (proxy, repeater, intruder, scanner)
- Common findings: IDOR, SSRF, broken auth
- Bug bounty mindset
- Report writing
- ⚠️ Always with permission (legal!)
- 🧪 EX: Run ZAP scan against staging, file 5 findings

**Day 114 — Security Incident Response**
- IR phases: Prepare, Detect, Contain, Eradicate, Recover, Lessons
- Runbooks for common scenarios (compromised credentials, data leak, DDoS)
- Forensics basics: log preservation, chain of custody
- Communication during incident (internal + external)
- Post-mortem template
- Tabletop exercises
- 🧪 EX: Run tabletop exercise: "DB credentials leaked on GitHub"

**Day 115 — Capstone: Security Audit + Hardening**
- Apply complete audit to TaskFlow:
  - Threat model (STRIDE)
  - SAST/DAST scan
  - Dependency audit
  - Secret scanning (entire git history)
  - k8s/container scan
  - Manual penetration test (ZAP + Burp)
- Fix top 10 findings
- Produce **security audit report** (8–12 pages):
  - Executive summary (risk level)
  - Findings ranked by CVSS
  - Fixes applied
  - Residual risks
  - Recommendations
- Add security gates to CI/CD
- **Deliverable**: Report PDF + PRs + hardened deployment

---

## 🛠️ Tools & Resources

📘 **Books**:
- *The Web Application Hacker's Handbook* — Stuttard & Pinto (classic)
- *Real-World Cryptography* — David Wong
- *Threat Modeling: Designing for Security* — Adam Shostack
- *Container Security* — Liz Rice (free O'Reilly)

🛠️ **Tools**:
- Burp Suite Community / Pro
- OWASP ZAP
- Semgrep (free, fast SAST)
- Snyk
- Trivy
- gitleaks, TruffleHog
- HashiCorp Vault
- Falco (runtime security)
- cosign + Sigstore

🌐 **Sites**:
- [OWASP](https://owasp.org/) — top 10, cheat sheets
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — free hands-on
- [HackTricks](https://book.hacktricks.xyz/) — pentest reference
- [SANS Reading Room](https://www.sans.org/reading-room/)

🎥 **Channels**:
- LiveOverflow
- IppSec (HackTheBox walkthroughs)
- John Hammond

---

## 🎯 Phase 10 Self-Assessment

- [ ] Threat model an app, produce backlog
- [ ] Find + fix all OWASP Top 10 categories in code
- [ ] Implement OAuth2/OIDC with PKCE correctly
- [ ] Set up FIDO2/WebAuthn passkeys
- [ ] Migrate secrets to Vault
- [ ] Generate SBOM + sign images
- [ ] Configure SAST/DAST in CI
- [ ] Lead security audit + write report

---

## ➡️ Next: Phase 11 — SRE & Operations (Days 116–130)
