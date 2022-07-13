## Get your Application Insights Application ID

1. Log in to the [Azure Portal](https://portal.azure.com/).
2. Navigate to the Application Insights resource created in the Company Communicator resource group.
3. In the sidebar, navigate to **Configure >  API Access** on the sidebar.
4. Copy the Application ID for the next step.

## Open Power BI Template
1. Open the Power BI Template and paste your Application Insights Application ID.
2. After loading the tables with your populated data, you should now see insights from your Company Communicator.

Note: You may run into authentication issues when opening the template. If so, perform the following steps to re-authenticate the template with your Application Insights service:
1. Open the Template
2. File > Options and Settings > Data Source Settings
3. Click "Global permissions"
4. Click on anything resembling "api.logalytics.io" and Clear Permissions > Clear Permissions > Delete
5. Close and Re-open the Template
6. Paste your Application Insights AppId
7. Click Load
8. Important: Select Organizational Account > Sign In > Connect
