# GrgSql - Universal SQLi Scanner

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-Headless-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

```text
 $$$$$$\                       $$$$$$\            $$\ 
$$  __$$\                     $$  __$$\           $$ |
$$ /  \__| $$$$$$\   $$$$$$\  $$ /  \__| $$$$$$\  $$ |
$$ |$$$$\ $$  __$$\ $$  __$$\ \$$$$$$\  $$  __$$\ $$ |
$$ |\_$$ |$$ |  \__|$$ /  $$ | \____$$\ $$ /  $$ |$$ |
$$ |  $$ |$$ |      $$ |  $$ |$$\   $$ |$$ |  $$ |$$ |
\$$$$$$  |$$ |      \$$$$$$$ |\$$$$$$  |\$$$$$$$ |$$ |
 \______/ \__|       \____$$ | \______/  \____$$ |\__|
                    $$\   $$ |                $$ |    
                    \$$$$$$  |                $$ |    
                     \______/                 \__|
```

**GrgSql** is a Playwright-based SQL Injection scanner designed to test web applications, including Single Page Applications (**React**, **Vue**, **Angular**) that render inputs dynamically via JavaScript.

It runs in a headless Chromium browser to locate input fields and test payloads against rendered pages.

---

> [!WARNING]
> **Disclaimer**
> This tool is for **educational and authorized testing purposes ONLY**.
> Do not use GrgSql against websites you do not own or have explicit permission to test. Unauthorized testing is illegal and strictly prohibited. The developer assumes no liability for any misuse or damage caused by this tool.

---

## Features

* **Headless Browser Engine:** Uses Playwright and Chromium to load pages and interact with JavaScript-rendered inputs.
* **Dynamic Input Detection:** Locates `input` fields (excluding `submit`, `button`, `checkbox`, `radio`, `hidden`) and `textarea` elements.
* **Time-Based Detection:** Measures baseline load time across 3 requests and flags payloads containing `sleep`, `waitfor`, `benchmark`, or `pg_sleep` when response time exceeds `baseline + 2.5s`.
* **Error-Based Detection:** Checks lowercased page HTML against built-in database error signatures (`sql syntax`, `mysql_fetch`, `pg_query`, `unclosed quotation mark`, `ora-`, `sqlite`, `jdbc`, `syntax error at or near`, `microsoft ole db`, `syntax error`, `unterminated string`, `quoted string not properly terminated`).
* **Stealth Mode:** Sets randomized `User-Agent` headers on the page and waits a random `0.5s` to `1.5s` between payloads.
* **Custom Payloads:** Reads payloads line-by-line from `payloads.txt` (or creates a default `payloads.txt` if missing).

---

## Prerequisites

* **Python** 3.8 or higher
* **Playwright** (`playwright` package)
* **Chromium** installed for Playwright

---

## Installation

1. Clone the repository:

```bash
git clone [https://github.com/monescuteodor/GrgSql.git](https://github.com/monescuteodor/GrgSql.git)
cd GrgSql
```

2. Install Playwright:

```bash
pip install playwright
```

3. Install Chromium for Playwright:

```bash
python -m playwright install chromium
```

---

## Usage

1. Navigate to the project folder:

```bash
cd GrgSql
```

2. (Optional) Edit `payloads.txt` with one payload per line before running:

```bash
nano payloads.txt
```

3. Run the script:

```bash
python sqli_inject.py
```

4. Enter the target URL when prompted (`http://` is prepended automatically if omitted), or type `exit` to quit:

```text
[?] Enter target URL for GrgSql (or 'exit' to quit): [https://example.com/login](https://example.com/login)
```

---

## Safe Testing Environments

Test only on targets you own or environments explicitly meant for security testing:

* **OWASP Juice Shop**
* **DVWA** (Damn Vulnerable Web Application)
* **TestPHP by Acunetix:** `http://testphp.vulnweb.com/artists.php?artist=1`

---

## Custom Payloads

By default, GrgSql loads payloads from `payloads.txt` in the working directory. If the file does not exist, it creates one with four default payloads:

```text
'
' OR 1=1 --
admin' --
1' AND SLEEP(5) --
```

---

## Output

* **Terminal:** Displays loaded payload count, baseline response time, detected inputs, each payload being tested, and scan summary.
* **`successful_payloads.txt`:** Created and appended to only when a vulnerability is detected, storing the target URL, payload, and finding message.

---

## License

This project is licensed under the **MIT License**.
