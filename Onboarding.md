use https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/wiki/DevOps

# Onboarding Procedures
## Quota Increase

By default, a Billing Account can only be linked to a certain number of projects, based on a variety of factors. A temporary workaround is to create additional billing accounts to get quota per account - or associate an existing billing account from another organization - see https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/blob/main/docs/google-cloud-onboarding.md#onboarding-category-3b1-3rd-party-email-account---3rd-party-aws-route53-domain-validation---reuse-existing-billing-account

#### Billing Quota
- default 5 per billing account - add 10-20 at a time
https://support.google.com/code/contact/billing_quota_increase

#### Project Quota
- default 50 per organization - add 20-50 at a time
https://support.google.com/code/contact/project_quota_increase

To submit a quota increase follow the next steps:
* try to ask for under 50 at a time - as 50 is the verification point where the automated approval may not kick in - try for 20-30
* Fill out the billing quota increase from the default 5 directly via https://support.google.com/code/contact/billing_quota_increase
* or
* Create (at least) 5 projects, or more, under the folder created in the GCP validation steps section.
* On the left menu, go to Billing and select “My Projects”. Notice that the last project has billing disabled.
* In the Actions column, click the "More Actions" (3 dots) icon corresponding to the project. Select “Change Billing”. 

<img width="1670" alt="Screen Shot 2022-06-05 at 11 04 01" src="https://user-images.githubusercontent.com/24765473/172057176-2b2d3ba4-63e4-417c-80f8-ea04001920e3.png">

* Select a Billing account and click “Set Account”.

<img width="513" alt="Screen Shot 2022-06-05 at 11 04 32" src="https://user-images.githubusercontent.com/24765473/172057181-132ecd4e-8cc7-42d9-a1cb-1c585c8a3472.png">

* The following message will appear. Select “Request Quota Increase”. 

<img width="555" alt="Screen Shot 2022-06-05 at 11 04 39" src="https://user-images.githubusercontent.com/24765473/172057185-ad218feb-6187-4846-b407-f0aeffc1782f.png">

* Provide the required information and submit the quota increase request.

<img width="1663" alt="Screen Shot 2022-06-05 at 11 05 45" src="https://user-images.githubusercontent.com/24765473/172057188-1260a4f6-82b3-4d9c-b156-654678f1ff9a.png">

<img width="1660" alt="Screen Shot 2022-06-05 at 11 05 55" src="https://user-images.githubusercontent.com/24765473/172057198-860fa182-e4b7-487d-9ba5-9f944dcf76be.png">

Instead of submitting a Quota Increase request, you can also create another Billing Account.
* Go to Billing, select “My Billing Accounts” and click “Create Account”.
* Provide the payment information required.

<img width="1665" alt="Screen Shot 2022-06-05 at 11 24 46" src="https://user-images.githubusercontent.com/24765473/172058013-9aa6fac3-58de-441a-8c76-2ba17f0cd95f.png">

<img width="1667" alt="Screen Shot 2022-06-05 at 11 25 16" src="https://user-images.githubusercontent.com/24765473/172058016-6d6e8cfd-37a6-48eb-87c1-1e6e820369a3.png">

### Increasing Quotas
Ask for 20 from the default 5 for project/billing association - create 6 projects and assign billing on the 6th to get the popup.
Select "paid services" and you will get approved in 3 min in most cases.
For example

Fill out the form - note the paid services and less than 50 request

Usually you get 2 emails - the request and the response - lately we recieve just the response for billing/quota within 3 min.  This is on an account that has been on past the 90 day credit period and with previously approved requests

<img width="1284" alt="Screen Shot 2022-11-16 at 12 33 15" src="https://user-images.githubusercontent.com/24765473/202252196-9fb40c72-bb52-40c0-827a-aa6f545c600a.png">

## Cloud Identity License Increases
By default your organization receives 50 licences for Cloud Identity Free edition.  This will increase to 100 if you purchase services like Google Workspaces.  If you require more than 50 or 100 licences and/or are prototype identity federation you can request more licenses by filling out the following form from your admin console.

- I could have used a support case instead (don't think the client has a support contract yet) - next time
- https://console.cloud.google.com/support/createcase/v2?project=biometric-ol

Navigate to admin | billing | subscriptions

<img width="1562" alt="Screenshot 2023-05-18 at 4 45 21 PM" src="https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/assets/94715080/aefbd7fb-43a3-4a4c-b5b1-d64566f0a648">

- click on the link in "Learn More"
- <img width="1444" alt="Screenshot 2023-05-18 at 4 46 04 PM" src="https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/assets/94715080/c8508c90-8d35-468a-929a-098ccbf20bed">

- https://admin.google.com/ac/billing/subscriptions/i9T-sfdXnZik1HvrbBnqZA
- https://support.google.com/cloudidentity/answer/7295541?hl=en
- Learn More | Increase your user cap | Fill out this form
- https://support.google.com/a/contact/cloud_id_increase

The process will take around 1 hour - you may get asked for verification of your request.

