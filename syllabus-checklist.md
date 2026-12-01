
# WEB1 Syllabus Checklist

Official reference:
- https://help.tryhackme.com/en/articles/16012023-web1-training-content
- https://help.tryhackme.com/en/articles/16012250-web1-exam-guide

Use this checklist to track both theoretical understanding and practical ability.

Mark an item complete only when you can explain it and have practised it.

## 1. Blackbox Exploitation — 20%

### Authentication
- [ ] Predictable password reset tokens
- [ ] Weak JWT implementation
- [ ] JWT none-algorithm attacks
- [ ] MFA bypass
- [ ] OAuth misconfiguration

### Session Management
- [ ] Broken session management
- [ ] Session-related security flaws

### Access Control
- [ ] IDOR
- [ ] Trusted-header bypass
- [ ] Authorization flaws

### Sensitive Information Disclosure
- [ ] Understand and identify sensitive information disclosure

## 2. Whitebox Exploitation — 20%

### Source Code Review
- [ ] Understand application source-code structure
- [ ] Trace user input through application code
- [ ] Identify vulnerable code paths
- [ ] Connect source-code flaws to exploitable behaviour

### Advanced Server-Side Vulnerabilities
- [ ] HTTP request smuggling
- [ ] Race conditions
- [ ] Insecure deserialization
- [ ] Server-Side Request Forgery (SSRF)

## 3. Greybox Exploitation — 60%

### Injection Attacks
- [ ] SQL Injection
- [ ] NoSQL Injection
- [ ] LDAP Injection
- [ ] ORM Injection
- [ ] Command Injection
- [ ] XML External Entity (XXE)
- [ ] Server-Side Template Injection (SSTI)

### Client-Side Attacks
- [ ] Reflected XSS
- [ ] Stored XSS
- [ ] DOM-based XSS
- [ ] Cross-Site Request Forgery (CSRF)
- [ ] CORS misconfiguration
- [ ] Prototype Pollution

### Additional Attack Surface
- [ ] Authorization flaws
- [ ] Session management flaws
- [ ] File I/O vulnerabilities

## 4. Professional Reporting

For every vulnerability, practise:

- [ ] Correct vulnerability naming and classification
- [ ] Clear attack description
- [ ] Reproducible exploitation steps
- [ ] Practical remediation advice
- [ ] Supporting evidence

### Official Flag Scoring Breakdown

| Component | Score |
|---|---:|
| Exploitation | 70% |
| Attack description | 12.5% |
| Remediation | 12.5% |
| Correct vulnerability name | 5% |

## 5. Practical Readiness

- [ ] Can identify vulnerabilities without walkthroughs
- [ ] Can use Burp Suite effectively
- [ ] Can analyse HTTP requests and responses
- [ ] Can debug failed exploitation attempts
- [ ] Can explain root causes
- [ ] Can recommend appropriate remediation
- [ ] Can document findings professionally

## 6. Progress Notes

Use `progress-tracker.md` for overall progress.

Use `study-log.md` for daily learning records.

Use `Resources/Templates/room-writeup-template.md` for individual room documentation.

**Important:** This checklist is based on TryHackMe's published WEB1 training content. It is not a guarantee that every listed technique will appear in a particular exam instance.
