# NetworkWalks Internship — Week 2, Module 2

## Submission Details

| Field | Details |
|---|---|
| **Internship** | NetworkWalks Internship |
| **Week** | Week 2 |
| **Module** | Module 2 |
| **Submitted To** | Waqas Karim |
| **Submitted By** | Simra Akbar |
| **Internee Batch** | B084E |

---

## Module 2 — Web & Network Reconnaissance

This submission contains screenshots from **Week 2, Module 2** of my NetworkWalks Internship.

The practical work demonstrates basic information-gathering and reconnaissance techniques performed in a Kali Linux environment against the training target `networkwalks.com`.

> **Note:** These screenshots are submitted as practical evidence of the internship exercise.

---

## Tools and Commands Practiced

### 1. WHOIS

The `whois` command was used to retrieve publicly available domain registration and DNS-related information for `networkwalks.com`.

The output includes information such as:
- Domain name
- Registrar
- Registration dates
- Domain status
- Name servers
- DNSSEC status

**Screenshots:**

![WHOIS Information](01-whois-networkwalks.webp)

![WHOIS Details](02-whois-details.webp)

---

### 2. Web Technology Identification

The `whatweb` command was used to identify technologies and web-server information associated with `networkwalks.com`.

The results shown in the screenshot identify technologies such as Apache, WordPress, Bootstrap, jQuery, and other web-related technologies and headers.

**Screenshot:**

![WhatWeb Results](03-webtech-networkwalks.webp)

---

### 3. NSLookup

The `nslookup` command was used to perform a DNS lookup for `networkwalks.com`.

The screenshot shows the DNS server used for the query and the resolved IP address.

**Screenshot:**

![NSLookup Results](04-nslookup-networkwalks.webp)

---

### 4. WAFW00F

The `wafw00f` tool was used to identify whether a Web Application Firewall (WAF) was present.

The result shown in the screenshot indicates that the website is behind **ModSecurity (SpiderLabs) WAF**.

**Screenshot:**

![WAFW00F Results](05-wafw00f-networkwalks.webp)

---

### 5. DNSRecon

The `dnsrecon` command was used for DNS enumeration of `networkwalks.com`.

The output shows DNS records identified during the enumeration, including SOA, NS, A, MX, TXT, and SRV records. The screenshot reports **8 records found**.

**Screenshot:**

![DNSRecon Results](06-dnsrecon-networkwalks.webp)

---

### 6. cURL Header Analysis

The `curl -I https://networkwalks.com` command was used to retrieve HTTP response headers from the website.

The screenshot shows information including HTTP response status, server information, content type, security-related headers, and WordPress-related response information.

**Screenshot:**

![cURL HTTP Headers](07-curl-headers.webp)

---

## Learning Outcomes

Through this module, I practiced:

- Understanding WHOIS information
- Performing DNS lookups
- Identifying web technologies
- Recognizing WAF presence
- Enumerating DNS records
- Inspecting HTTP response headers
- Using Kali Linux reconnaissance tools
- Interpreting results from common network and web reconnaissance utilities

---

## Practical Tools

- Kali Linux
- `whois`
- `whatweb`
- `nslookup`
- `wafw00f`
- `dnsrecon`
- `curl`

---

## Conclusion

Week 2, Module 2 provided hands-on practice with basic **web and network reconnaissance** techniques. The practical helped me understand how different tools can be used to gather and interpret publicly observable information about a domain.

---

## Submission

**Submitted by:** Simra Akbar  
**Internee Batch:** B084E  
**Submitted to:** Waqas Karim  
**Internship:** NetworkWalks  
**Week:** 2  
**Module:** 2
