# Day 07 — Web Fundamentals, HTTP Traffic & Phishing URL Analysis

## 📌 Overview & Scenario
Following the phishing email analysis from Day 6, McSkidy turned her attention to the suspicious URL (`https://tbfc-holiday-2026.thm/confirm`) used to harvest employee details, roles, tools, and security software from Wareville staff. Suspected to be the work of **The GET Bandits** (Echo and Techno), the objective of this challenge is to examine the core building blocks of web pages, trace DNS resolution and HTTP request/response mechanics, and inspect the malicious site's code and HTTP request details.

## 🛠️ Tools & Concepts Used
* **Tools & Views:** Interactive Demo Site (`The Code`, `The Request` inspection tabs)
* **Concepts:** HTML, CSS, JavaScript, DNS Resolution, HTTP/HTTPS (`GET`, `POST`, `DELETE`), Request Headers (`User-Agent`), HTTP Status Codes (`200`, `404`), Credential & Telemetry Harvesting Lures

---

## 🔍 Investigation & Walkthrough

### Step 1: Web Building Blocks & Source Code Inspection
Reviewed how web pages are structured and styled:
* **HTML:** Defines document structure and content elements using tags (`<html>`, `<head>`, `<body>`, `<p>`, `<img>`).
* **CSS:** Controls visual presentation and layout via styling rules (selectors, properties, and hex colors such as `#fdf6e3` found in the demo site's code view).
* **JavaScript:** Adds dynamic behavior, animations, and client-side interactivity.

Analyzed how the phishing lure page collects submitted form fields (tools, security software, and roles) once the user confirms, turning a holiday confirmation page into an intelligence-gathering mechanism.

### Step 2: DNS Resolution & HTTP Request/Response Analysis
Traced how a browser accesses `https://tbfc-holiday-2026.thm/confirm`:
1. **DNS Resolution:** Translates the domain name `tbfc-holiday-2026.thm` into its target IP address (`10.10.87.42`).
2. **HTTP/HTTPS Exchange:** Establishes a connection over HTTP/HTTPS (where HTTPS encrypts traffic in transit), sends a request method (such as `GET` to load a page or `POST` to submit form data) along with headers like `User-Agent` (`Mozilla/5.0`), and receives a server response including an HTTP status code (`200` OK).

---

## ✅ Challenge Answers

| Question | Answer |
| :--- | :--- |
| What language defines the structure of web pages and uses tags like `<p>`? | `HTML` |
| In the demo site (View Site → The Code — What the developer sees), what is the hex value of the page’s background (e.g., `#AB2CD5`)? | `#fdf6e3` |
| What language can be used for web page animation and interactivity? | `JavaScript` |
| What is the IP address of the malicious `tbfc-holiday-2026.thm` domain? | `10.10.87.42` |
| What `User-Agent` header did the browser provide? | `Mozilla/5.0` |
| And what status code did the web server return? | `200` |

---

## 🛡️ Mitigation & Defensive Takeaways
* **DNS & Web Filtering:** Monitor and block newly observed or suspicious domains via DNS logs, web proxies, and threat intelligence feeds to prevent users from reaching credential or environment-harvesting lures (`tbfc-holiday-2026.thm`).
* **HTTP Log & Header Monitoring:** Correlate HTTP methods (`GET` vs. `POST`), destination URIs (`/confirm`), status codes (`200`, `404`), and `User-Agent` strings in web/proxy logs to spot anomalous form submissions or automated reconnaissance.
* **Limit Environment Disclosure:** Avoid sharing internal toolsets, endpoint security products, or role details on unverified external forms—even when presented as routine surveys or holiday perks.