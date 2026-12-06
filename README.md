# WK-4-cybersecurity-pen-testing
attacking an authorised website to identify its exposed vulnerabilities


# Mediroza General Hospital – Web Application Security Assessment

## 1. Executive Summary

This project documents a security assessment of the Mediroza General Hospital web application, focusing on identifying potential security weaknesses, evaluating information exposure risks, and documenting recommendations for improving the security of sensitive information.

The assessment included reconnaissance, technology identification, HTTP response analysis, and examination of a database backup supplied as assessment evidence.

A significant security concern identified during the assessment was the presence of confidential employee and shareholder information within a database backup.

The backup contained employee records, salary information, personal contact information, national identification details, and shareholder ownership information.

These records represent sensitive organizational and personal information that requires appropriate access controls and protection.

**Primary security concern:** Potential exposure of a confidential database backup containing personally identifiable information (PII) and organizational financial information.

## 2. Assessment Objectives

The objectives were:

- Identify the web application's publicly observable technologies.
- Perform footprinting and reconnaissance.
- Examine HTTP response information.
- Identify potential information disclosure weaknesses.
- Evaluate the sensitivity of exposed database information.
- Assess the potential business and privacy impact.
- Provide practical security recommendations.

## 3. Scope of Assessment

| Component | Description |
|---|---|
| Target organization | Mediroza General Hospital |
| Target domain | medirozahospital.com |
| Assessment type | Web application security assessment |
| Reconnaissance | Domain and technology identification |
| HTTP analysis | Response headers and status codes |
| Database review | Supplied SQL backup |
| Primary concern | Sensitive information exposure |

Testing should remain within the explicitly authorized scope. No unauthorized access, modification, deletion, or disclosure of hospital records is part of this report.

## 4. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Security assessment environment |
| WhatWeb | Web technology identification |
| cURL | HTTP response and header inspection |
| Nmap | Network and service discovery, where authorized |
| DNSRecon | DNS reconnaissance |
| WHOIS | Domain registration information |
| Nslookup | DNS resolution |
| Wafw00f | Web application firewall identification |
| Maltego | Relationship mapping and reconnaissance |

## 5. Reconnaissance Findings

### 5.1 Technology Identification

The WhatWeb assessment returned the following information:

| Parameter | Observed result |
|---|---|
| HTTP server | LiteSpeed |
| HTML technology | HTML5 |
| Server header | LiteSpeed |
| Additional header | x-turbo-charged-by |
| HTTP response | 403 Forbidden |
| Target domain | medirozahospital.com |

The HTTP 403 response indicates that the requested resource was forbidden at the time of testing. It does not independently establish a vulnerability.

### 5.2 HTTP Response Analysis

HTTP response inspection was conducted using cURL.

The assessment identified an HTTP/2 response with a 200 status code during one of the observations.

Different requests and tools returned different response codes. This demonstrates the importance of documenting the exact request, endpoint, timestamp, and response when evaluating web application behaviour.

## 6. Database Backup Analysis

A supplied SQL database backup identified itself as:

| Parameter | Information |
|---|---|
| Database name | mediroza_hr |
| Backup filename | mediroza_db_backup_2019.sql |
| Database platform | MySQL-compatible SQL dump |
| Backup date | 27 August 2019 |
| Tables identified | staff, shareholders |

### 6.1 Employee Records

The staff table contained 30 employee records.

| Information category | Records identified |
|---|---|
| Employee names | 30 |
| Job titles | 30 |
| Departments | 30 |
| Email addresses | 30 |
| Telephone numbers | 30 |
| National identification numbers | 30 |
| Monthly salary records | 30 |
| Employment dates | 30 |

### 6.2 Shareholder Records

The shareholders table contained 10 records.

| Information category | Records identified |
|---|---|
| Shareholder names | 10 |
| Ownership percentages | 10 |
| Shares held | 10 |
| Share classifications | 10 |

