# CIA Rock Integration

## Introduction

The CIA Rock integration allows for requesting and management of volunteer and employee background checks. Requests can be made manually or by electronic consent forms which results in a paperless background check process. It follows standard practice for background checks in Rock and does not modify the database schema.

## Installation

The plug-in contains dlls, ascx controls and an image. Once installed Rock will restart and it will run migrations to configure Rock.

## Configuration

The configuration is located at Admin Tools > System Settings > CIA
![https://i.imgur.com/QQQ7fpl.png](https://i.imgur.com/QQQ7fpl.png)
Enter your credentials and click Validate. Once validated you can then save your settings. CIA offers customized volunteer and employee background check packages. If you have not already discussed the available options for your organization please contact our sales department at 214-382-2727 ext. 2 or Sales@ciaresearch.com. 


You will need to set CIA as your default background check provider by clicking the button at the top of the settings.
![https://i.imgur.com/LHv2Nnq.png](https://i.imgur.com/LHv2Nnq.png)

## Managing Packages

Your available background check packages are on the CIA setting page. You can update which packages Rock knows about by adding them to a defined type. Simply go to Admin Tools > General Settings > Defined Types and select CIA Background Check Packages.
![https://i.imgur.com/gZKiCsC.png](https://i.imgur.com/gZKiCsC.png)

Clicking on a package will open the editor for it. You can select if the package is an E-Consent package and the package name or E-Consent Id.
![https://i.imgur.com/WYmwNEI.png](https://i.imgur.com/WYmwNEI.png)

## How To Perform A Background Check

### Step 1: Ministry Leader Makes Request

To launch a new request go to the applicants profile, click actions, and select Background Check (CIA)
![https://i.imgur.com/vGVkThX.png](https://i.imgur.com/vGVkThX.png)

You will start a new background check workflow. Enter the required information. If you did not receive permission to run the check, indicate as much and CIA can request permission on your behalf.
![https://i.imgur.com/n4dD0EE.png](https://i.imgur.com/n4dD0EE.png)

### Step 2: Security Team Reviews

Next the workflow will be sent to the security team for review. They can approve or deny the request for a background check. They can also set the background check type. If permission is not previously received it will preselect for an E-Consent. Once approved the request will be sent to CIA.

![https://i.imgur.com/haWvwxr.png](https://i.imgur.com/haWvwxr.png)

If the security team wants a request can be denied and sent to the original requester with a note. The workflow can then be updated and re-requested.

### Step 3: Manage Outstanding Requests

A Rock job will query CIA for information about outstanding requests every 4 hours.
![https://i.imgur.com/64xsiql.png](https://i.imgur.com/64xsiql.png)

All background checks can be monitored at Admin Tools > System Settings > CIA. If a background check needs to be updated by CIA, you can click the Clear icon on a previously downloaded report. The report will be removed from Rock and re-downloaded when it becomes available from CIA.
![https://i.imgur.com/PnGhBUh.png](https://i.imgur.com/PnGhBUh.png)

The background check workflows can be monitored by going to Tools > Workflows, selecting Safety & Security and clicking the  icon to the far right of the CIA Background Check

### Step 4: Complete Background Check

When the request returns from CIA the security team will be notified and can review the report.
![https://i.imgur.com/vXk1nvy.png](https://i.imgur.com/vXk1nvy.png)

The report is saved locally as a PDF which is restricted by Rock’s security model. The security team reviewer can also follow the link in the workflow to view the document direct from CIA.\
![https://i.imgur.com/KkUt5wF.png](https://i.imgur.com/KkUt5wF.png)

Once the reviewer passes or fails the applicant the original requester will be notified of the response and the information will be stored on the applicants profile.
![https://i.imgur.com/xHZuZF3.png](https://i.imgur.com/xHZuZF3.png)