# Gym Management Automation

An automated gym management system built using **n8n, Google Forms, Google Sheets, and Gmail**. It reduces repetitive administrative work by automating member registration, membership tracking, payment follow-ups, feedback collection, and membership renewals.

## Features

### 1. Gym Member Registration
- Collects member details through Google Forms.
- Stores registration data in Google Sheets.
- Sends a registration confirmation email to the member.
- Notifies gym management about new registrations.

### 2. Membership Expiry Reminders
- Automatically checks membership expiry dates.
- Sends reminders before membership expiration.
- Supports free trial and regular memberships.
- Tracks sent reminders to prevent duplicate emails.

### 3. Payment Follow-up Automation
- Checks for pending and partially paid memberships.
- Sends payment reminder emails automatically.
- Updates payment reminder status in Google Sheets.
- Sends one-time reminders to avoid repeated notifications.

### 4. Feedback Collection
- Sends a feedback form to members on their membership's final day.
- Collects feedback through Google Forms.
- Stores responses in a separate Google Sheets spreadsheet.
- Tracks feedback reminders to avoid duplicate emails.

### 5. Membership Renewal Automation
- Automates the membership renewal process.
- Helps gym management follow up with existing members.
- Supports continued membership tracking through Google Sheets.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Forms | Member registration and feedback |
| Google Sheets | Member and payment records |
| Gmail | Automated email notifications |
| Docker | Local n8n environment |

## Workflow Architecture

Google Forms
     |
     v
Google Sheets
     |
     v
     n8n
     |
     +---- Member Registration
     |
     +---- Membership Expiry Reminders
     |
     +---- Payment Follow-ups
     |
     +---- Feedback Collection
     |
     +---- Membership Renewal
     |
     v
    Gmail
     |
     v
Automated Email Notifications


## Project Structure


gym-management-automation/
│
├── README.md
│
├── workflows/
│   ├── gym-enrollment.json
│   ├── membership-expiry.json
│   ├── payment-follow-up.json
│   ├── feedback-and-renewal.json
│   └── membership-renewal.json
│
└── docs/
    ├── architecture.md
    └── screenshots/

## Setup

1. Install and run n8n.
2. Connect your Google account using the required credentials.
3. Create the required Google Forms and Google Sheets.
4. Import the workflow JSON files into n8n.
5. Configure the Google Sheets and Gmail nodes.
6. Activate the workflows and test their execution.

## Multi-Gym Support

The automation can be configured for multiple gyms.

Each gym should have its own:
- Member registration form.
- Google Sheets database.
- Gmail account or authorized credentials.
- n8n workflows and configuration.

For customer deployments, separate n8n instances can provide better isolation of gym data and credentials.

## Future Improvements

- WhatsApp notifications.
- Automated attendance tracking.
- Admin dashboard for member management.
- Membership analytics and reporting.
- Integration with online payment gateways.

## Project Summary

Gym Management Automation demonstrates how workflow automation can simplify everyday gym administration by reducing manual follow-ups, improving communication with members, and keeping membership records organised.
