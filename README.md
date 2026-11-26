# Automated Expense Sharing System

An automated expense management and sharing system built using **n8n, JavaScript, and Google Sheets**. It helps groups record shared expenses, calculate individual contributions, and track outstanding balances automatically.

## Project Overview

Managing shared expenses among friends or roommates can become confusing when multiple people pay for different expenses.

This project automates the process by collecting expense details through an online form, storing them in Google Sheets, and calculating each member's contribution and net balance using JavaScript.

## Features

- Online expense submission form
- Automatic expense ID generation
- Google Sheets integration for expense storage
- Automatic calculation of total expenses paid by each member
- Equal expense distribution among group members
- Individual net balance calculation
- Automatic balance updates using User ID
- Skips incomplete expense records

## Tech Stack

- **Workflow Automation:** n8n
- **Programming Language:** JavaScript
- **Database:** Google Sheets
- **Form Integration:** n8n Form Trigger

## Workflow Architecture

1. **Expense Form:** Collects expense description, amount, payer, and expense date.
2. **Save Expense:** Stores submitted information in Google Sheets.
3. **Fetch Expenses:** Retrieves all recorded expense entries.
4. **JavaScript Calculation:** Calculates total paid, equal share, net balance, and status for each member.
5. **Update Balances:** Automatically inserts or updates member balances using User ID.

## Calculation Logic

**Equal Share = Total Group Expenses / Number of Members**

**Net Balance = Total Paid - Equal Share**

- Positive balance: Member should receive money.
- Negative balance: Member needs to pay money.
- Zero balance: Member is settled.

## Google Sheets Structure

### Expense Sheet

| Column |
|---|
| Expense ID |
| Expense Description |
| Amount |
| Paid By |
| Expense Date |
| Submitted At |

### Balances Sheet

| Column |
|---|
| User id |
| Name |
| Total Paid |
| Equal Share |
| Net Balance |
| Status |

## Setup Instructions

1. Import the downloaded n8n workflow JSON into your n8n instance.
2. Create a Google Spreadsheet with `Expense` and `Balances` sheets.
3. Add the required column headers.
4. Connect your own Google Sheets credentials in n8n.
5. Select your spreadsheet and corresponding sheets in the Google Sheets nodes.
6. Configure the group members in the JavaScript Code node.
7. Test the workflow and publish it.

## Example Group Members

- Arshia
- Seema
- Yash

The member details can be modified in the JavaScript code.

## Project Outcome

Built an automated expense-sharing workflow that reduces manual calculations, maintains expense records, and provides transparent individual balances for group members.

## Author

**Arshia Sareen**

Computer Science & Engineering Graduate | NIT Jalandhar

