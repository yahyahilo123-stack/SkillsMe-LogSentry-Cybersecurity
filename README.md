# LogSentry: Authentication Log Parser

A beginner Python cybersecurity project that reads fictional login logs.

## Legal and Ethical Notice
Scanning or attacking systems you do not own or have written permission to test is illegal.
This project uses only generated sample logs.

## Features
- Extracts timestamp, username, IP address and status with regular expressions
- Stores each valid entry as a dictionary
- Counts successful and failed logins
- Skips and counts malformed lines and invalid IP addresses

## How to Run
Open a terminal in the project folder, then run:

```
python logsentry.py
python logsentry.py another_log_file.log
```

## Test Results
| Metric | Result |
|---|---|
| Valid parsed lines | 55 |
| Successful logins | 27 |
| Failed logins | 28 |
| Malformed lines | 2 |
| Total lines read | 57 |

## What I Learned
File handling, regular expressions, dictionaries, error handling and command-line arguments.

## Author
Yahya Hilo
