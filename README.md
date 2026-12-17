# Automation Tool

A modular automation tool that uses third-party Python packages to collect data from APIs and writes results to output files.

## Features

- Fetches data from a public API using `requests`
- Writes log summaries to timestamped text files
- Tracks dependencies in `requirements.txt` for reproducibility
- Uses virtual environment for isolated package installation

## Setup

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

## Usage

```bash
# Run the automation script
python generate_log.py
```

This will:
1. Fetch a post from JSONPlaceholder API
2. Print the post title to console
3. Create a log file with timestamp (e.g., `log_20261218.txt`)

## Dependencies

- requests==2.34.2
- certifi==2026.11.20
- charset-normalizer==3.5.3
- idna==3.22
- urllib3==2.8.1

## Project Structure

```
.
├── generate_log.py      # Main automation script
├── requirements.txt     # Python dependencies
├── venv/               # Virtual environment (not tracked)
└── log_YYYYMMDD.txt    # Generated log files (not tracked)
```