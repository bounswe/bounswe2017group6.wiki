## Test Case ID: 1

**Test Priority:** High

**Module Name:** Sign-up and Login

**Test Title:** Sign-up

**Purpose:** Testing if the a user can sign-up without any problem

**Related Requirements:** 1.1.1.1.1

**Test Designed By:** Merve Cerit

**Test Design Date:** 01/01/2018

**Test Executed By:** 

**Test Execution Date:** 

**Pre-conditions:** The system should be up and running.

| Steps | Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Locate and Click to 'Sign Up!'button in the screen | N.A. | New Page with Empty Fields are shown | | |  |
| 2 | Enter the name,surname,about,phone,username, e-mail, and password. | Simge,Girgin,Civil Engineer, 05424424242,simgegirgin,simge@gmail.com, 123456 | N.A |  |  | |
| 3 | Click Add Interest button| N.A |Pop-up is opened| |  |  |
| 4 | Search for interest| "Civil E" |Civil Engineering should be seen in the list| |  |  |
| 5 | Add the selected interest by selecting the Civil Engineering clicking OK |N.A | Pop-up is closed, Civil Engineering with red text is shown below | | |  |
| 5 | Click Sign up button |N.A |Sign in page is opened. | | |  |

**Post-Conditions:** N.A


## Test Case ID: 2

**Test Priority:** High

**Module Name:** Group

**Test Title:** Creating a group.

**Purpose:** Testing if a user can create a group without any problems.

**Related Requirements:** 1.1.2.3

**Test Designed By:** Baris Ucakturk

**Test Design Date:** 01/01/2018

**Test Executed By:** 

**Test Execution Date:** 

**Pre-conditions:** User must be a registered with e-mail, username and password.


| Steps | Test Steps | Test Data| Expected Result | Actual Result| Status(Pass/Fail)| Notes|
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1 | Click "Group" button on homepage.  | N/A  | Groups page opens.  | N/A | N/A | N/A|
| 2 | Click Group creation button.  | Group creation page opens. | N/A  | N/A | N/A | N/A|
| 3 | Enter group's name.  |"Cryptocurrencies." | N/A  | N/A  | N/A | N/A |
| 3 | Enter group's description.  |"Latest news from cryptocurrency." | N/A  | N/A  | N/A | N/A |
| 4 | Click "Tag" button to write related information about group.  | "#Bitcoin, #Blockchain" | N/A  | N/A | N/A | N/A|
| 5 | Choose privacy, public or private.  | privacy= "public"  | N/A  | N/A | N/A | N/A
| 6 | Click "Create" button. | N/A  | The new public group Cryptocurrencies' page opens.| N/A | N/A | N/A

**Post-conditions:** A new group "Cryptocurrencies" is created. The founder of the group is a moderator.



## Test Case ID: 3

**Test Priority:** High

**Module Name:** Sign-up and Login

**Test Title:** Logging in InterestHub.

**Purpose:** Testing if the logging in to the system works

**Related Requirements:** 1.1.1.1.3

**Test Designed By:** Merve Cerit

**Test Design Date:** 01/01/2018

**Test Executed By:** 

**Test Execution Date:** 

**Pre-conditions:** System should be up and running. User should have an account.


| Steps | Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Locate the email and password fields on the screen | N/A | N/A | | |  |
| 2 | Type e-mail address  | "simgegirgin" | N/A |  | |  |
| 3 | Type password  | "123456" | N/A | | | |
| 4 | Press Sign in | N/A | Redirected to the home page | | |  |


**Post-Conditions:** If his/her email or password do not match with any account's email and password in database, it will appear an error message "Login Failed" on the page, otherwise he/she will be directed to the home page .


## Test Case ID: 4

**Test Priority:** High

**Module Name:** Search

**Test Title:** Search Group and User

**Purpose:** Testing whether a user can search for a user and group

**Related Requirements:** 1.1.1.2.4 

**Test Designed By:** Merve Cerit

**Test Design Date:** 01/01/2018

**Test Executed By:** 

**Test Execution Date:** 

**Pre-conditions:** System should be up and running. User should be registered and logged in. Groups of Cambodia Backpackers and BJK should exist in the system. Users barisu and kral should exist in the system.


| Steps | Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Click magnifier button on the screen (upper right) | N/A |List of groups and Users should be seen. | |  | |
| 2 | Type search keyword  | Cam | Cambodia Backpackers should be seen in the group list. There should be no user listed in the user list. |  |  |  |
| 3 | Click to Cambodia Backpackers | N/A | User is redirected to the group profile of Cambodia Backpackers | | |  |
| 4 | Click the left arrow button on the screen | N/A | User is redirected to timeline.|  | | |
| 5 | Click magnifier button on the screen (upper right) | N/A |List of groups and Users should be seen. | |  | |
| 6 | Type search keyword  | Bar | No groups should be listed in the group list. barisu should be seen in the user list. |  |  |  |
| 7 | Click to barisu | N/A | User is redirected to the profile of the user : barisu | | |  |
| 8 | Click the left arrow button on the screen | N/A | User is redirected to timeline.|  | | |

