# Banking System (Learning Project)

A basic Python command-line banking simulation that stores account records in an Excel workbook.

## Features

- Create an account with a name, phone number, and opening balance.
- Deposit and withdraw funds.
- View the balance associated with a phone number.

## Requirements

- Python 3.10 or newer
- openpyxl

Install the dependency:

```bash
python -m pip install -r requirements.txt
```

## Run

```bash
python ibase.py
```

The application reads and writes `bank.xlsx` in the current working directory. Keep this file private if it contains real personal information. Use fictional data only; this project is an educational demonstration, not real banking software.

## Limitations

This is an early learning project. It does not provide authentication, encryption, transaction auditing, robust input validation, concurrency control, or production-grade financial safeguards. Do not use it to store real account information or manage real money.

## Author

Aradhy Bhalerao