The supplied records indicated total ownership of 100%, representing 1,000,000 shares.



## 7. Security Findings

### Finding 01: Potential Exposure of a Confidential Database Backup

**Severity: High (provisional)**

**Description:**

The supplied database backup contains confidential employee and shareholder information.

The staff table includes personally identifiable information, employment information, and salary records. The shareholders table contains ownership percentages and shareholding information.

If this backup was accessible to unauthorized users through the web application or its hosting environment, it would represent a significant information disclosure vulnerability.

**Potential impact:**

- Exposure of employee personal information.
- Identity theft and targeted social engineering.
- Disclosure of confidential salary information.
- Exposure of shareholder ownership information.
- Reputational and regulatory consequences.
- Potential misuse of organizational information.

**Evidence:**

The supplied SQL backup contains two principal tables:

1. staff – 30 records.
2. shareholders – 10 records.

The database backup itself identifies its contents as confidential.

**Recommendation:**

- Remove database backups from publicly accessible web directories.
- Restrict backup access through appropriate server permissions.
- Store backups outside the web root.
- Encrypt sensitive backups at rest.
- Implement access logging and monitoring.
- Review backup retention policies.
- Investigate whether unauthorized parties accessed the information.

**Verification limitation:**

The supplied SQL file establishes that sensitive records exist in the backup. It does not, by itself, establish that the backup was publicly accessible or prove the method through which it was obtained. That exposure condition requires independent, authorized verification.

### Finding 02: Server Technology Disclosure

**Severity: Low**

**Description:**

HTTP and WhatWeb observations identified LiteSpeed as the web server technology.

Technology disclosure can help attackers understand the target environment and select relevant attack techniques.

**Recommendation:**

- Review HTTP response headers.
- Minimize unnecessary technology disclosure.
- Keep the server software and associated components updated.
- Apply secure server configuration practices.


### Finding 03: Access Restriction Observed

**Severity: Informational**

**Description:**

WhatWeb returned an HTTP 403 Forbidden response during one observation.

This indicates that access to the requested resource was restricted.

**Recommendation:**

- Maintain appropriate access-control policies.
- Review authorization rules for sensitive endpoints.
- Ensure that access restrictions are consistently enforced.

A 403 response is not itself evidence of a security vulnerability.

## 8. Risk Assessment

| Finding | Severity | Potential consequence |
|---|---|---|
| Potential database backup exposure | High (provisional) | Personal and financial information disclosure |
| Server technology disclosure | Low | Improved attacker reconnaissance |
| HTTP 403 access restriction | Informational | No vulnerability established |

## 9. Security Recommendations

The following measures are recommended:

1. Conduct a review of publicly accessible directories for sensitive backups.
2. Move database backups outside public web directories.
3. Apply authentication and authorization controls.
4. Encrypt database backups.
5. Implement least-privilege access policies.
6. Review server response headers.
7. Maintain updated server software.
8. Implement security logging and monitoring.
9. Establish secure backup retention and disposal procedures.
10. Conduct periodic authorized security assessments.

## 10. Conclusion

The assessment identified an important information-security concern involving a database backup containing employee and shareholder records.

The presence of personally identifiable information, salary records, and ownership information makes appropriate backup protection essential.

The findings highlight the importance of secure database storage, access management, information confidentiality, and continuous security monitoring.

Further verification by an authorized security team is necessary to establish whether the backup was accessible to unauthorized parties and determine the extent of any potential exposure.

## 11. Assessment Limitations

This report is based on the reconnaissance observations and supplied database evidence available during the assessment.

It does not claim successful exploitation of the application, unauthorized database access, or confirmed compromise of employee or shareholder accounts.

The findings should be interpreted according to the available evidence and the authorized testing scope.

---

**Project:** Mediroza General Hospital Security Assessment  
**Assessment category:** Web Application Security  
**Environment:** Kali Linux  
**Report classification:** Confidential assessment documentation  
**Prepared for:** Authorized educational security assessment
