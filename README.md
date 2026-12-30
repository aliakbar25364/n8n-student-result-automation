# n8n-student-result-automation
n8n workflow that reads student marks from Excel and emails each student a personalized result with pass/fail feedback.
# Student Result Email Automation (n8n)

An n8n workflow that reads student marks from an Excel file and emails each student a personalized result.

## Features
- Reads student data from an `.xlsx` file
- Calculates total and percentage
- Marks PASS or FAIL (below 40 in any subject is a fail)
- Sends a different feedback message for passing and failing students
- Delivers results by email over SMTP

## Workflow
Read/Write Files from Disk → Extract From File → Send Email

## Excel Format
| Name | Email | Eng | Math | Science |
|------|-------|-----|------|---------|
| Student One | student@example.com | 67 | 98 | 87 |

Each subject is out of 100.

## Setup
1. Install and start n8n.
2. Place `results.xlsx` in the `~/.n8n-files` folder.
3. Import the workflow JSON into n8n.
4. Update the file path in the Read/Write Files node.
5. Add your own SMTP credentials and sender email.
6. Run the workflow.
