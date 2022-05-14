# How to Use Jetman app
![jetman logo](https://jetmanlabs.com/media/icons/MainPage_jetmanLogo2.png)

* Jetman is an API management platform to allow users to design, develop, test and collaborate with others to accelarate API development. Jetman platform provide secure ecosystem by allowing users to keep all their API data on their local premises and not worry of their data and credentials being shared to any third part cloud provider.
* Jetman saves all data on user premises, and users can use github or similar platform to collaborate within their organizations.

## Jetman Products and Offerings
- Jetman Studio - Manage, Design and develop API's
- Jetman Runner - Run entire project or suites for QA/Testing
- Jetrunner-cli - Run suites in headless mode from CLI for CI integration
- Jetrunner Marketplace - Publish API's to public marketplace for sharing
- Jetrunner Documentation - Generate API documentation from your suites.

## Table of Contents (App and CLI)
- [Getting Started](#getting-started)
- [Create Project](#create-project)
- [Import Project](#import-project)
  - [Import From Postman Collection](#import-from-postman-collection)
  - [Import Postman Workspace](#import-postman-workspace)
  - [Import Existing Jetman Backup(Project/Suites)](#import-existing-jetman-backup)
- [Manage Suites and Requests](#manage-suites-and-requests)
  - [Create suites and add Requests](#create-suites-and-add-requests)
  - [Modify suites or Requests](#modify-suites-or-requests)
  - [Reorder/Move suites or Requests](#move-suites-or-requests)
- [Response Assertions and Validations](#response-assertions-and-validations)
- [Response Extractor and Run-time Variables](#response-extractor-and-run-time-variables)
  - [Extract and save response fields in runtime-variables](#extract-and-save-response-fields-in-runtime-variables)
  - [How to use runtime-variables in requests](#how-to-use-runtime-variables-in-requests)
  - [Example-Automating Authentication using response extractor](Example-Automating-Authentication-using-response-extractor)
- [Environment Variables](#Environment-Variables)
  - [Run suites with various env using user defined env](#Run-suites-with-various-env-using-user-defined-env)
- [Switch Projects](#Switch-Projects)
- [Runner Module](#Runner-Module)
  - [How to run all requests using runner](#How-to-run-all-requests-using-runner)
  - [Using Env and Iterations](#Using-Env-and-Iterations)
  - [Understanding Responses and Assertions](#Understanding-Responses-and-Assertions)
- [Share and exporting Project/Suites](#Share-and-exporting-Project/Suites)
- [Import and Export from Curl](#Import-and-Export-from-Curl)
  - [Import from Curl](#Import-from-Curl)
  - [Export to Curl](#Export-to-Curl)
- [Advance Topics and Debugging](#Advance-Topics-and-Debugging)
  - [Opening Console window](#Opening-Console-window)
  - [Print Response Object in Console](#Print-Response-Object-in-Console)
  - [Select Env and Print Varaibles](#Select-Env-and-Print-Varaibles)
  - [Print Runtime Varaibles](#Print-Runtime-Varaibles)
- [Jetrunner-cli (Run APi suites from command line)](#Jetrunner-cli-(Run-APi-suites-from-command-line))
  - [Installation and Usage](#Installation-and-Usage)
  - [Command Line Options](#Command-Line-Options)
- [Marketplace](#Marketplace)
  - [Publish to Marketplace](#Publish-to-Marketplace)
  - [Import from Marketplace](#Import-from-Marketplace)
  - [Edit Marketplace Published API's](#Edit-Marketplace-Published-API's)
- [Mock Server](#Mock-Server)
  - [Create Api's](#Create-Api's)
- [FAQ's](#FAQ's)

# Getting Started

[![jetmanlabs video](http://i3.ytimg.com/vi/8pbItxrKSFc/hqdefault.jpg)](https://youtu.be/8pbItxrKSFc)

## Download Jetman App

![Microsoft logo](https://jetmanlabs.com/docs/media/ss/window.png)

[Windows Installer](https://github.com/jetmanlabs/app/releases/download/v23.4.25/jetman-Setup-23.4.25.exe)

![Apple logo](https://jetmanlabs.com/docs/media/ss/mac.png)

[MacOS Installer](https://github.com/jetmanlabs/app/releases/download/v23.4.25/jetman-23.4.25.dmg)

## Send First Request

As you open app, Jetman app creates default project. you can check path from setting icon in bottom right footer.
If you want to create a create a new project with user defined path in your local filesystem to save your suites and requests, refer [Create Project](#create-project).

To send First request

- Select Http method from 'GET' method dropdown.
- Enter request url in 'Enter Request url here' text bar.
- Add headers,auth,body as needed.
- Click on Send button on the right (green color)
- Response will be displayed in right panel and response time and status code on right top side.

Click image below to watch video [click to play]

[![jetman_send_first_request](https://user-images.githubusercontent.com/48234672/165219970-f90896fd-717c-4190-a0f5-cdfa304da408.png)](https://user-images.githubusercontent.com/48234672/165217879-922f4d0c-28ff-45c0-8acd-f875d134a882.mp4)

# Create Project

Jetman app saves all project suites and request data to user defined local filesystem and users can use github to collaborate with ther developers within their organizations. This way user credentials are safe within their premises without worrying about security and their API data on third party cloud providers. This makes Jetman unique and provides users a secure API deevlopment environment and saves all data in your premises.

- Open Jetman app and click on **New +** button (green button on top left)
- Enter the project name and select where to create/save that project in your system.
- After click on "create" button the project will created. Now yo can create suites and requests to save in this project.

Note: As a next step, to save a request, you need to create suite first.

Click image below to watch video [click to play]

[![jetman_create_new_project](https://user-images.githubusercontent.com/48234672/165220954-ad3f75c8-5a38-4f28-8095-450f805f809f.png)](https://user-images.githubusercontent.com/83591484/165430968-0ef01862-05e1-46e2-9ce2-b84d98e06f15.mp4)


# Import Project

Jetman allows you to import Jetman projects/suites or Postman WS or collections.

### Import From Postman Collection

- Open Jetman app and click on **Import** Tab (on top left)
- Click on **Postman backup** from left menu.
- Choose file of postman Collection which you want to import. (zip, json)
- After click import button your Postman Collection import should be success.

Click image below to watch video [click to play]

[![Import_postman_WS_collection](https://user-images.githubusercontent.com/48234672/165239787-7e110cdb-e8dd-40ab-8123-85cc4f7e9b06.png)](https://user-images.githubusercontent.com/83591484/165433270-4fd06a55-22bc-4a79-ac9f-800b5d1d2131.mp4)


### Import Postman Workspace

- Open Jetman app and click on **Import** Tab (on top left)
- Click on **Postman backup** from left menu.
- Choose file of Postman Workspace backup which you want to import. (zip, json)
- For Postman WS file, you will notice new fields to enter new project name and directory path where you want to Import Postman WS in your local system.
- After click import button your Postman Collection import should be success.

Click image below to watch video [click to play]

[![postman_ws_import](https://user-images.githubusercontent.com/48234672/165240287-0f461420-e44a-4076-b317-4389b564ef8c.png)](https://user-images.githubusercontent.com/83591484/165556991-de086133-7a10-4e50-9d47-c0ec7f663303.mp4)

### Import Existing Jetman Backup

User can Import shared or existing Jetman project export file (json), exported suite (json) or any cloned Jetman git repo or similar as directory, this option is popular if user use github to save API project to collaborated with other engineer within the organizations.


- Open Jetman app and click on **Import** button (on top left)
- Click on **Jetman backup** from left menu.
- There are two options:
   - Backup button (green button). Select this if importing an Jetman json backup file.
   - Directory button (Blue button). Select if importing from Jetman backup directory. Mostly used if Jetman project is git cloned as directory in your local filesystem. 
- For backup file import, you will be asked for new project name and location to save project data. If importing suites json file, it will be imported in current project.
- After click import button your Jetman backup/directory should be imported with success.

Click image below to watch video [click to play]
[![jetman_backup_import](https://user-images.githubusercontent.com/48234672/165242151-0f6478a5-3ccc-48f6-97cb-476532fd3d85.png)](
https://user-images.githubusercontent.com/83591484/165556916-1a29536b-6882-4429-9fae-d6b6349eaa26.mp4)

# Manage Suites and Requests

JETMAN Suites are group of saved requests that you can organize into folders. Every suites having requests in JETMAN appears under the suite tab of the sidebar.

### Create Suites and add Requests

- Create **New Suite** under suite tab which is lying besides history.
- Then click on add suite button and enter name of suite according to your choice and then save it.
- After suite is created then click on New Request from side 3 dots.
- Then enter request name and save it.
- Select the method of request like Get,Post,Put etc according to your requirement.
- Then enter URL in URL section and hit the save button.


Click image below to watch video [click to play]

[![suitecreate](https://user-images.githubusercontent.com/83591484/165560388-dbc576b1-ab84-44c2-87ed-0fae9c124c05.PNG)](
https://user-images.githubusercontent.com/83591484/165667749-9fc7dacf-9353-465f-8933-22b0e5d689d8.mp4)

### Modify Suites or Requests

You can Rename and delete the Request,Suites as per your requirement.

- **Rename Suite**- Select the suite which you want to rename.Click on rename from side 3 dots for renaming the suite.Enter the new name of suite which you want to rename
- **Rename Request**- You can rename the request as per requirement.The very first thing you need to do is select the request and click on rename option from side 3 dots and enter the new name of request which you want to rename.

Click image below to watch video [click to play]

[![rename](https://user-images.githubusercontent.com/83591484/165668628-9aefe41e-bae3-4c71-95e4-b4bf05375115.PNG)](
https://user-images.githubusercontent.com/83591484/165674774-2de3e47a-aba4-43f4-87e8-3bc1dc7e39cc.mp4)


### Reorder/Move Suites or Requests

JETMAN Provide Drag and Drop feature. you can re-order Suites,Requests in the sidebar by selecting them and dragging them to their new place. It will help you organize your Suites,Requests in a way that you like.

**1.Drag and Drop Suites or Requests**
- Select the Suite, Request which you want to move.
- Drag with mouse and release the mouse where you want to place your request and suite.<br>
   **Note:**- Make sure your location Suite is open. Like in this screenshot Suite3 is open. 
- Request always move with in the suite not at root level.

Click image below to watch video [click to play]

[![suitemove](https://user-images.githubusercontent.com/83591484/166088654-051c99ef-230e-4af2-8ad6-e14bd530059d.PNG)](
https://user-images.githubusercontent.com/83591484/166089060-469895bd-5d03-4598-9ded-11ecfc13c8bc.mp4)

**2.Move Suites or Requests**
- Select the Suite, Request which you want to move.
- You can select “Move to” option to move the Suite, Request.
- Select the suite where you want to move selected suite and press move here.
 

Click image below to watch video [click to play]

[![move2](https://user-images.githubusercontent.com/83591484/166089146-4c54506f-95ca-424e-bfd2-a851514710fc.PNG)](
https://user-images.githubusercontent.com/83591484/166089246-6c5cbd03-4b3f-4f2b-b3da-60bd5a4a70f7.mp4)

# Response Assertions and Validations

The main purpose of a test is to identify that for a situation given parameters of the system are as expected. To force that the parameters of the system are correct you need to assert the expected values with the actual values during a test run. Assertions are used to assert that expected and a values during a test run match. If they don’t match, the test fails with the output pointing directly to the failure.

### What is assertion?
Assertion is basically validating API response .And it is Node Js library Click here for Read More About Assertion on NodeJs documentation- 
[Link Node Js documentation](https://nodejs.org/api/assert.html)

### How to do Assertion?

By Using: **assert.equal()** method compare the values from it's response.

```diff
<!-- Let id for response of id -->
let id = response.body.data.id;

<!-- Now compare the value of ID -->
assert.equal(id,"2");

```
**Steps**
- Send the request and open ***Assertions*** tab.
- Put ```assert.equal() ``` command in  Assertion tab and send the request with send button.
- Check the assertion result in Response Assertion result tab in right side panel.

Click image below to watch video [click to play]


[![assertion](https://user-images.githubusercontent.com/83591484/166091209-316a9d74-a4c0-42b2-8c1b-e2cb791ced5e.PNG)](
https://user-images.githubusercontent.com/83591484/166091783-3c3f7809-8d9d-4713-b33c-e0180dc4b221.mp4)

### Assertion Failed

This result Fail because name is wrong.Expected Value that we entered and actual value is right value that assertion test give.

1. **Expected Value** is 25 thats what we write.<br>
2. **Actual Value** is the right id value=30.<br>
3. **Operator** is which operation we do in assertion.<br>

![assertionfailed](https://user-images.githubusercontent.com/83591484/166091933-51423806-3f66-4f2d-839a-397b4b073882.PNG)

# Response Extractor and Run-time Variables

### What is Response Extractor?
Response Extractor basically extracts the response in following way. In this we are going to show you the following tasks as follows. For retrieving data you need to enter the following examples in 'Response Extractor' body.

### Extract and save response fields in runtime-variables

You can use Runtime Variables you created just like environment variables.Runtime variable are stored temparory until you refresh the page .
 Set the Key/Value pair by using setEnv() function as shown. - Key is stored in "double quote" & Value is after comma
```setEnv("key",value) ```. Discuss in details in code as shown bellow.

```diff

//response of request for particular URL saved in variable
let id = response.body.id;

//Now Set the the variable it for Runtime Variables
setEnv("id", id );

```

### How to use runtime-variables in requests?

- Set the variable in **Response Extractor** Window .
- Put ``` setEnv("key",value)  ``` command in  Response Extractor tab and send the request with send button.
- Use that variable Name  in request as ${key}.
- It stores in ${key} dynamic variable till the page is refreshed. So this value is temporary stored.

Click image below to watch video [click to play]

[![setenv](https://user-images.githubusercontent.com/83591484/166092377-01057dd4-6d25-41fd-aa3e-664e704a0eda.PNG)](
https://user-images.githubusercontent.com/83591484/166093448-de031345-1d59-462a-a817-57559fa8a1c8.mp4)

### Example-Automating Authentication using response extractor

Uses of ``` setEnv("key",value) ``` in response extractor-
1.Use in headers.
2.Automating Authentication.

**Steps-**
- In response extractor use token variable ``` setEnv("token ",value) ``` for save token response value.
- Use that variable instead of using token value in next authorization request. Check video for more details.

Click image below to watch video [click to play]

[![token](https://user-images.githubusercontent.com/83591484/166137187-8704a980-ee75-4900-9798-2ccbc66040da.PNG)](
https://user-images.githubusercontent.com/83591484/166137192-43c48c42-2913-49c5-85fa-c02e3c31dad8.mp4)

# Environment Variables

An environment is a key-value pair. You can create environment variables by clicking on "Environment" from the sidebar. Environment variable are stored permanently until you delete it.Environment variables enable you to tailor your processing to different environments, for example local development versus testing or production. Only one environment can be active at a time. Environment Variables allows you to re-use values at multiple places.In dynamic variable stores response temporary but in Environment variable stores response permanently so that we can use that response in future also.

### How to Create Environment Variables explained in below steps-

-  Click on New Environment under Env tab: A modal box will be Opened.Click on +New Environment.
-  Enter Environment Name, Key and Value (We can add multiple Key/Value pairs with different name) as shown.

Click image below to watch video [click to play]

[![createEnv](https://user-images.githubusercontent.com/83591484/166137871-bc2fa502-7eca-40d6-8d5e-f689b1e4691b.PNG)](
https://user-images.githubusercontent.com/83591484/166137877-fedcca5f-ef78-4c02-9523-9959e783f1f0.mp4)

### How to use environment variable explained in below steps-

- Declare the variable ``` ${Key} ``` in URL section, headers, params etc. any where you want to use.
- Select the Env variable from upper dropdown which you want to use.
- Then send the request.

Click image below to watch video [click to play]

[![EnvVariable](https://user-images.githubusercontent.com/83591484/166138268-d6b8f183-330c-413f-950a-327fdec1bc0f.PNG)](
https://user-images.githubusercontent.com/83591484/166138289-81f55540-0267-4330-ad5d-e9887acb94d9.mp4)

# Runner Module

Runner module differs from studio module as in studio single request is sent and the response of single request will be shown, but in runner module you can select multiple suites having requests and get the response of all selected suites at same time. First we discuss about Runner window which is shown after click Runner on navbar in Studio.

### Runner Window
Click on Runner for open Runner window.

1. **Project selection:** The very first thing in runner module is you need to select the project in which you want to receive response.

2. **Environment:** The environment which we created in studio module & used for sending/saving the request.

3. **Iterations:** Iteration tends to "No. of times Responses" of all suites came.

4. **Delays:** It delays execution of requests within a suite (In millisecond).

5. **Run:** For run your selected suites.
  
[![runner](https://user-images.githubusercontent.com/83591484/166141591-ebc086d3-4d97-4899-ae32-c012299661ed.PNG)](
https://user-images.githubusercontent.com/83591484/166141591-ebc086d3-4d97-4899-ae32-c012299661ed.PNG)

### How to run all requests using runner?

- Open Runner module.
- Run all suites at same time by tick all the suites and press run button.

Click image below to watch video [click to play]

[![runner](https://user-images.githubusercontent.com/83591484/166289767-153db5f1-02ce-49d4-b755-2aba635de63e.PNG)](
https://user-images.githubusercontent.com/83591484/166142901-25f5ee6f-a457-4060-8cc3-b195b223ceab.mp4)

### Using Env and Iterations

**Iterations:** Iteration tends to "No. of times Responses" of all suites came.<br>.<br>
**Environment variables** : Variables enable you to store and reuse values in Jetman. By storing a value as a variable, you can reference it throughout your Suites, environments, requests, and test scripts. Variables help you work efficiently.<br>.<br>
**Using Environment variables in Runner**
- Select the environment variable in Runner window which we want to use.
- We Select different Environment Variable in runner for different response.

Click image below to watch video [click to play]

[![EnvRunner](https://user-images.githubusercontent.com/83591484/166289495-c40fe3bb-f708-4a6b-9a02-845a98ce9f91.png)](
https://user-images.githubusercontent.com/83591484/166292826-db190384-90d8-484c-a105-dc5000facfca.mp4)

### Understanding Responses and Assertions

In runner Module all request response and assertion result check very easily.

Click image below to watch video [click to play]

[![Runnerwindow](https://user-images.githubusercontent.com/83591484/166291723-98895459-0fcb-4f8f-897e-aabe047ef66a.png)](
https://user-images.githubusercontent.com/83591484/166292470-57c8eb62-50f6-444f-a84d-7a8ba7e2c931.mp4)

# Share and exporting Project/Suites

Jetman can import and export Jetman data, including Suites, environments, History and Authentication data. Jetman can also import non-Jetman  data in the form of Postman to help you consolidate your API development workflow.

### Share and exporting  Project

Jetman allows you to share the project via email and also supports export project.<br>

### How to Share and exporting  Project?
- Click on export button from upper left side.
- Export project in the form of json file or share via email. You Can Export Your history, Suites, Environment Variable which you want to save with project.

Click image below to watch video [click to play]

[![export](https://user-images.githubusercontent.com/83591484/166403248-b60d9ae2-906e-468c-b1fc-1080e29bcdd8.png)](
https://user-images.githubusercontent.com/83591484/166403291-4e244ec1-379a-4681-8a76-5dcbec7fe66d.mp4)

### Share and exporting  Suite

Click image below to watch video [click to play]

[![exportsuite](https://user-images.githubusercontent.com/83591484/166402378-b66e5189-4a91-473c-aef7-02a4b26545af.png)](
https://user-images.githubusercontent.com/83591484/166402405-ae4b4d50-3f38-4af5-aab5-811808a7764c.mp4)

# Import and Export from Curl

In Jetman, Export , import  cURL code in easy steps.

### What is cURL Request?

 cURL stands for “client URL” and is a command line tool that allows you to interact with websites. You can use it to make any type of web request.<br /><br /> The syntax for the curl command is as follows: <b>curl [options] [URL...]</b>
                <br /> <br /><b>Curl Options</b> <br>• -X , --request - The HTTP method to be used.<br /> • -i , --include - Include the response headers.<br /> • -d , --data - The data to be sent.
                <br /> • -H , --header - Additional header to be sent.

### Basic cURL Example
This cURL Includes --X (URL request) and --H (headers). The Jetman code for the request in curl looks as follows:

```diff
curl"https://mock.jetmanlabs.com/8e365312-384a-4c3c-9d45-47c0c61461cc/FetchUser" -X GET -H "Content-Type: application/json";
```

### Basic Authorization cURL
This cURL Includes --X (URL request) and --H (headers). URL request Include Authorization part.

```diff
curl"https://mock.jetmanlabs.com/8e365312-384a-4c3c-9d45-47c0c61461cc/FetchUser" -X GET -H "Authorization: bearer $your-token";
```

### cURL Include parameters

This cURL Includes --X (URL request) and --H (headers). URL request Include parameters part.

```diff
curl""https://mock.jetmanlabs.com/bf12d9f8-ee92-46c7-9ca4-a060c52fd6c7/GenerateUserBill?date=21-Oct-2021&UserId=4&BillNo=21&Amount=45"" -X GET -H "Authorization: bearer $your-token";

```

### Export to Curl

- First Send request.
- Click on cURL code Tab.
- cURL code successfully generated. Copy your cURL code with copy cURL button.

Click image below to watch video [click to play]

[![exportcurl](https://user-images.githubusercontent.com/83591484/166619657-0723be95-87f4-4ab5-9406-9037a8c3b7af.png)](https://user-images.githubusercontent.com/83591484/166619679-eb1dd245-1a94-40d9-966d-f6db2470d82f.mp4)


### Import from Curl

You can import cURL from Postman.

- To import your cURL code into Jetman, select Import in upper left.
- Select cURL import in Import Tab.
- Paste your cURL in textbox and Click on Import Now button. cURL is successfully imported.

Click image below to watch video [click to play]

[![cURLimport](https://user-images.githubusercontent.com/83591484/166620620-eabf8fc2-67bb-4610-86ce-1c5ede62019e.png)](https://user-images.githubusercontent.com/83591484/166857000-0022ca99-eb94-4a4a-844f-41fb6a85dbac.mp4)

# Advance Topics and Debugging

Jetman provides Console Window for debugging the process of finding and fixing errors. Jetman Console to help debug Jetman Suites and API Request. 
Keeping the console open while you work in Jetman will increase the visibility of your network calls and logged messages. That way, you can track request executions, exceptions, and errors as they happen. These real-time insights can help you identify and fix errors quickly. 

### Opening Console window

- Open the Jetman Console with shortcut press anywhere on jetman window and type JET.
- 2nd way to open Console press buttom right Console Icon which is near with Eye Icon.

Click image below to watch video [click to play]

[![openconsole](https://user-images.githubusercontent.com/83591484/166859149-36d53ca2-cdc1-450a-abc9-11503b5c9eba.png)](https://user-images.githubusercontent.com/83591484/166860409-957bb5f9-c073-47fe-ad88-5c9be5d2abc8.mp4)

### Print Response Object in Console

- Open Response Extractor tab.
- Write ``` console.log(response.body) ``` for fetch your whole response. 
- Then press send button Then Check in console window.

Click image below to watch video [click to play]

[![consoleresponse](https://user-images.githubusercontent.com/83591484/166860651-ce08fb3a-476a-4be9-8ba1-9685912c41a4.png)](https://user-images.githubusercontent.com/83591484/166861748-f2282d06-0761-4b3f-8125-4670d4985a24.mp4)

### Select Env and Print Varaibles

As we discussed above about Environment Variables enable you to store and reuse values in Jetman. Now we console the Environment Variables.
- Open Response extractor tab.
- Write ``` console.log(${EnvKey}); ```  in response extractor window for print in console window

Click image below to watch video [click to play]

[![printenvvariables](https://user-images.githubusercontent.com/83591484/167062792-514c92cc-911f-429a-8f28-f343bbc21464.png)](https://user-images.githubusercontent.com/83591484/167062805-f8aa5f1f-224d-4c46-a19a-7c917d9186bc.mp4)

# Jetrunner-cli (Run APi suites from command line)

Jetrunner is a command line interface. It allows users to run Jetman app suites requests from command line to automate API testing and integrate with CI pipeline using Jenkins or smilar build pipelines.

### Installation and Usage

Jetman is built on Node.Js. To run jetman, make sure you have Node.Js installed on your system. You can download and install Node.Js on Linux, Windows and MacOS. After you install **Node.Js** jetman is just command away. Install Jetman-CLI module from npm globally on your system, which allow you to run it from anywhere.

Install globally to run from any dir using -g option as below:

```diff
$ npm install -g jetrunner-cli
```
After successful install, ensure to check version using command: ``` jetrunner-cli --version ``` 

Click image below to watch video [click to play]

[![installjetrunner](https://user-images.githubusercontent.com/83591484/167064471-fc0290e3-8c95-4c23-803d-be5f26afa52c.png)](https://user-images.githubusercontent.com/83591484/167064492-9930bc5a-2e31-4510-8552-334736fc75a0.mp4)

### How to run Jetman app Project?

There are 3 ways to run jetman project suites:

1. Run from the Jetman project dir.
-  If you know the path of your project or find project path from settings->Project Settings window by clicking Settings icon in bottom right icon in footer.
- Open Command line tool then cd to project dir from command line using command cd and then run the following command.
- Write ``` jetrunner-cli ```  in command line.
- Then all your suites in project successfully run.
- If you want to show all yor request response then type ``` jetrunner-cli --showAll true ```.

Click image below to watch video [click to play]

[![jetrunercli](https://user-images.githubusercontent.com/83591484/167286635-f022040b-5311-488c-a65d-99e4dbdbdae6.png)](https://user-images.githubusercontent.com/83591484/167286643-4f74d34f-b385-490b-b7e3-d3915e7cd840.mp4)

2. Run using option --project.<br>
With this option, you user can run from any dir by specifying the project path as below. Replace PATH_OF_PROJECT_TO_RUN with actual project filessytem path. Recommend to use absolute path.

```diff
$ jetrunner-cli --project PATH_OF_PROJECT_TO_RUN
```

3. Using config file.<br>

Using config file, this apporach works better if you have multiple projects with various parameters. users can create profiles in json format and run with confie file path and profile to run. steps: Create a file named configfile.json and create profile enteries with run time options as below and save the file. The sample config can also be downloaded from [https://jetmanlabs.com/assets/configfile.json](https://jetmanlabs.com/assets/configfile.json) . Enter project value as path of project and user can change profile name ans values of run time params like iteration from 1 to 2 or more etc.

```diff
$ jetrunner-cli --configFile CONFIG_FILR_PATH --profile NAME_OF_PROFILE_TO_RUN
```

### Command Line Options

Jetrunner CLI provides a rich set of options to customize a run. You can retrieve a list of options by running it with jetrunner-cli --help .

1. **--project:** Full absolute path of project to run. Relative path is not recommended.

2. **--delay:** Delay (in ms)

3. **--iteration:** number of iterations to run, default 1.

4. **--timeout :** Request timeout (in ms), default 60000 ms.

5. **--configFile:** path of a Jetman configuration file

6. **--env :** Active enviroment template, if ot given default env will taken.

7. **--tokenId:** Jetman token (to publish data to dashboard). Not supported at the moment.

8. **--profile:** Profile name from config file. This option works with config file having multiple profiles.

9. **--clear:** Clear the console, default false.

10. **--debug:** Prints parsed arguments, default true to show failed request logs, default true.

11. **--showAll true:** Display detailed log data for requests/response, default false. (show only failed requests logs. works with --debug)

12. **--publish:** Publish data to dashboard (Jetman dashboard). This feature is not supported yet.

# Marketplace

Easily store and collaborate around all your API artifacts on one central platform. Jetman can store and manage API

### Publish to Marketplace

you can publish API marketplace on JETMAN application. After clicking on API Marketplace,it opens website showing published API’s.Which you used for testing purpose. Explain below with steps:

- Select three dots Which Suite you want to publish and Select Add to marketplace from dropdown.
- Fill All the details about your API.
- Press Publish API after fill all details.
- Then your suite will show in Api Marketplace.

### Import from Marketplace

you can Import any publish API from marketplace in JETMAN application Which you used for testing purpose. Explain below with steps:

- You Can select any API from API marketplace.
- Press Open in Jetman button then dialog box is appear press open button from dialog box.
- Then Set project name by your choice and choose directory where you wanna save project.
- Then Test that API.

Click image below to watch video [click to play]

[![ImportMarketplace](https://user-images.githubusercontent.com/83591484/167288761-da97974f-8e5c-447c-9315-246c53825be0.png)](https://user-images.githubusercontent.com/83591484/167288772-6e6fea7f-2ba4-4865-80b3-ec19eca27421.mp4)

### Edit Marketplace Published API's

You can edit your publish API's.Explain below with steps:
- Open API Marketplace and make sure you have login in Marketplace.
- Click on your Email address which is shown in sidebar.
- Then press edit button on suite which you want to edit.
- Then press update info.

Click image below to watch video [click to play]

[![Editmarketplace](https://user-images.githubusercontent.com/83591484/167289189-16d76f28-b650-4059-8671-b79e4a6c614b.png)](https://user-images.githubusercontent.com/83591484/167289191-289f9d1c-318d-4268-bf56-7eb36afb8bb6.mp4)

# Mock Server

Mock server provides dummy API's for testing purpose so you can test your application. You can open Mock server from App and from navbar also.

### Create Api's

How to Create Dumy API in Mock Server explained in steps below:
- First select the method of your Request like Get, post etc.
- Write name of Api in textbox and response which you want to display in your Api.
- Press publish button then the dialog box appears you can copy URL and also test that Api here.
- You can also check response in JETMAN app, Paste the Copied URL in URL section in Jetman app.

Click image below to watch video [click to play]

[![mockserver](https://user-images.githubusercontent.com/83591484/167291790-12778180-4483-45d7-a359-82dba4a557c0.png)](https://user-images.githubusercontent.com/83591484/167291799-ddd66bc1-3624-4ed0-b15a-16d8525e69ce.mp4)'

# FAQ's

Frequently asked questions for Jetman App

### How to use token in other request?

Refer topic-  How to use runtime-variables in requests?

In Below screenshot **access-token** is run time variable so we use in other request  syntax- **${access-token}** .
![usesetenv](https://user-images.githubusercontent.com/83591484/168203553-8a95212b-688a-4abd-9f23-2341c740b2ef.PNG)
