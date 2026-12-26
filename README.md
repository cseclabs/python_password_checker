# Account & Password Strength Checker

A security tool that validates account usernames and passwords.

## Features

### Username Validation
- Blocks taken usernames (case-insensitive)
- Keeps the username at a minimum and maximum length. (3 to 20 characters)

### Password Validation
- Flags common and leaked passwords (case insensitive)
- Requires 8 to 64 characters (prevents input abuse)
- Requires at least one uppercase letter, one number, and one special character.
- Blocks spaces and prevents setting the password as the username.

## How to Run
1. Make sure you have Python 3 on your system.
2. Run the script in your terminal or IDE

## Example Output
<img width="403" height="235" alt="image" src="https://github.com/user-attachments/assets/1a583cb9-0d83-4276-96f7-e5d8d7dc1053" />

## What I Learned
- Using `while True:` loops and `break` statements to re-prompt users when faced with invalid input
- Combining string methods (`.lower()`. `.isupper()`, `.isdigit()`) with `any()` to inspect characters
- How to think like a penetration tester, blocking common leaked passwords and reusing username/passwords.
