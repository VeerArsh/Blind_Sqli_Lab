# Blind SQL Injection Lab Automation

A Python script created while working through a PortSwigger Web Security Academy blind SQL injection lab.

The script automates password-character discovery using boolean-based blind SQL injection and binary search.

## What I Learned

- Using Python `requests` to send HTTP requests and cookies
- Understanding boolean-based blind SQL injection
- Using server responses as true/false indicators
- Automating repeated requests
- Applying binary search to reduce the number of character tests

## How It Works

The lab does not directly reveal the queried value. Instead, the script sends conditions involving the administrator's password and uses the server's response to determine whether each condition is true or false.

For each password position, the script:

1. Checks whether the password has ended.
2. Uses binary search to determine the character.
3. Moves to the next position.

## Adaptability

The script's core logic can be adapted to different blind SQL injection
techniques and lab environments.

For example, the true/false detection can be changed from an HTTP response
indicator, such as a `500` status code, to a time-based indicator using a
database delay function such as `pg_sleep()`.

The SQL syntax and response-detection logic need to be adjusted depending
on the database and the specific lab.
