### **Task 2 – Phishing Email Analysis**



1\. Objective

To examine a suspicious email and identify signs of phishing by checking the sender, links, message content, and email header authentication results.



2\. Phishing Email Used

A fake Netflix billing alert claiming the user’s account will be suspended unless billing details are updated.

Sender: alerts@netfIix-billing.com (typosquatted domain)



3\. Tools Used

\- MXToolbox Email Header Analyzer

\- Browser link hover check

\- Manual inspection



4\. Phishing Indicators Found

\- Fake sender domain that imitates “netflix.com”

\- Urgent message (“suspended in 12 hours”)

\- Suspicious link: netflix-update-account-confirmation.com

\- Generic greeting (“Dear User”)

\- SPF, DKIM, and DMARC all failed in header analysis

\- Reply-To and Return-Path do not belong to Netflix



5\. Why It Is Phishing

The email tries to trick the user into opening a fake link and entering login or payment details. The header results and the fake domain confirm it is not from Netflix.



6\. Conclusion

This email is a phishing attempt. It should be deleted and reported. Users must only update account information through official Netflix websites.



