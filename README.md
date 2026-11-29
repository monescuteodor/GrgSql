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

**GrgSql** is a modern, Playwright-based SQL Injection scanner designed to test web applications, including modern Single Page Applications (**React**, **Vue**, **Angular**) that render inputs dynamically via JavaScript.

It operates entirely in a headless browser, making it highly accurate at finding inputs and bypassing simple client-side validations.

---

> [!WARNING]
> **Disclaimer**
> This tool is for **educational and authorized testing purposes ONLY**.
> Do not use GrgSql against websites you do not own or have explicit, written permission to test. Unauthorized testing is illegal and strictly prohibited. The developer assumes no liability for any misuse or damage caused by this tool.

---

## Features

* **Headless Browser Engine:** Uses Playwright to execute JavaScript, allowing it to find inputs on complex frameworks like React and Vue.
* **Dynamic Input Detection:** Automatically discovers `text` and `password` fields, even if they lack a standard `<form>` tag.
* **Time-Based Detection:** Measures baseline response times to accurately detect `SLEEP()` and `WAITFOR DELAY` attacks without false positives.
* **Error-Based Detection:** Parses HTML responses for over 10 different database error signatures (**MySQL**, **PostgreSQL**, **MSSQL**, **Oracle**).
* **Stealth Mode:** Rotates `User-Agent` headers and introduces random delays between requests to evade basic WAFs (Web Application Firewalls).
* **Custom Payloads:** Supports loading thousands of custom payloads from an external `payloads.txt` file.

---

## Prerequisites

* **Python** 3.8 or higher
* **Playwright** library

---

## Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/monescuteodor/GrgSql.git](https://github.com/monescuteodor/GrgSql.git)
   cd GrgSql
   ```

2. **Install the required Python dependencies:**
   ```bash
   pip install playwright
   ```

3. **Install the Chromium browser required by Playwright:**
   ```bash
   python -m playwright install chromium
   ```

---

## Usage

1. Open your terminal in the project directory:
   ```bash
   cd GrgSql
   ```

2. (Optional) Create or edit `payloads.txt` with your custom payloads before running:
   ```bash
   nano payloads.txt
   ```

3. Start the scanner:
   ```bash
   python grg_sql.py
   ```
   *(On Linux/macOS, if `python` points to Python 2, use `python3 grg_sql.py`.)*

4. Enter the target URL when prompted:
   ```text
   [?] Enter target URL for GrgSql (or 'exit' to quit): [https://example.com/login](https://example.com/login)
   ```

5. Stop the scan at any time using `Ctrl + C`, or type `exit` at the URL prompt to quit.

6. Inspect saved findings after a scan finishes:
   ```bash
   cat successful_payloads.txt
   ```

---

## Safe Testing Environments

If you want to test GrgSql legally, you can use local vulnerable applications or designated safe platforms:

* **OWASP Juice Shop**
* **DVWA** (Damn Vulnerable Web Application)
* **TestPHP by Acunetix:** `http://testphp.vulnweb.com/artists.php?artist=1`

---

## Custom Payloads

By default, the tool looks for a file named `payloads.txt` in the same directory. If the file does not exist, it will create one with a basic payload list.

You can add thousands of payloads to this file, one per line:

```text
'
' OR 1=1 --
admin' --
1' AND SLEEP(5) --
```

---

## Output

* **Terminal:** Shows real-time progress, payload numbers, and vulnerability alerts.
* **`successful_payloads.txt`:** When a vulnerability is found, the URL, payload, and vulnerability type are automatically saved to this file for reporting and evidence collection.

---

## License

This project is licensed under the **MIT License**.
