# Credit Note Request and Approval

A Power Apps form and Power Automate flows that replaced a Word-based credit note process.

> Case study. Source files are not published because they contain company configuration.

## Problem
Manual approval requests were submitted through email and tracked in spreadsheets, making it difficult to monitor status, route requests to the correct approver, and maintain an accurate audit trail. Follow-ups and status updates required significant manual effort and caused delays in the approval process.

## Solution
A Power Apps solution was developed to centralize request submission and tracking. Power Automate workflows automatically route requests to the appropriate approver based on the configured amount tier, send approval emails, update records, and notify requesters of the final decision.

## How the flow works
1. A request is submitted in the app
2. The flow routes it to an approver by amount tier
3. The approver decides by email
4. The requester is notified and the record is updated

## Screenshots (sample data only)

### Forms
![Form](screenshots/form.png)
![Form](screenshots/form1.png)
![Form](screenshots/form2.png)

### Email
![Form](screenshots/approval-email.png)

## Built with
Power Apps, Power Automate, SharePoint Online, Office 365 Outlook, Excel Online

## Results
##### Reduced manual processing and follow-up effort by automating request routing and notifications.
##### Improved approval turnaround time through automated email approvals.
##### Increased visibility of request status through centralized tracking.
##### Eliminated duplicate data entry and reduced processing errors.
##### Created a complete audit trail of requests and approval decisions.

## My role
##### Gathered requirements from stakeholders and documented approval process rules.
##### Designed and developed the Power Apps user interface.
##### Built Power Automate workflows for request routing, approval processing, notifications, and record updates.
##### Configured SharePoint Online lists as the data source and integrated Office 365 Outlook notifications.
##### Performed testing, defect resolution, user support, and deployment activities.
##### Maintained and enhanced the solution based on user feedback.