**Post-Conditions:** 


## Test Case ID: 5

**Test Priority:** High

**Module Name:** Group

**Test Title:** Creating a new event

**Purpose:** Testing if user be able to create event succefully

**Related Requirements:** 1.2.5.3

**Test Designed By:** Emre Eren

**Test Design Date:** 09/05/2017

**Pre-conditions:** User must be logged in to InterestHub.


| Steps | Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Open group's home page | N/A | "Create Event" is appeared. | N/A | N/A | N/A |
| 2 | Click the "create event" button  | N/A | Event creation page opens | N/A | N/A | N/A |
| 3 | Enter event name | SpringFest | N/A | N/A | N/A | N/A |
| 4 | Enter event description | Come and join us to enjoy great concerts | N/A | N/A | N/A | N/A |
| 4 | Enter event date and time | 18-05-2017 | N/A | N/A | N/A | N/A |
| 4 | Enter event place | Boğaziçi University | N/A | N/A | N/A | N/A |
| 4 | Click "create event" button | N/A | Event page of "SpringFest" is opened | N/A | N/A | N/A |


**Post-Conditions:** A new event is created and published on the group. If group is public, event can be seen by anyone, if private, event can be seen by only group members. Event is also recorded in database.


## Test Case ID: 6

**Test Priority:** High

**Module Name:** Sign Up

**Test Title:** Sign Up

**Purpose:** Testing if the Sign Up functionality works as intended

**Related Requirements:** 1.1.1.1

**Test Designed By:** Yusufcan Manav

**Test Design Date:** 09/05/2017

**Pre-conditions:** No

| Steps | Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Open website's homepage | N/A | On the bottom sign up section appears. | N/A | N/A | N/A |
| 2 | Type e-mail address  | "example@outlook.com" | N/A | N/A | N/A | N/A |
| 3 | Type repeat e-mail address  | "example@outlook.com" | N/A | N/A | N/A | N/A |
| 4 | Type password  | "123456" | N/A | N/A | N/A | N/A |
| 5 | Type repeat password  | "123456" | N/A | N/A | N/A | N/A |
| 6 | Type name  | "test" | N/A | N/A | N/A | N/A |
| 7 | Type last name  | "case" | N/A | N/A | N/A | N/A |
| 8 | Enter birth day  | "01/01/1990" | N/A | N/A | N/A | N/A |
| 9 | Press enter | N/A | Redirected to the home page | N/A | N/A | N/A |


**Post-Conditions:** A new account is created if this given e-mail doesn't have an account related to it.

## Test Case ID: 6

**Test Priority:** High

**Module Name:** Template

**Test Title:** Creating template

**Purpose:** Testing whether the user creates template succesfully or not.

**Related Requirements:** 1.1.1.2

**Test Designed By:** Baris Ucakturk

**Test Design Date:** 01/01/2018

**Pre-conditions:** User must be joined to the corresponding group.

| Steps | Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Click on "Templates" button| N/A | Templates page opens. | N/A | N/A | N/A |
| 2 | Click on "New Template" button| N/A | Template creation page opens. | N/A | N/A | N/A |
| 3 | Type content name  | "Location" | N/A | N/A | N/A | N/A |
| 4 | Click on "Add field"  | N/A | Fields pop-up opens | N/A | N/A | N/A |
| 5 | Click "Text" to select field type  | N/A | Location field are created. | N/A | N/A | N/A |
| 6 | Click on "Add field"  | N/A | Fields pop-up opens | N/A | N/A | N/A |
| 7 | Click "Image" to select field type  | N/A | Image field is created. | N/A | N/A | N/A |
| 8 | Click on "Add field"  | N/A | Fields pop-up opens | N/A | N/A | N/A |
| 9 | Click "Dropdown" to select field type  | N/A | Dropdown field is created. | N/A | N/A | N/A |
| 10 | Type name for dropdown  | "Eligible to private park" | N/A | N/A | N/A | N/A |
| 11 | Type values for dropdown  | "yes,no" | N/A | N/A | N/A | N/A |
| 12 | Click "Next" button to create dropdown  | N/A | Dropdown is created. | N/A | N/A | N/A |
| 13 | Click "Checkbox" to select field type  | N/A | Checkbox field is created. | N/A | N/A | N/A |
| 14 | Type name for checkbox | "Foods" | N/A | N/A | N/A | N/A |
| 15 | Type values for checkbox| "Thai,Italian,Mexican" | N/A | N/A | N/A | N/A |
| 16 | Click "Next" button to create checkbox| N/A | Checkbox is created. | N/A | N/A | N/A |
| 17 | Click "Create" button to create template | N/A | Template is created | N/A | N/A | N/A |


**Post-Conditions:** A template is created in terms of the user's interest.