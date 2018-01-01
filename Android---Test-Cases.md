## Test Case ID: 1

**Test Priority:** High

**Module Name:** Searching

**Test Title:** Searching for an item

**Purpose:** Testing if the searching functionality works as intended

**Related Requirements:** 1.6.1, 1.6.2, 1.6.3

**Test Designed By:** Muhammed Fatih Balın

**Test Design Date:** 08/05/2017

**Pre-conditions:** The search bar should be visible


| Steps | Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Locate the search box on the screen | N/A | N/A | N/A | N/A | N/A |
| 2 | Type the search word | "Go Lovers" | N/A | N/A | N/A | N/A |
| 3 | Choose the search by groups option | N/A | N/A | N/A | N/A | N/A |
| 4 | Press enter | N/A | Search results are shown | N/A | N/A | N/A |


**Post-Conditions:** If a group called "Go Lovers" exists, it should be visible on the screen at the top and any other relevant groups should also be listed.



## Test Case ID: 2

**Test Priority:** High

**Module Name:** Group

**Test Title:** Creating a group.

**Purpose:** Testing if a user can create a group without any problems.

**Related Requirements:** 1.1.2.3

**Test Designed By:** Berkay Kozan

**Test Design Date:** 08/05/2017

**Test Executed By:** N/A

**Test Execution Date:** N/A

**Pre-conditions:** User must be a registered user.


| Steps | Test Steps | Test Data| Expected Result | Actual Result| Status(Pass/Fail)| Notes|
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1 | Click "Create Group" button on homepage.  | N/A  | Group creation page opens.  | N/A | N/A | N/A|
| 2 | Enter a group name.  | "Go lovers" | N/A  | N/A | N/A | N/A|
| 3 | Enter group's description.  |"This group brings Go players together." | N/A  | N/A  | N/A | N/A |
| 4 | Click "Enter an URL" button in "Group Icon" section.  | N/A | URL pop-up of InterestHub opens. | N/A | N/A | N/A|
| 5 | Enter an URL.  | "https://assets.wired.com/photos/w_1440/wp-content/uploads/2016/01/DeepMind_Go_Press_3.jpg" | N/A | N/A | N/A | N/A|
| 6 | Enter tags.  | "#Brainy, #Fun"  | N/A  | N/A | N/A | N/A
|7| Choose privacy, public or private.  | privacy= "public"  | N/A  | N/A | N/A | N/A
|8| Click "Create" button. | N/A  | The new public group Go lovers's page opens.| N/A | N/A | N/A

**Post-conditions:** A new group "Go lovers" is created. The founder of the group is a moderator.



## Test Case ID: 3

**Test Priority:** High

**Module Name:** Log in

**Test Title:** Logging in InterestHub.

**Purpose:** Testing if the logging in to the system works

**Related Requirements:** 1.1.1.3, 1.1.1.4

**Test Designed By:** Yağmur Ceren Dardağan

**Test Design Date:** 08/05/2017

**Pre-conditions:** Having an account on InterestHub.


| Steps | Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Locate the login bar on the screen | N/A | N/A | N/A | N/A | N/A |
| 2 | Type e-mail address  | "example@outlook.com" | N/A | N/A | N/A | N/A |
| 3 | Type password  | "123456" | N/A | N/A | N/A | N/A |
| 4 | Press enter | N/A | Redirected to the home page | N/A | N/A | N/A |


**Post-Conditions:** If his/her email or password do not match with any account's email and password in database, it will appear an error message "E-mail or password is not correct." on the page, otherwise he/she will be directed to the home page .


## Test Case ID: 4

**Test Priority:** High

**Module Name:** Tag

**Test Title:** Tagging item while creating.

**Purpose:** Testing whether a user can tag an item while creating it.

**Related Requirements:** 1.1.1.3, 1.1.1.4

**Test Designed By:** Yusuf Hakan Kalayci

**Test Design Date:** 09/05/2017

**Pre-conditions:** User must be logged in to InterestHub.


| Steps | Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Browse the post creation page | N/A | N/A | N/A | N/A | N/A |
| 2 | Fill the post creation form.  | Yurdumun sairleri kosesine uzun zamandir siir yazip gonderen bir robot var. | N/A | N/A | N/A | N/A |
| 3 | Add tags to post | tags = "siir, AI, YapayZeka" | N/A | N/A | N/A | N/A |
| 4 | Click the create button |  | The post is created with tags siir, AI and YapayZeka. | N/A | N/A | N/A |


**Post-Conditions:** A new content is created and published on the group. All relations between post, user and tags are established in the database.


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

**Test Priority:** Medium

**Module Name:** Sign Up

**Test Title:** Sign Up with Facebook

**Purpose:** Testing if the Sign Up with facebook functionality works as intended

**Related Requirements:** 1.1.1.2

**Test Designed By:** Yusufcan Manav

**Test Design Date:** 09/05/2017

**Pre-conditions:** No

| Steps | Test Steps | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Open website's homepage | N/A | On the bottom sign up section appears. | N/A | N/A | N/A |
| 2 | Click Connect with Facebook  | N/A | A facebook pop up should appear. | N/A | N/A | N/A |
| 3 | Click OK in this pop up  | N/A | Redirected to the home page | N/A | N/A | N/A |


**Post-Conditions:** A new account is created if this given facebook account doesn't have an account related to it.