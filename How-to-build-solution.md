# How to build solution
There are two options to build this solution. If you would like to do just small modification (ex: change a title of the app) feel free to use the option #1. If you are going to do deep customization the best way to setup a dev environment locally and use the option #2. 

### 1. How to build this solution using GitHub Actions workflow
- Fork this repository
- Go to Actions tab and select **Build sppkg** and click Run Workflow
![image](https://user-images.githubusercontent.com/11201670/186899993-2c8c5aef-e799-451a-829a-de07655c9168.png)
- Download a ready to use sppkg from release tab in your fork

### 2. How to build this solution locally
Before following the steps in this article, be sure to [Set up your SharePoint Framework development environment](https://docs.microsoft.com/en-us/sharepoint/dev/spfx/set-up-your-development-environment)
- Clone this repository
- Ensure that you are at the solution folder
- In the command-line run:
  - **npm install**
  - **gulp serve --nobrowser**
  - **gulp bundle --ship**
  - **gulp package-solution --ship**