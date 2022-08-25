1. Upload the latest version of sppkg https://github.com/Mikhail2k15/viva-connections-company-communicator/releases into your SharePoint https://[yourtenant]-admin.sharepoint.com/sites/appcatalog/_layouts/15/tenantAppCatalog.aspx/manageApps
2. Approve the required permission https://[yourtenant]-admin.sharepoint.com/_layouts/15/online/AdminHome.aspx#/webApiPermissionManagement
3. Add https://[yourtenant].sharepoint.com record into CORS Allowed Origins for your App Service
![image](https://user-images.githubusercontent.com/11201670/186662468-fc622dd1-cdce-40fc-b195-26e17a239059.png)

4. Add ACE into your Viva Connections Dashboard and provide the required settings.
Application ID URI and Resource endpoint are from your **Company Communicator App** AAD App registration
![image](https://user-images.githubusercontent.com/11201670/186649190-f011a5bc-bb1f-4454-8525-4bcb68a47991.png)
