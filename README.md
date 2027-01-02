# PortSwigger Web Security Academy - Labs
Hands-on solutions and custom scripts from PortSwigger Web Security Academy.
All work is performed on intentionally vulnerable lab environments provided by PortSwigger.


## Structure

``` 
PortSwigger Labs/
├── SQLi/
│   ├── blind_sqli.py
│   ├── blind_sqli_error_based.py
│   ├── blind_sqli_time_delays.py
│   └── README.md
├── XSS/
│   └── README.md
├── CSRF/
│   └── README.md
└── README.md
```

## Labs completed

| # | Lab Name | Category | Status |
|---|---|---|---|
| 1 | SQL injection vulnerability in WHERE clause allowing retrieval of hidden data | SQLi | ✅ Solved |
| 2 | SQL injection vulnerability allowing login bypass | SQLi | ✅ Solved |
| 3 | SQL injection UNION attack, determining the number of columns | SQLi | ✅ Solved |
| 4 | SQL injection UNION attack, finding a column containing text | SQLi | ✅ Solved |
| 5 | SQL injection UNION attack, retrieving data from other tables | SQLi | ✅ Solved |
| 6 | Blind SQL injection with conditional responses | SQLi | ✅ Solved |
| 7 | Blind SQL injection with conditional errors | SQLi | ✅ Solved |
| 8 | Visible error-based SQL injection | SQLi | ✅ Solved |
| 9 | Blind SQL injection with time delays | SQLi | ✅ Solved |
| 10 | Blind SQL injection with time delays and information retrieval | SQLi | ✅ Solved |
| 11 | SQL injection attack, querying the database type and version on Oracle | SQLi | ✅ Solved |
| 12 | SQL injection attack, querying the database type and version on MySQL and Microsoft | SQLi | ✅ Solved |
| 13 | SQL injection attack, listing the database contents on non-Oracle databases | SQLi | ✅ Solved |
| 14 | SQL injection attack, listing the database contents on Oracle | SQLi | ✅ Solved |
| 15 | Reflected XSS into HTML context with nothing encoded | XSS | ✅ Solved |
| 16 | Stored XSS into HTML context with nothing encoded | XSS | ✅ Solved |
| 17 | DOM XSS in document.write sink using source location.search | XSS | ✅ Solved |
| 18 | DOM XSS in innerHTML sink using source location.search | XSS | ✅ Solved |
| 19 | DOM XSS in jQuery anchor href attribute sink using location.search source | XSS | ✅ Solved |
| 20 | DOM XSS in jQuery selector sink using a hashchange event | XSS | ✅ Solved |
| 21 | Reflected XSS into attribute with angle brackets HTML-encoded | XSS | ✅ Solved |
| 22 | Stored XSS into anchor href attribute with double quotes HTML-encoded | XSS | ✅ Solved |
| 23 | Reflected XSS into a JavaScript string with angle brackets HTML encoded | XSS | ✅ Solved |
| 24 | DOM XSS in document.write sink using source location.search inside a select element | XSS | ✅ Solved |
| 25 | DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded | XSS | ✅ Solved |
| 26 | Reflected DOM XSS | XSS | ✅ Solved |
| 27 | Stored DOM XSS | XSS | ✅ Solved |
| 28 | Reflected XSS into HTML context with most tags and attributes blocked | XSS | ✅ Solved |
| 29 | Reflected XSS into HTML context with all tags blocked except custom ones | XSS | ✅ Solved |
| 30 | Reflected XSS with some SVG markup allowed | XSS | ✅ Solved |
| 31 | Reflected XSS in canonical link tag | XSS | ✅ Solved |
| 32 | Reflected XSS into a JavaScript string with single quote and backslash escaped | XSS | ✅ Solved |
| 33 | Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped | XSS | ✅ Solved |
| 34 | Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped | XSS | ✅ Solved |
| 35 | Reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped | XSS | ✅ Solved |
| 36 | Exploiting XSS to bypass CSRF defenses | XSS | ✅ Solved |
| 37 | CSRF vulnerability with no defenses | CSRF | ✅ Solved |
| 38 | CSRF where token validation depends on request method | CSRF | ✅ Solved |
| 39 | CSRF where token validation depends on token being present | CSRF | ✅ Solved |
| 40 | CSRF where token is not tied to user session | CSRF | ✅ Solved |
| 41 | CSRF where token is tied to non-session cookie | CSRF | ✅ Solved |


## Custom Scripts

| Script | Description |
|---|---|
| [SQLi/blind_sqli.py](/SQLi/blind_sqli.py) | Automates boolean-based blind SQLi — finds password length and extracts credentials character by character |
| [SQLi/blind_sqli_error_based.py](/SQLi/blind_sqli_error_based.py) | Automates error-based blind SQLi — finds password length and extracts credentials character by character |
| [SQLi/blind_sqli_time_delays.py](/SQLi/blind_sqli_time_delays.py) | Automates time-based blind SQLi using pg_sleep() and binary search |


## Disclaimer

All labs are performed on intentionally vulnerable environments provided by PortSwigger Web Security Academy.
This repository is for educational purposes only. Never use these techniques on systems without explicit permission.



## Author

[Github link](https://github.com/Bishal-Kumar-Baishya) — B.Tech CSE | Cybersecurity