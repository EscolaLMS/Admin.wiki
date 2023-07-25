| Implemented? | System functionality. | Test name | Type of scenario passage | Manual scenario | Link to the task in Jira in which the manual scenario will be placed | Expected effect | The actual effect of the script | Test environment (PC/Laptop/Tablet/Android/iOS) | Test account (admin/trainer/user) | Tester | Date of execution | Comments/questions |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| x | Logging in | Login to the admin panel. | Scenario transition test. | 1) The user opens the login page with the admin panel. 2) The user clicks in the upper field <Please enter> and enters the correct e-mail. 3) The user clicks in the bottom field <Please enter> and enters the correct password. 4) The user clicks the <login> button. 5) The user opens the administrative panel on a welcome dashboard. | - | After completing the fields <Please enter> and other fields, the login process goes on. | Login is going properly. | Googlechrome/PC/Laptop/Android | Admin/trainer | Artur Kobos | 10.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| x | Logging | Loggy from the admin panel. | Scenario transition test. | 1) The user opens the Dashboard administrative panel. 2) User clicks in the field of name and surname in the upper right corner and click in navigation <log out>. 3) The platform is logged out and the message "You Have Been Successfully Logged out!" | - | After clicking on the <PLEGOGE> Logging field, it runs correctly. | Loggy goes properly. | Googlechrome/PC/Laptop/Android | Admin/trainer | Artur Kobos | 10.05.2023 | The notification requires translation:  "You Have Been Successfully Logged out!" |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Change of the Platform language | Switching between languages. | Scenario transition test. | 1) the user goes to the website 2) The user clicks on the developed list of languages located in the upper part of the page 3) the user clicks in the selected language | - | The page is translated into a selected language. |  | Googlechrome/PC/Laptop/Android | Admin/trainer |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Dashboard | Moving admin Dashboard elements. | Scenario transition test. | 1) The user opens the Dashboard administrative panel. 2) displays the elements on the Dashboard. 3) The user clicks and holds the field with the Dashboard element and moves it with the help of drag and slide into any selected place of the welcome screen. | - | After clicking on the mouse button and holding on Dashboard elements, you can freely move the elements according to the selected order of the arrangement. | The shift of the elements went properly. | Googlechrome/PC/Laptop | Admin/trainer | Artur Kobos | 10.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Dashboard | Changing the size of admin Dashboard elements. | Scenario transition test. | 1) The administrator logs in to the administrative panel 2) in the "Welcome" tab | - | Dashboard elements change the size correctly as desired by the user. | The administrator has the ability to change the size of individual elements | Chrome 113.0.5672.93 | Admin/trainer | Monika Power | 15.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Dashboard | Displaying grades of a specific course. | Scenario transition test. |  | - | After clicking the drop -down belt <Please> in the Dashboard module "Measure the grades for your courses". If the course has grades, they are correctly displayed in the module. |  |  |  |  |  | Manipulation has 1 rating. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Dashboard | Going to the Platform front page. | Scenario transition test. |  | - | After clicking <Go to your platform> the platform front page is displayed. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Dashboard | Going to the form of creating a new course from the Dashbord module. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) The user chooses <Create a new> | - | After clicking the blue <+> button, the inscription below "Create a new" is displayed by the form of adding a new course to the platform. | The user is correctly related to creating a new course | Chrome 113.0.5672.93 | Admin/trainer | Monika Power | 16.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Dashboard | Transition to the course of the course from the Dashbord module. | Scenario transition test. | 1) The user enters the admin page and logs in 2) on Dashboard he finds the "Your Courses" module 3) At the selected course, "Manage the course" | - | After clicking the <ad button> in the Dashboard module "Your Courses", the form of the existing course form is displayed. | The button is displayed correctly, after clicking the user is transferred to the course editing | Chrome 113.0.5672.93 | Admin/trainer | Monika Power | 16.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list | Edition of the existing course. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) The user selects a course from the displayed list and clicks into the <edition> pen icon | - | The user is transferred to the edition screen of the previously selected course. | The administrator is correctly transferred to the course edition page | Chrome 113.0.5672.93 | Admin | Monika Power | 15.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list | Removing an existing course. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) The user selects the course from the displayed list and clicks into the bin icon <lepuń> 5) The message is displayed "Do you really want to delete this record?" - the user clicks the <AY> button | - | The user removes the selected course. | The course is correctly removed | Chrome 113.0.5672.93 | Admin | Monika Power | 15.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list | Exports of an existing course. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) The user selects a course from the displayed list and clicks into the export icon <Export> |  | The user exports the course. | The course is downloaded in .zip format | Chrome 113.0.5672.93 | Admin | Monika Power | 15.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list | Cloning the existing course. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) The user selects the course from the displayed list and clicks in the Klaonuj <Lonuj> icon |  | The user clons the selected course. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list | Import of an exported course file. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) The user clicks in the <PORT File> button located in the upper part of the page 5) The user selects the file from the disk and imports |  | The user correctly imports the course that appears on the list of courses. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list | Creating a new course. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) the user clicks in the <Stwość new> button located in the upper part of the page 5) the user clicks <title> and enters the title of the course 6) the user clicks in <westituj> and enters the subtitle of the course 7) The user clicks <summary> and enters the course summary 8) the user clicks in <pent> and complements the description of the course 9) The user clicks in the field <active from> and selects the date of the course activation 10) The user clicks in the field <Active to> and selects the date of the course of the course 11) The user clicks in the field of course> and fills 12) the user clicks in the field <hours to complete the course> and fills up 13) The user chooses a slider whether the course is to be public (colorful backlight) or private (gray filling) 14) The user clicks in <stort> and enters the course level 15) The user clicks in the <ex> field and selects the language language from the drop -down list 16) The user clicks in the <Status> field and chooses the status of the course 17) The user clicks in the field <pario> and chooses the group 18) The user clicks in the field <author/teacher> and chooses the author/teacher 19) the user clicks in the <confession> button |  | The user creates a course, there is a window to create course modules or transition to the course page. | The course is created, a message appears with the correct buttons | Chrome 113.0.5672.93 | Admin | Monika Power | 15.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Attributes | Creating a status course published. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) the user clicks in the <Stwość new> button located in the upper part of the page 5) the user clicks <title> and enters the title of the course 6) the user clicks in <westituj> and enters the subtitle of the course 7) The user clicks <summary> and enters the course summary 8) the user clicks in <pent> and complements the description of the course 9) The user clicks in the field <active from> and selects the date of the course activation 10) The user clicks in the field <Active to> and selects the date of the course of the course 11) The user clicks in the field of course> and fills 12) the user clicks in the field <hours to complete the course> and fills up 13) The user chooses a slider whether the course is to be public (colorful backlight) or private (gray filling) 14) The user clicks in <stort> and enters the course level 15) The user clicks in the <ex> field and selects the language language from the drop -down list 16) The user clicks in the <Status> field and selects the status [published] 17) The user clicks in the field <pario> and chooses the group 18) The user clicks in the field <author/teacher> and chooses the author/teacher 19) the user clicks in the <confession> button |  | The user creates a course that will be published for users - there is a window to create course modules or transition to the course page. | The user creates a course that will be published for users - there is a window to create course modules or transition to the course page. | Chrome 113.0.5672.93 | Admin | Monika Power | 15.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Attributes | Creating a working status course. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) the user clicks in the <Stwość new> button located in the upper part of the page 5) the user clicks <title> and enters the title of the course 6) the user clicks in <westituj> and enters the subtitle of the course 7) The user clicks <summary> and enters the course summary 8) the user clicks in <pent> and complements the description of the course 9) The user clicks in the field <active from> and selects the date of the course activation 10) The user clicks in the field <Active to> and selects the date of the course of the course 11) The user clicks in the field of course> and fills 12) the user clicks in the field <hours to complete the course> and fills up 13) The user chooses a slider whether the course is to be public (colorful backlight) or private (gray filling) 14) The user clicks in <stort> and enters the course level 15) The user clicks in the <ex> field and selects the language language from the drop -down list 16) The user clicks in the <STA Status> field and selects the [working] status 17) The user clicks in the field <pario> and chooses the group 18) The user clicks in the field <author/teacher> and chooses the author/teacher 19) the user clicks in the <confession> button |  | The user creates a course that will be working - there is a window to create course modules or transition to the course page. | The user creates a course that will be working - there is a window to create course modules or transition to the course page. | Chrome 113.0.5672.93 | Admin | Monika Power | 15.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Attributes | Creating a course with an archived status. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) the user clicks in the <Stwość new> button located in the upper part of the page 5) the user clicks <title> and enters the title of the course 6) the user clicks in <westituj> and enters the subtitle of the course 7) The user clicks <summary> and enters the course summary 8) the user clicks in <pent> and complements the description of the course 9) The user clicks in the field <active from> and selects the date of the course activation 10) The user clicks in the field <Active to> and selects the date of the course of the course 11) The user clicks in the field of course> and fills 12) the user clicks in the field <hours to complete the course> and fills up 13) The user chooses a slider whether the course is to be public (colorful backlight) or private (gray filling) 14) The user clicks in <stort> and enters the course level 15) The user clicks in the <ex> field and selects the language language from the drop -down list 16) The user clicks in the <STA Status> field and chooses the status [archived] 17) The user clicks in the field <pario> and chooses the group 18) The user clicks in the field <author/teacher> and chooses the author/teacher 19) the user clicks in the <confession> button |  | The user creates a course that will be archived - there is a window to create course modules or transition to the course page. | The user creates an archived status, he has the ability to create modules or transition to the course page | Chrome 113.0.5672.93 | Admin | Monika Power | 17.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Attributes | Creating a status course published inactive. | Scenario transition test. | "1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) the user clicks in the <Stwość new> button located in the upper part of the page 5) the user clicks <title> and enters the title of the course 6) the user clicks in <westituj> and enters the subtitle of the course 7) The user clicks <summary> and enters the course summary 8) the user clicks in <pent> and complements the description of the course 9) The user clicks in the field <active from> and selects the date of the course activation 10) The user clicks in the field <Active to> and selects the date of the course of the course 11) The user clicks in the field of course> and fills 12) the user clicks in the field <hours to complete the course> and fills up 13) The user chooses a slider whether the course is to be public (colorful backlight) or private (gray filling) 14) The user clicks in <stort> and enters the course level 15) The user clicks in the <ex> field and selects the language language from the drop -down list 16) The user clicks in the <Status> field and selects the status [published inactive] 17) The user clicks in the field <pario> and chooses the group 18) The user clicks in the field <author/teacher> and chooses the author/teacher 19) The user clicks in the <confirm> "button | https://escl24.atlassian.net/browse/wellms-134 | The user creates a course that will be published but inactive - there is a window to create course modules or transition to the course page. | The user creates a course with a status published inactive, he has the ability to create modules or transition to the course page | Chrome 113.0.5672.93 | Admin | Monika Power | 17.05.2023 | No translation of the status ["published_unactivated"] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Product - Attributes | Adding a price to the published course. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) the user clicks in the <Stwość new> button located in the upper part of the page 5) the user clicks <title> and enters the title of the course 6) the user clicks in <westituj> and enters the subtitle of the course 7) The user clicks <summary> and enters the course summary 8) the user clicks in <pent> and complements the description of the course 9) The user clicks in the field <active from> and selects the date of the course activation 10) The user clicks in the field <Active to> and selects the date of the course of the course 11) The user clicks in the field of course> and fills 12) the user clicks in the field <hours to complete the course> and fills up 13) The user chooses a slider whether the course is to be public (colorful backlight) or private (gray filling) 14) The user clicks in <stort> and enters the course level 15) The user clicks in the <ex> field and selects the language language from the drop -down list 16) The user clicks in the <Status> field and chooses the status of the course 17) The user clicks in the field <pario> and chooses the group 18) The user clicks in the field <author/teacher> and chooses the author/teacher 19) the user clicks in the <confession> button 20) The upper menu next to the "attributes" of the course is displayed. The user clicks next to "attributes" field <po. 21) The user clicks in the sliding button "for purchase" 22) The user adds a price in the "Price (in pennies)" field 23) The price automatically calculates to the default 23% rate 24) the user clicks in the <confession> button | https://escl24.atlassian.net/browse/wellms-140 | The user correctly adds the price to the course. | The user correctly adds the price to the course. | Chrome 113.0.5672.93 | Admin | Monika Power | 17.05.2023 | The price is incorrectly displayed in the list of courses |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Product - Attributes | Adding an old price to the published course. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) the user clicks in the <Stwość new> button located in the upper part of the page 5) the user clicks <title> and enters the title of the course 6) the user clicks in <westituj> and enters the subtitle of the course 7) The user clicks <summary> and enters the course summary 8) the user clicks in <pent> and complements the description of the course 9) The user clicks in the field <active from> and selects the date of the course activation 10) The user clicks in the field <Active to> and selects the date of the course of the course 11) The user clicks in the field of course> and fills 12) the user clicks in the field <hours to complete the course> and fills up 13) The user chooses a slider whether the course is to be public (colorful backlight) or private (gray filling) 14) The user clicks in <stort> and enters the course level 15) The user clicks in the <ex> field and selects the language language from the drop -down list 16) The user clicks in the <Status> field and chooses the status of the course 17) The user clicks in the field <pario> and chooses the group 18) The user clicks in the field <author/teacher> and chooses the author/teacher 19) the user clicks in the <confession> button 20) The upper menu next to the "attributes" of the course is displayed. The user clicks next to "attributes" field <po. 21) The user clicks in the sliding button "for purchase" 22) The user adds a price in the "Price (in pennies)" field 23) The price automatically calculates to the default 23% rate 24) The user adds the price in the "Old Price" field 25) the user clicks in the <confession> button |  | The user correctly adds an old outdated price to the course. | The user correctly adds an old outdated price to the course. | Chrome 113.0.5672.93 | Admin | Monika Power | 17.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Product - Attributes | Adding an extra fee to the price of the published course. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) the user clicks in the <Stwość new> button located in the upper part of the page 5) the user clicks <title> and enters the title of the course 6) the user clicks in <westituj> and enters the subtitle of the course 7) The user clicks <summary> and enters the course summary 8) the user clicks in <pent> and complements the description of the course 9) The user clicks in the field <active from> and selects the date of the course activation 10) The user clicks in the field <Active to> and selects the date of the course of the course 11) The user clicks in the field of course> and fills 12) the user clicks in the field <hours to complete the course> and fills up 13) The user chooses a slider whether the course is to be public (colorful backlight) or private (gray filling) 14) The user clicks in <stort> and enters the course level 15) The user clicks in the <ex> field and selects the language language from the drop -down list 16) The user clicks in the <Status> field and chooses the status of the course 17) The user clicks in the field <pario> and chooses the group 18) The user clicks in the field <author/teacher> and chooses the author/teacher 19) the user clicks in the <confession> button 20) The upper menu next to the "attributes" of the course is displayed. The user clicks next to "attributes" field <po. 21) The user clicks in the sliding button "for purchase" 22) The user adds a price in the "Price (in pennies)" field 23) The price automatically calculates to the default 23% rate 24) The user adds the price in the "Old Price" field 25) User, I add an additional fee to the shopping basket in the "Extra fee" field 26) The user clicks in the <confession> button |  | The user correctly adds an extra fee to the course to download it as an additional clearance. | The user correctly adds an extra fee to the course to download it as an additional payment | Chrome 113.0.5672.93 | Admin | Monika Power | 18.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Product - Attributes | Additional field and determining the suggested duration. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) the user clicks in the <Stwość new> button located in the upper part of the page 5) the user clicks <title> and enters the title of the course 6) the user clicks in <westituj> and enters the subtitle of the course 7) The user clicks <summary> and enters the course summary 8) the user clicks in <pent> and complements the description of the course 9) The user clicks in the field <active from> and selects the date of the course activation 10) The user clicks in the field <Active to> and selects the date of the course of the course 11) The user clicks in the field of course> and fills 12) the user clicks in the field <hours to complete the course> and fills up 13) The user chooses a slider whether the course is to be public (colorful backlight) or private (gray filling) 14) The user clicks in <stort> and enters the course level 15) The user clicks in the <ex> field and selects the language language from the drop -down list 16) The user clicks in the <Status> field and chooses the status of the course 17) The user clicks in the field <pario> and chooses the group 18) The user clicks in the field <author/teacher> and chooses the author/teacher 19) the user clicks in the <confession> button 20) The upper menu next to the "attributes" of the course is displayed. The user clicks next to "attributes" field <po. 21) The user clicks in the sliding button "for purchase" 22) The user adds a price in the "Price (in pennies)" field 23) The price automatically calculates to the default 23% rate 24) The user adds the price in the "Old Price" field 25) User, I add an additional fee to the shopping basket in the "Extra fee" field 26) The user enters any duration in the course product, in the field <Duration>. 27) The user clicks in the <confession> button |  | The user correctly adds a suggested duration to the purchasing product. | The user correctly adds a suggested duration to the purchasing product. | Chrome 113.0.5672.93 | Admin | Monika Power | 18.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Product - Attributes | Additional field and setting the limit for a single user. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) the user clicks in the <Stwość new> button located in the upper part of the page 5) the user clicks <title> and enters the title of the course 6) the user clicks in <westituj> and enters the subtitle of the course 7) The user clicks <summary> and enters the course summary 8) the user clicks in <pent> and complements the description of the course 9) The user clicks in the field <active from> and selects the date of the course activation 10) The user clicks in the field <Active to> and selects the date of the course of the course 11) The user clicks in the field of course> and fills 12) the user clicks in the field <hours to complete the course> and fills up 13) The user chooses a slider whether the course is to be public (colorful backlight) or private (gray filling) 14) The user clicks in <stort> and enters the course level 15) The user clicks in the <ex> field and selects the language language from the drop -down list 16) The user clicks in the <Status> field and chooses the status of the course 17) The user clicks in the field <pario> and chooses the group 18) The user clicks in the field <author/teacher> and chooses the author/teacher 19) the user clicks in the <confession> button 20) The upper menu next to the "attributes" of the course is displayed. The user clicks next to "attributes" field <po. 21) The user clicks in the sliding button "for purchase" 22) The user adds a price in the "Price (in pennies)" field 23) The price automatically calculates to the default 23% rate 24) The user adds the price in the "Old Price" field 25) User, I add an additional fee to the shopping basket in the "Extra fee" field 26) The user enters any duration in the course product, in the field <Duration>. 27) The user adds a limit of buying a course per user in the <limit per user limit> 28) The user clicks in the <confession> button |  | The user correctly adds a purchase limit for a single end user. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Product - Attributes | Additional field and setting the availability/number of courses to buy. | Scenario transition test. | 1) The user enters the admin page and logs in  2) the user clicks in <works> on the left side of the screen  3) the user clicks in the <Tr List> button  4) the user clicks in the <Stwość new> button located in the upper part of the page  5) the user clicks <title> and enters the title of the course  6) the user clicks in <westituj> and enters the subtitle of the course  7) The user clicks <summary> and enters the course summary  8) the user clicks in <pent> and complements the description of the course  9) The user clicks in the field <active from> and selects the date of the course activation  10) The user clicks in the field <Active to> and selects the date of the course of the course  11) The user clicks in the field of course> and fills  12) the user clicks in the field <hours to complete the course> and fills up  13) The user chooses a slider whether the course is to be public (colorful backlight) or private (gray filling)  14) The user clicks in <stort> and enters the course level  15) The user clicks in the <ex> field and selects the language language from the drop -down list  16) The user clicks in the <Status> field and chooses the status of the course  17) The user clicks in the field <pario> and chooses the group  18) The user clicks in the field <author/teacher> and chooses the author/teacher  19) the user clicks in the <confession> button  20) The upper menu next to the "attributes" of the course is displayed. The user clicks next to "attributes" field <po.  21) The user clicks in the sliding button "for purchase"  22) The user adds a price in the "Price (in pennies)" field  23) The price automatically calculates to the default 23% rate  24) The user adds the price in the "Old Price" field  25) User, I add an additional fee to the shopping basket in the "Extra fee" field  26) The user enters any duration in the course product, in the field <Duration>.  27) The user adds a limit of buying a course per user in the <limit per user limit>  28) The user adds a limit of the number of possible purchase of the <Limit General>  29) The user clicks in the <P confirm> button |  | The user correctly adds the main limit of Kusu purchase, specifying its upper number for purchase. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Product - Attributes | Additional field and adding a link informing to an external teaser. | Scenario transition test. | 1) The user enters the admin page and logs in  2) the user clicks in <works> on the left side of the screen  3) the user clicks in the <Tr List> button  4) the user clicks in the <Stwość new> button located in the upper part of the page  5) the user clicks <title> and enters the title of the course  6) the user clicks in <westituj> and enters the subtitle of the course  7) The user clicks <summary> and enters the course summary  8) the user clicks in <pent> and complements the description of the course  9) The user clicks in the field <active from> and selects the date of the course activation  10) The user clicks in the field <Active to> and selects the date of the course of the course  11) The user clicks in the field of course> and fills  12) the user clicks in the field <hours to complete the course> and fills up  13) The user chooses a slider whether the course is to be public (colorful backlight) or private (gray filling)  14) The user clicks in <stort> and enters the course level  15) The user clicks in the <ex> field and selects the language language from the drop -down list  16) The user clicks in the <Status> field and chooses the status of the course  17) The user clicks in the field <pario> and chooses the group  18) The user clicks in the field <author/teacher> and chooses the author/teacher  19) the user clicks in the <confession> button  20) The upper menu next to the "attributes" of the course is displayed. The user clicks next to "attributes" field <po.  21) The user clicks in the sliding button "for purchase"  22) The user adds a price in the "Price (in pennies)" field  23) The price automatically calculates to the default 23% rate  24) The user adds the price in the "Old Price" field  25) User, I add an additional fee to the shopping basket in the "Extra fee" field  26) The user enters any duration in the course product, in the field <Duration>.  27) The user adds a limit of buying a course per user in the <limit per user limit>  28) The user adds a limit of the number of possible purchase of the <Limit General>  29) The user adds an external link to place the course teaser in the <EASER URL> field  30) the user clicks in the <P confirm> button |  | The user correctly adds a teaser to the course. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Product - Attributes | Adding related products. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) the user clicks in the <Stwość new> button located in the upper part of the page 5) the user clicks <title> and enters the title of the course 6) the user clicks in <westituj> and enters the subtitle of the course 7) The user clicks <summary> and enters the course summary 8) the user clicks in <pent> and complements the description of the course 9) The user clicks in the field <active from> and selects the date of the course activation 10) The user clicks in the field <Active to> and selects the date of the course of the course 11) The user clicks in the field of course> and fills 12) the user clicks in the field <hours to complete the course> and fills up 13) The user chooses a slider whether the course is to be public (colorful backlight) or private (gray filling) 14) The user clicks in <stort> and enters the course level 15) The user clicks in the <ex> field and selects the language language from the drop -down list 16) The user clicks in the <Status> field and chooses the status of the course 17) The user clicks in the field <pario> and chooses the group 18) The user clicks in the field <author/teacher> and chooses the author/teacher 19) the user clicks in the <confession> button 20) The upper menu next to the "attributes" of the course is displayed. The user clicks next to "attributes" field <po. 21) The user clicks in the sliding button "for purchase" 22) The user adds a price in the "Price (in pennies)" field 23) The price automatically calculates to the default 23% rate 24) The user adds the price in the "Old Price" field 25) User, I add an additional fee to the shopping basket in the "Extra fee" field 26) The user enters any duration in the course product, in the field <Duration>. 27) The user adds a limit of buying a course per user in the <limit per user limit> 28) The user adds a limit of the number of possible purchase of the <Limit General> 29) The user adds an external link to place the course teaser in the <EASER URL> field 30) The user adds other courses he recommends in the <inated products> field 31) The user clicks in the <confirm> button |  | The user correctly adds related courses displayed as part of the commands. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Product - Attributes | Adding a description to related products. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <Tr List> button 4) the user clicks in the <Stwość new> button located in the upper part of the page 5) the user clicks <title> and enters the title of the course 6) the user clicks in <westituj> and enters the subtitle of the course 7) The user clicks <summary> and enters the course summary 8) the user clicks in <pent> and complements the description of the course 9) The user clicks in the field <active from> and selects the date of the course activation 10) The user clicks in the field <Active to> and selects the date of the course of the course 11) The user clicks in the field of course> and fills 12) the user clicks in the field <hours to complete the course> and fills up 13) The user chooses a slider whether the course is to be public (colorful backlight) or private (gray filling) 14) The user clicks in <stort> and enters the course level 15) The user clicks in the <ex> field and selects the language language from the drop -down list 16) The user clicks in the <Status> field and chooses the status of the course 17) The user clicks in the field <pario> and chooses the group 18) The user clicks in the field <author/teacher> and chooses the author/teacher 19) the user clicks in the <confession> button 20) The upper menu next to the "attributes" of the course is displayed. The user clicks next to "attributes" field <po. 21) The user clicks in the sliding button "for purchase" 22) The user adds a price in the "Price (in pennies)" field 23) The price automatically calculates to the default 23% rate 24) The user adds the price in the "Old Price" field 25) User, I add an additional fee to the shopping basket in the "Extra fee" field 26) The user enters any duration in the course product, in the field <Duration>. 27) The user adds a limit of buying a course per user in the <limit per user limit> 28) The user adds a limit of the number of possible purchase of the <Limit General> 29) The user adds an external link to place the course teaser in the <EASER URL> field 30) The user adds other courses he recommends in the <inated products> field 31) The user adds a description to related products in the <STRY> field 32) The user clicks in the <confession> button |  | The user correctly adds a description to related courses. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Product - Media for basket | Adding a photo to the basket of the published course. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt menu click next to "attributes" field <po. 3) the user of KLIK in the following menu Pole <Media to cart> 4) The user chooses <Browse files> If the photo is already in the platform files. If not the user click the <click here to add> then adds a photo from the resources of your disk 5) the user clicks in the <confession> button |  | The user correctly adds a shopping photo displayed in the shopping basket. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Product - Media for basket | Removing the photo for the basket of the published course. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt menu click next to "attributes" field <po. 3) the user of KLIK in the following menu Pole <Media to cart> 4) The user selects the red <Delete> button under a visible photo 5) the user clicks in the <confession> button |  | The user correctly removes the shopping photo displayed in the shopping basket. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Product - Categories and tags of the product | Giving the published category and tags to the product to the product. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt menu click next to "attributes" field <po. 3) the user clicks in the following menu Pole <Categories and tags of the product> 4) The user chooses the selection field of the already created categories that interest him and/or enters any tags in the text field 5) the user clicks in the <confession> button |  | The use is correctly added to the course of the course shopping product. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Product - Categories and tags of the product | Removal of the published category and tags course for the product. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt menu click next to "attributes" field <po. 3) the user clicks in the following menu Pole <Categories and tags of the product> 4) The User deals with the category I/or the button at the existing <x> tag. 5) the user clicks in the <confession> button |  | The use is correctly added to the course of the course shopping product. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - product - user joining | ? - to find out what this is the product of a separate list | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - product - user joining | ? - to find out what this is the product of a separate list | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - product - user joining | ? - to find out what this is the product of a separate list | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - product - saving the user without an account | ? - to find out what this is the product of a separate list | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - product - saving the user without an account | ? - to find out what this is the product of a separate list | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - product - saving the user without an account | ? - to find out what this is the product of a separate list | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - product - template | ? - to find out what this is the product of a separate list | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Media | Adding a cover of the cover to the published course. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole <edia> attributes" 3) The user selects <Browse files> If the photo is already in the platform files. If not the user click the <click here to add> then adds a photo from the resources of your disk 4) the user clicks in the <confession> button |  | The user correctly adds a photo of the course. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Media | Adding a video to the published course. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole <edia> attributes" 3) The user chooses video <Browse files> If the video is already in the platform files. If not the user click the <click here to add> then adds video from your disk resources 4) the user clicks in the <confession> button |  | The user correctly adds video displayed on the cover cover. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Media | Adding a poster to the published course. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole <edia> attributes" 3) The user chooses the poster <Browse files> If the poster is already in the platform files. If not the user click the <click here to add> then adds a poster from your disk resources 4) the user clicks in the <confession> button |  | The user correctly adds a cover poster. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Media | Removing the cover of the cover to the published course. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole <edia> attributes" 3) The user selects the red button <Delete> under a visible photo 4) the user clicks in the <confession> button |  | The user correctly removes the photo photo. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Media | Video removal to the published course. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole <edia> attributes" 3) The user selects the red button <Delete> under a visible video 4) the user clicks in the <confession> button |  | The user correctly removes video displayed on the cover cover. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Media | Removing the poster to the published course. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole <edia> attributes" 3) The user selects the red <Delete> button under a visible poster 4) the user clicks in the <confession> button |  | The user correctly removes the cover poster. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - categories and tags | Giving a published category and tags course. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt menu click next to "Attributes" field <categories and tags> 3) The user chooses the selection field of the already created categories that interest him and/or enters any tags in the text field 4) the user clicks in the <confession> button |  | The user correctly adds the category and tags to the course. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - categories and tags | Removing the published category and tags course. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt menu click next to "Attributes" field <categories and tags> 3) The User awards the category I/or button marked in the electoral field with the existing <x> tag 4) the user clicks in the <confession> button |  | The user correctly removes the category and tags to the course. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Creating a lesson in the course. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole" Pole> 3) User clicks in the lower left corner Blue button <+ Add new lessons> 4) Polez appears by adding the title. The user fills the field with any text as the name of leckja and a click blue button next to the <stwicie> text field. 5) The user clicks the blue button at the bottom of the screen. |  | The user correctly adds lesson to the course. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Adding duration to the lesson. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole" Pole> 3) User clicks in the lower left corner Blue button <+ Add new lessons> 4) Polez appears by adding the title. The user fills the field with any text as the name of leckja and a click blue button next to the text field <Create> 5) The user clicks in the created lesson name and in the right side of the editor adds a suggested duration of the lesson. 6) The user clicks the blue button at the bottom of the screen. |  | The user correctly adds the suggested duration of the lesson. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Creating a topic in the lesson. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole" Pole> 3) User clicks in the lower left corner Blue button <+ Add new lessons> 4) Polez appears by adding the title. The user fills the field with any text as the name of leckja and a click blue button next to the text field <Create> 5) The user directs the mouse cursor to an existing lesson. After hovering, the cursor appears with the blue <+> button with the developed menu of topics to choose from. 6) User clicks any field in the drop -down menu to add a topic to the lesson. 7) The user fills all required fields to create a selected topic 8) The user clicks the blue button at the bottom of the screen |  | The user correctly adds a topic to an existing lesson. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Creating a topic in a lesson with Richtext. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole" Pole> 3) User clicks in the lower left corner Blue button <+ Add new lessons> 4) Polez appears by adding the title. The user fills the field with any text as the name of leckja and a click blue button next to the text field <Create> 5) The user directs the mouse cursor to an existing lesson. After hovering, the cursor appears with the blue <+> button with the developed menu of topics to choose from. 6) User clicks on the icon of sheets of paper <richtext> 7) The user fills the required title on the right side of the editor in the <sta> field 8) The use adds any text in the central part of the editor. 9) The user clicks the blue button <Save> at the bottom of the screen |  | The user correctly adds Richtekst. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Creating a topic in a lesson from Ombed. | Scenario transition test. | 1) The user edits the course  2) User in the upper belt Menu Click next to "Pole" Pole>  3) User clicks in the lower left corner Blue button <+ Add new lessons>  4) Polez appears by adding the title. The user fills the field with any text as the name of leckja and a click blue button next to the text field <Create>  5) The user directs the mouse cursor to an existing lesson. After hovering, the cursor appears with the blue <+> button with the developed menu of topics to choose from.  6) the user clicks on the <oembed> player icon  7) User paste the link from YouTuba into an empty field and click the <EPPREEP> button  8) the generated player from the pasted link is displayed  9) The user clicks the blue button <Save> at the bottom of the screen |  | The user correctly adds a link from YouTube in Ombed. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Creating a topic in a lesson in audio. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole" Pole> 3) User clicks in the lower left corner Blue button <+ Add new lessons> 4) Polez appears by adding the title. The user fills the field with any text as the name of leckja and a click blue button next to the text field <Create> 5) The user directs the mouse cursor to an existing lesson. After hovering, the cursor appears with the blue <+> button with the developed menu of topics to choose from. 6) User clicks on the <audio> microphone icon 7) The user chooses <Browse files> If the audio is already in the platform files. If not the user click the <click here to add> then adds audio from your disk resources 8) The user clicks the blue button at the bottom of the screen |  | The user correctly adds audio. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Creating a topic in a video lesson. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole" Pole> 3) User clicks in the lower left corner Blue button <+ Add new lessons> 4) Polez appears by adding the title. The user fills the field with any text as the name of leckja and a click blue button next to the text field <Create> 5) The user directs the mouse cursor to an existing lesson. After hovering, the cursor appears with the blue <+> button with the developed menu of topics to choose from. 6) User clicks on the <Video> camera icon 7) The user chooses <Browse files> If the video is already in the platform files. If not the user click the <click here to add> then adds video from your disk resources 8) The user clicks the blue button at the bottom of the screen |  | The user correctly adds video. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Creating a topic in the lesson with H5P. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole" Pole> 3) User clicks in the lower left corner Blue button <+ Add new lessons> 4) Polez appears by adding the title. The user fills the field with any text as the name of leckja and a click blue button next to the text field <Create> 5) The user directs the mouse cursor to an existing lesson. After hovering, the cursor appears with the blue <+> button with the developed menu of topics to choose from. 6) User clicks in a square icon with two arrows staggering around <h5p> 7) The H5P exercise editor is displayed, the user chooses any template and edits it 8) User clicks the blue button <Lake data> 9) The user clicks the blue button <Save> at the bottom of the screen |  | The user correctly adds H5P interactive exercise. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Creating a topic in a lesson with Image. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole" Pole> 3) User clicks in the lower left corner Blue button <+ Add new lessons> 4) Polez appears by adding the title. The user fills the field with any text as the name of leckja and a click blue button next to the text field <Create> 5) The user directs the mouse cursor to an existing lesson. After hovering, the cursor appears with the blue <+> button with the developed menu of topics to choose from. 6) The user clicks in the <mage> photo icon 7) The user chooses <Browse files> If the photo is already in the platform files. If not the user click the <click here to add> then adds a photo from the resources of your disk 8) The user clicks the blue button at the bottom of the screen |  | The user correctly adds a photo. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Creating a topic in a lesson with pdf. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole" Pole> 3) User clicks in the lower left corner Blue button <+ Add new lessons> 4) Polez appears by adding the title. The user fills the field with any text as the name of leckja and a click blue button next to the text field <Create> 5) The user directs the mouse cursor to an existing lesson. After hovering, the cursor appears with the blue <+> button with the developed menu of topics to choose from. 6) User clicks in the pdf icon <pdf> 7) The user chooses <Browse files> If PDF is already in the platform files. If not the user click the <click here to add> then adds pdf from your disk resources 8) The user clicks the blue button at the bottom of the screen |  | The user correctly adds PDF. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Creating a topic in the lesson with SCORM. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole" Pole> 3) User clicks in the lower left corner Blue button <+ Add new lessons> 4) Polez appears by adding the title. The user fills the field with any text as the name of leckja and a click blue button next to the text field <Create> 5) The user directs the mouse cursor to an existing lesson. After hovering, the cursor appears with the blue <+> button with the developed menu of topics to choose from. 6) The user clicks on the <storm> rectangular icon 7) The user chooses a previously placed SCORM multimedia package in the Platform library 8) The user clicks the blue button at the bottom of the screen |  | The user correctly adds SCORM. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Creating a topic in a lesson with the task of users. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Creating a topic in a lesson with a quiz. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Removal of lessons in the course. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole" Pole> 3) the user clicks in any existing lessons 4) The user clicks the red button <Delete> in the central for the screen 5) The message is displayed "Do you really want to delete this record?" User clicks the blue button <yes> 6) The lesson with all the topics assigned to it is removed |  | The user correctly removes the lesson from the course. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Removal of the topic in the lesson. | Scenario transition test. | 1) The user edits the course 2) User in the upper belt Menu Click next to "Pole" Pole> 3) the user clicks on any existing course of the course 4) The user clicks the red button <Delete> in the central for the screen 5) The message is displayed "Do you really want to delete this record?" User clicks the blue button <yes> 6) The topic is permanently removed from the platform |  | The user correctly removes the topic from the lesson. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Adding the duration to this. | Scenario transition test. |  |  | The user correctly adds suggested time to the topic. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Adding a description Introduction from open the editor to any topic. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Adding a description Description from open editor to the quiz. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Adding a description of the summary from Open the editor to any topic. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Adding an attachment to any topic. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Setting a lesson on active status. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Setting a lesson on not active status. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Setting any active topic. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Setting any topic not active. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Adding the status of previewing options for any topic. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Only the status of previewing options for any topic. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Adding the status of the possibility to omit any topic. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Only the status of the possibility of omitting to any topic. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Program | Cloning the theme. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - SCORM | Add scorm instead of the lesson program. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - SCORM | SCORM Removal. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Access | Giving the user access to the course. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Access | Receiving the user's access to the user. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Access | Giving a group of users access to the course. | Scenario transition test. |  |  | The user correctly gives access to single users to the final users, |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Access | Receiving a group of users access to the course. | Scenario transition test. |  |  | The user correctly gives access to the course of a group of end users, |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Certificates | Adding a certificate to the course | Scenario transition test. |  |  | The user correctly adds an existing certificate to the course. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Certificates | Delete the certificate from the course | Scenario transition test. |  |  | The user correctly removes the certificate added to the course. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - surveys | Adding a survey to the course | Scenario transition test. |  |  | The user correctly adds an existing survey to the course. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - surveys | Removing the survey from the course | Scenario transition test. |  |  | The user correctly deletes the survey from the course. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Statistics | Displaying course statistics | Scenario transition test. |  |  | The user correctly displays the course statistics. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Statistics | Displaying time spent by users in single Kurus screens | Scenario transition test. |  |  | The user correctly displays the time of time spent by a specific user with access to the course, broken down while displaying a single topic in the course. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Statistics |  | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - saving the user without an account | Saving the user without an account to Kurus | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - saving the user without an account | Deleting the user without an account from Kurus | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Users' tasks |  | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Users' tasks |  | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Users' tasks |  | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Users' tasks |  | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Users' tasks |  | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - H5P | Adding a new H5P. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <h5p> button 4) the user clicks the <Ehound> button> |  | The user correctly creates a new H5P exercise. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - H5P | Using H5P preview. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <h5p> button 4) User click the preview button located next to the basket icon 5) The user has the option of previously created H5P |  | The user properly looks at the H5P exercise. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - H5P | H5P removal. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <h5p> button 4) the user clicks in the bin icon <lepuj> 5) The user displays the message "Do you really want to delete this record?" 6) the user clicks in the <ACHA> button |  | The user correctly removes the H5P exercise that is not connected to the course. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - H5P | H5P export. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <h5p> button 4) the user clicks in the export icon <Export> 5) The user imports selected H5P on his device |  | The user correctly exports H5P. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - H5P | Import H5P. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <h5p> button 4) the user clicks the <Ehound> button> 5) the user clicks <add> 6) User click <Add file> and adds a file with the .zip extension 7) User clicks in the <Sid Data> button |  | The user correctly imports H5P. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - H5P | Edition of the existing H5P. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <h5p> button 4) the user clicks the <edit> button 5) User after editing clicks in the <Laid data> button which is located at the bottom of the page |  | The user correctly edits H5P. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Scormy | Adding a new Scorta. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <stormy> on the left side of the screen 3) The user clicks in the <click here to add> under the inscription Nowy SCORM 4) The user selects the file from his device |  | The user correctly imports the new SCORM. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Scormy | Using Scorma preview. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <stormy> on the left side of the screen 3) The user clicks in the blue button of the selected Scorta under the name "Shared facilities". |  | The user correctly goes to Scorm's review. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Scormy | Removal of Scorm. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <stormy> on the left side of the screen 3) The user clicks in the red button of the selected Scorta on the right side of the screen. 4) A message is displayed confirming the performance of a given SCORM removal "Do you really want to delete this record?" After clicking the blue button YES. SCORM is removed from the platform. |  | The user correctly removes Scorma. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Categories | Creating a new category. | Scenario transition test. | 1) The user opens the administrative panel in the menu on the left in the Courses tab and selects categories in navigation. 2) displays the elements in the categories module. 3) The user clicks the <+ new> button. 4) displays the field to create a new category. 5) The user clicks in the <lane> field and enters the category name chosen by Siewia. 6) The user clicks in the <active?> Switch when the switch becomes the blue category will be active. 7) The user clicks <approx. "The message" Operation Successful "is displayed. 8) A newly created category appears on the list of the category module. | https://escl24.atlassian.net/browse/wellms-96 | After supplementing the <Sida> field and approval of categories activation in the "Create a new category" form, the newly created category is created correctly. | Creation of a new category has been properly broken. | Googlechrome/PC/Laptop | Admin | Artur Kobos | 10.05.2023 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Categories | Edition of the existing category. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <terepie> on the left side of the screen 3) The user chooses a course from the displayed list and clicks into the <edition> pen icon |  | The user is transferred to the screen of the previously selected category. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Categories | Removal of the existing category. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <terepie> on the left side of the screen 3) The user selects the course from the displayed list and clicks into the bin icon <lepuj> 4) The message is displayed "Do you really want to delete this record?" - the user clicks the <AY> button |  | The user removes the selected category. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Categories | Adding a photo of an icon to an existing category. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <terepie> on the left side of the screen 3) The user chooses a course from the displayed list and clicks into the <edition> pen icon 4) The user adds an icon from his device by clicking <Browse files> and selecting the .jpg/PNG image 5) the user clicks the <OK> button |  | The user adds a category icon. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Categories | Removing a photo of the icon to the existing category. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <terepie> on the left side of the screen 3) The user chooses a course from the displayed list and clicks into the <edition> pen icon 4) the user clicks the <Delete> button |  | The user removes the icon. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Categories | Selecting the parent category. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <terepie> on the left side of the screen 3) The user chooses a course from the displayed list and clicks into the <edition> pen icon 4) The user under the inscription "Power category" chooses the category. |  | The user sets the superior category. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Categories | Removal of the parent category. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <terepie> on the left side of the screen 3) The user clicks in the red button of the selected category on the right side of the screen. 4) In order to remove the parent category, all subordinate categories must first be unhooked or removed.  5) A message is displayed confirming the performance of a given operation of the category "Do you really want to delete this record?" After clicking the blue button YES. Kaategoria is removed from the platform. |  | The user removes the superior category. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - webinars | Creating a new webinar. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <ebinary> button 4) the user clicks in the <+ new> button 5) the user clicks <name> and enters the title of webinar 6) The user clicks on <duration> and enters the availability time of the webinar 7) The user clicks <status> and selects "published" from the drop -down list 8) The user clicks in the field <active from> and selects the date of activation of the webinar 9) The user clicks in the field <Active to> and selects the date of deactivation of the webinar 10) The user clicks in the <trainer> field and chooses the author/teacher 11) The user clicks in the <short description> and fills the short description of the webinar 12) The user clicks in <mor> and enters the webinar program 13) The user clicks in the <Etertstone> and fills the webinar description 14) The user clicks in the <confession> button |  | The user correctly adds a new webinar. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - webinars | Edition of the existing webinar. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <ebinary> button 4) The user chooses the webinar from the displayed list and clicks in the blue pen icon <edition> 5) The webinar attribute editor is displayed and the message "This record is already underway, if you want to edit, click confirm. You edit at your own risk" 6) User clicks the blue button <confirm> messenger to edit webinar elements 7) The warning message "This course is already underway! Do you really want to edit it?" informing about the editing of elements already visible to horse users. 8) The user clicks the blue <OK> button and can edit the webinar. |  | The user properly edits the existing webinar. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - webinars | Removal of the existing webinar. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <ebinary> button 4) The user selects the webinar from the displayed list and clicks into the red basket icon <lete> 5) The message is displayed "Do you really want to delete this record?" 6) The user clicks the blue button, the webinar is removed and disappears from the list. |  | The user correctly removes the existing webinar. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - webinars | Adding a product price to the webinar. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) the user clicks in the <ebinary> button 4) the user clicks in the <+ new> button 5) the user clicks <name> and enters the title of webinar 6) The user clicks on <duration> and enters the availability time of the webinar 7) The user clicks <status> and selects "Published" from the drop -down list 8) The user clicks in the field <active from> and selects the date of activation of the webinar 9) The user clicks in the field <Active to> and selects the date of deactivation of the webinar 10) The user clicks in the <trainer> field and chooses the author/teacher 11) The user clicks in the <short description> and fills the short description of the webinar 12) The user clicks in <mor> and enters the webinar program 13) The user clicks in the <Etertstone> and fills the webinar description 14) The user clicks in the <confession> button 15) The user click next to "attributes" field <po. 16) User clicks in a sliding button "for purchase" 17) The user adds the price in the "Price (in pennies)" field 18) The price automatically calculates to the default 23% rate 19) the user clicks in the <confession> button |  | The user correctly sets the webinar price. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - webinars | Adding a photo to the webinar. | Scenario transition test. | 1) The user edits the webinar 2) User in the upper belt Menu Click next to "Pole <edia> attributes" 3) The user selects <Browse files> If the photo is already in the platform files. If not the user click the <click here to add> then adds a photo from the resources of your disk 4) the user clicks in the <confession> button |  | The user correctly sets the photo of the webinar cover. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - webinars | Adding tags to the webinar. | Scenario transition test. | 1) The user edits the webinar 2) User in the upper belt Menu Click next to "Pole" Pole " 3) User Wypapło Wytopole and enters any names as part of giving tags to the webinar 4) the user clicks in the <confession> button |  | The user correctly adds tags for webinar. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - webinars | Saving the user without a webinar account | Scenario transition test. |  |  | The user correctly adds access to users without a webinar account. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - a request to access the course |  | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - a request to access the course |  | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - a request to access the course |  | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Quiz reports |  | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Quiz reports |  | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Quiz reports |  | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sale |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Users |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Analytics |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Filtering and sorting |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list | Filtering of courses. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) The user chooses <lta> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list | Sorting courses. | Scenario transition test. | 1) The user enters the admin page and logs in 2) the user clicks in <works> on the left side of the screen 3) The user selects the <Tr List> button 4) the user clicks in [ID] and sorts the list. 5) the user clicks in [title] and sorts the list. 6) the user clicks in [status] and sorts the list of growing 7) the user clicks in [duration] and sorts the list of growing | The user has the ability to sort courses after ID, title, status and duration by clicking on selected options. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - surveys | Sorting courses. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - saving the user without an account | Filtering of courses. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - saving the user without an account | Sorting courses. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Users' tasks | Filtering of courses. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - List - Users' tasks | Sorting courses. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - H5P | H5P filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - H5P | H5P sorting. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Scormy | Scorma filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Scormy | Sorting Scorma. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Categories | Filtering categories. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Categories | Category sorting. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - webinars | Webinar filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - webinars | Webinar sorting. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Quiz reports | Filtering Quiz reports. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Quiz reports | Sorting Quiz reports. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sale - Orders | Filtering of orders. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sale - Orders | Sorting orders. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sale - Payments | Payment filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sale - Payments | Sorting payments. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sale - Vouchers | Vouchers filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sale - Vouchers | Sorting vouchers. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sale - Products | Product filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sale - Products | Sorting products. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Users - List | Users' filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Users - List | Sorting users. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Users - roles | Roles filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Users - roles | Sorting roles. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Users - groups | Group filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Users - groups | Sorting groups. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Analytic - notifications | Filtering notifications. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Analytic - notifications | Sorting notifications. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Analytic - Logs | Filtering logs. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Analytic - Logs | Sorting logs. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - files | File filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - Options | Option filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - templates | Filtering Email templates. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - templates | Sorting Email templates. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - templates | Filtering PDF templates. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - templates | Sorting pdf templates. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - templates | SMS filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - templates | Sorting SMS templates. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - translations | Translation filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - translations | Sorting translations. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - Translation panel | Filtering translation panel. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - Translation panel | Sorting translation panel. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - consultations | Consultation filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - consultations | Sorting consultations. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - requests for consultations | Filtering a request for consultation. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - requests for consultations | Sorting a request for consultation. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - stationary events | Filtering stationary events. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - stationary events | Sorting stationary events. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - surveys | Survey filtering. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - surveys | Sorting surveys. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - surveys - Ankiera edition - questions | Filtering survey questions. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - surveys - Ankiera edition - questions | Sorting the question of the survey. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - surveys - Ankiera edition - Answers | Filtering the survey's response. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - surveys - Ankiera edition - Answers | Sorting the survey's response. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - pages | Filtering pages. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - pages | Sorting pages. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - tasks | Filtering of tasks. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - tasks | Sorting tasks. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Pagination |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list | List of list. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - surveys | Pagination of surveys in the course. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - list - saving the user without an account | User pagination without an account. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - H5P | H5p pagination. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Scormy | SCORM pagination. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Categories | Category Pagination. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - webinars | Webinars' pagination. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Courses - Quiz reports | Pagination of quiz reports. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sale - Payments | Payment pagination. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sale - Vouchers | Pagination of vouchers. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sale - Products | Pagination of products. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Users - List | Users' pagination. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Users - roles | Pagination of roles. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Users - groups | Pagination of groups. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Analytic - notifications | Pagination of notification. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Analytic - Logs | Pagination of logs. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - Options | Pagination of options. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - templates | Pagination of templates. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - translations | Translation pagination. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Configuration - Translation panel | Translation panel pagination. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - consultations | Pagination of consultation. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - requests for consultations | Pagination of a request for consultation. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - surveys | Pagination of the survey. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - surveys - Ankiera edition - questions | Pagination of question for the survey. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - surveys - Ankiera edition - Answers | Pagination of answers to the survey. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - pages | Page pagination. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Other activities - tasks | Pagination of the task. | Scenario transition test. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |