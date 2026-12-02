# SecurePass -- Password Strength Checker

A beginner-friendly cybersecurity automation project built with **n8n**
and **JavaScript**. SecurePass checks a sample password against five
basic character rules, calculates a score, classifies the result, and
generates a recommendation.

## Project overview

SecurePass evaluates a password using five checks:

1.  At least 12 characters
2.  At least one uppercase letter
3.  At least one lowercase letter
4.  At least one number
5.  At least one special character

Each passed check adds one point. The workflow then labels the result:

     Score Classification
  -------- ----------------
       5/5 Strong
    3--4/5 Medium
    0--2/5 Weak

## Built with

-   **n8n** -- workflow automation
-   **JavaScript** -- password-checking logic
-   **GitHub** -- project version control and documentation

## Workflow

The n8n workflow contains four nodes:

1.  **Manual Trigger** -- starts the workflow.
2.  **Edit Fields** -- supplies a dummy password for testing.
3.  **Code in JavaScript** -- checks the five rules and calculates the
    score.
4.  **Edit Fields1** -- creates the final report and recommendation.

## Example test cases

These are demonstration strings only. Do not use them as passwords for
real accounts.

  Example input        Expected score Classification
  ------------------ ---------------- ----------------
  `hello`                         1/5 Weak
  `Hello123`                      3/5 Medium
  `SecurePass123!`                5/5 Strong

## Repository contents

``` text
SecurePass-Password-Checker/
├── README.md
├── SecurePass.json
└── Screenshots/
    ├── workflow.png
    └── result.png
```

-   `SecurePass.json` -- exported n8n workflow.
-   `Screenshots/workflow.png` -- screenshot of the connected workflow.
-   `Screenshots/result.png` -- screenshot of an example output.

## How to use

1.  Import `SecurePass.json` into your n8n instance.
2.  Open the first **Edit Fields** node.
3.  Enter a dummy test string in the `password` field.
4.  Click **Execute workflow**.
5.  Open the final **Edit Fields1** node and inspect its output.

Node names may differ if you rename them after importing.

## Limitations and safe use

SecurePass is an educational demonstration of basic password-character
checks. It is **not** a complete password-security assessment. It does
not measure password entropy, identify common or reused passwords, check
breached-password databases, or estimate resistance to modern
password-guessing attacks.

-   Use dummy test strings only.
-   Do not enter real or reused passwords.
-   Do not store, publish, or share real passwords or sensitive
    execution data.
-   Review the exported workflow JSON before publishing it to ensure it
    contains no private information.

## What I learned

-   Building a multi-node workflow in n8n
-   Passing data between workflow nodes
-   Writing basic JavaScript validation logic
-   Using conditional logic to classify results
-   Generating an automated report
-   Exporting and documenting a technical project

## Future improvements

-   Add stronger password-quality checks, such as common-password
    detection.
-   Add a safe user interface that processes passwords locally.
-   Improve the recommendations based on individual failed checks.
-   Add automated tests for edge cases.

## Author

**Gouru Shivateja**\
B.Tech, Computer Science and Engineering -- Cybersecurity
