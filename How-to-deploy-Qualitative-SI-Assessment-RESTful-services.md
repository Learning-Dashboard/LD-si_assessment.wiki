## How to deploy

Prerequisites: 
* A web server, e.g. Tomcat
* Oracle Java JRE
* A SI Assessment Model (BN) in .dne format, with its factors' and SI's IDs and categories equal as the ones configured in the running Learning Dashboard environment

Deployment steps:
1. Deploy [LD-si_assessment-rest](https://github.com/learning-dashboard/LD-si_assessment-rest) application in your Web Server.

2. Create the SI through the dashboard, following these [instructions](https://github.com/learning-dashboard/LD-learning-dashboard/wiki/How-to-manage-Strategic-Indicators), and uploading the BN in the "Assessment Model" field.