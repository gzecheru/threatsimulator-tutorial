---
title: "Lab6: Email gateways"
linkTitle: "Lab6: Email gateways"
weight: 100
description: >-
     Page description for heading and indexes.
---

## What you will learn

* Introduction to Email Gateway Security.
* Policy vs Instrumentation.
* How to run a sample DLP scenario.

## Introduction to Email Gateway security

Email continues to be a popular attack vector, via organizations at their email perimeters, from inside the organization, or beyond the organization’s perimeters. Cyber threat actors and threat groups are continuously researching and testing out new tactics, techniques, and procedures (TTPs) in an attempt to overcome and exploit this essential business tool and yet increasingly sophisticated technology.

As organizations move their email to the cloud via services such as Outlook365 and away from on-premises architectures, Secure Email Gateways (SEG) have become increasingly difficult to properly configure and protect end users from email-borne threats. This is largely due to the architecture of a SEGs, which was originally designed for on-premises environments and was only later adapted for use in the cloud.

The primary purpose of an SEG is to prevent the transmission of emails that break company policy, involve malware, or transfer information with malicious intent. By implementing SEG(s), organizations can filter incoming and outgoing email traffic and flag messages with suspicious attachments. However, in order for this to be effectively secure while providing business continuity, it needs to be properly configured and continuously validated. 

Moreover, the policy may differ between various organizational business units.

Threat Simulator has three major categories for assessing the efficacy of Outlook 365 services that have built-in or external Secure Email Gateway filtering:
* Policy: Anomalous archives, compressed files, corrupted files, encryption, executable scripts and binaries, and office documents.
* Instrumentation: CISA Top 10 and anti-virus test files.
* Kill-chain: Lazarus Email.

### Exercise 1: Assess email content filtering

This lab will utilize BranchAgent1, which is protected by the Palo Networks Next-Gen Firewall and will serve as the simulation of an enterprise Branch Site. In addition, an Outlook 365 account will be registered via token in order for the agent to retrieve email from the cloud-based Outlook 365 service.

Objective: Run the Email Gateway assessment to determine if inbound email traffic is being inspected.

Requirements:
* Access to Threat Simulator portal.
* Access Outlook 365 account credentials.

#### Steps:
1. Login to https://threatsimulator.cloud -- if you haven’t done so already, open a tab in your browser and login with the credentials that you have been provided by your instructor.

2. In the Settings section, click on Email Accounts and + Add Email Account and follow the initial prompt to confirm adding an email account via Add Email Account button:

     ![Email Lab](/images/lab_email_1.png)

     ![Email Lab](/images/lab_email_2.png)

3. Follow the process of adding a new account for the test account credentials you have been provided student00@breachdefense.net (replace 00 with your student number):

     ![Email Lab](/images/lab_email_3.png) ![Threat Modeling](/images/lab_email_4.png)
   
4. Upon successful completion, Threat Simulator should now have tokenized access to the email account, which can then be utilized through an agent. Click on the Test send email icon to verify that a test email is received:

     ![Email Lab](/images/lab_email_5.png)

     ![Email Lab](/images/lab_email_6.png)

5. Proceed to Assessments section to run an assessment and locate Email Content Filtering:

     ![Email Lab](/images/lab_email_7.png)

7. Create a new assessment for Email Filtering: Executable Binaries:

     ![Email Lab](/images/lab_email_8.png)

8. Select an Agent for the test BranchAgent1 or TS-WAF-Agent, select the previously defined email address, provide a name, and Add and Run Scenario:

     ![Email Lab](/images/lab_email_9.png)

9. Open a new Private or Incognito browser window (so that your business email account is not cached) and login to your student email account while the assessments are running at www.outlook.com/owa

     As the scenario executes, the end user has the opportunity to observe incoming messages in real-time including the malicious attachments:

     ![Email Lab](/images/lab_email_10.png)

     Do you notice the ones that have not been quarantined successfully? Pay special attention to the emails that are intact, quarantined, or renamed to a note such as “Malware Alert Text.txt.” A quarantine action and a rename indicates a successfully blocked criteria in Threat Simulator (the third screenshot represents success):

     ![Email Lab](/images/lab_email_11.png) ![Threat Modeling](/images/lab_email_12.png) ![Threat Modeling](/images/lab_email_13.png)

10. Access the details of the scenario run when it completes.

11. Click on the Details button to reveal a summary of the Passed and Failed results:

     ![Email Lab](/images/lab_email_14.png)

12. Inform your instructor to place additional security measures on your Outlook 365 student account and provide your student username (for e.g., student01). An example policy in the administrative section of Outlook 365, which is only accessible by the administrator, is captured below when applied to a specific user (for i.e., student01@keysight.com), group, or domain:

     Pay special attention to the custom attachment types since Outlook 365 does not 

     ![Email Lab](/images/lab_email_15.png)

     ![Email Lab](/images/lab_email_16.png)

     Wait for confirmation from the instructor or administrator regarding the policy changes.
 
13. Re-run your scenario make a note of your new results:

     ![Email Lab](/images/lab_email_17.png)

14. **Advanced** – Create and run the Lazarus APT – Phishing scenario (located under Assessments -> Kill Chain Security) and make a note of the results. Did Outlook 365 successfully quarantine the attachment from the phishing attempt?


## {{% heading "whatsnext" %}}
* Lab-7 [Endpoint Controls](/docs/tutorials/endpoint/).
