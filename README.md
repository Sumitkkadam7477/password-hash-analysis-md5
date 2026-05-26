# Password Hash Analysis using MD5 and Hashcat

## Overview
This project demonstrates password hash analysis and recovery using Hashcat. A sample MD5 hash was generated and cracked using a custom dictionary wordlist to understand password security and recovery techniques.

## Objectives
- Understand password hashing concepts
- Identify MD5 hash format
- Perform dictionary-based password cracking
- Analyze recovered credentials

## Tools Used
- Hashcat v7.1.2
- Windows Command Prompt
- Custom Wordlist

## Methodology
1. Created a sample MD5 hash.
2. Prepared a custom dictionary wordlist.
3. Executed Hashcat using MD5 mode.
4. Recovered the original password from the hash.

## Screenshots
### Hashcat Execution
![Execution](screenshots/hashcat_execution.png)

### Cracked Password Result
![Result](screenshots/md5_cracked_result.png)

## Result
The password was successfully recovered using a dictionary attack, demonstrating how weak passwords can be compromised.

## Conclusion
This project highlights the importance of strong password policies and secure password storage mechanisms to reduce the risk of unauthorized access.