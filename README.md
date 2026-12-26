# LogSentry: Authentication Log Parser

## Project Overview
LogSentry is a beginner-friendly Python cybersecurity project that analyzes fictional authentication log files. It reads login records, extracts important information, counts successful and failed logins, validates IP addresses and detects malformed entries.

## Features
- Extracts timestamp, username, IP address and status with regular expressions
- Stores each valid record as a Python dictionary
- Validates IP addresses with the `ipaddress` module
- Counts successful and failed login attempts
- Counts and skips malformed entries
- Accepts a log file path on the command line
- Shows a message if the file is not found

## Technologies Used
- Python 3 (`re`, `argparse`, `ipaddress`)
- Anaconda Prompt
- GitHub

## Project Structure
| File | Description |
|---|---|
| `README.md` | Project documentation |
| `logsentry.py` | Python log parser |
| `sample_auth.log` | Fictional authentication log dataset |

## How to Run
Open a terminal in the project folder and run:

```
python logsentry.py
```

To analyze another log file:

```
python logsentry.py another_log_file.log
```

## Test Results
| Metric | Result |
|---|---|
| Total lines read | 57 |
| Valid parsed lines | 55 |
| Successful logins | 27 |
| Failed logins | 28 |
| Malformed lines | 2 |

## Learning Outcomes
I practiced Python file handling, regular expressions, dictionaries, IP address validation, error handling, command-line arguments and basic log analysis.

## Ethical and Legal Notice
Scanning or attacking systems you do not own or have written permission to test is illegal. This project uses only generated sample logs for educational and defensive practice.

## Author
Yahya Hilo
