# Assessment — Northbridge HR Portal: LFI & Log Poisoning

---

## Question 1 — MCQ

**Which vulnerability allows an attacker to load arbitrary server files via a URL parameter?**

- A) SQL Injection
- B) Cross-Site Scripting
- C) **Local File Inclusion (LFI)** ✅
- D) CSRF

> **Answer:** C — The `/resume_view.php?file=` parameter passes user input directly to a file-read function without path sanitisation, allowing arbitrary file access via traversal sequences.

---

## Question 2 — MCQ

**What is the primary reason the `file` parameter is vulnerable?**

- A) It is transmitted unencrypted
- B) **It is not validated or sanitised before being used to open a file** ✅
- C) It uses POST instead of GET
- D) It requires no authentication

> **Answer:** B — Without an allowlist or path canonicalisation, any path including `../` sequences is accepted by the server.

---

## Question 3 — MCQ

**What is log poisoning in the context of this challenge?**

- A) Deleting server log files
- B) Encrypting log files
- C) **Injecting attacker-controlled input into server logs via a spoofed HTTP header** ✅
- D) Blocking write access to logs

> **Answer:** C — The application logs the `User-Agent` header without sanitisation. A crafted header value writes controlled content into the access log, which is then readable — and potentially executable — via LFI.

---

## Question 4 — Fill in the Blank

**What HTTP request header is used to inject attacker-controlled content into the server's access log?**

**Answer:** `User-Agent`

> The application logs the `User-Agent` header value for each request without sanitisation. By sending a request with a crafted `User-Agent` value, the attacker writes controlled content into the log file, which is then accessible via the LFI endpoint.

---

## Question 5 — Fill in the Blank

**What is the filename of the Apache log file targeted for log poisoning via the LFI endpoint?**

**Answer:** `access.log`

> The Apache access log (`access.log`) records all incoming requests including the `User-Agent` header. By reading this file via the LFI parameter and having previously injected controlled content into it, the attacker can confirm the log poisoning chain.

---

*Lab target:* `http://localhost:8093`
