# Project Status Update

_remove any comments in this markdown file that are italicized._

### End of Sprint 3
### Date:  11/13/2024
## Major Project Feature Summary:

**Major Project Feature % completed to date**

_***Be sure to update the table below with everyone's progress up to end of sprint 3_

| Feature | Status | Completion Percentage |
| -- | -- | -- |
| User Account Creation, Login / Signup | :green_circle: | 100% |
| Integration of Authentication with App | :green_circle: | 100% |
| Image Upload, Processing, & Storage | :green_circle: | 100% |
| Digital Wardrobe Rendering / Browse Inventory | :green_circle: | 100% |
| Basic Outfit Shuffle | :green_circle: | 100% |
| Smart Outfit Shuffle | :yellow_circle: | 10% |
| Outfit Store & Browse in Wardrobe | :green_circle: | 100% |
| Style Boards | :yellow_circle: | 90% |
| Getting the Weather Module | :yellow_circle: | 75% |
| AI Weather Suggestions | :red_circle: | 0% |
| Outfit Scheduling | :yellow_circle: | 20% |
| Cloud Hosting | :yellow_circle: | 50% |
| CI/CD implementation with Github Actions | :yellow_circle: | 75% |
| |  |  |
| Performance Testing | :red_circle: | 0% |
| Usability Testing | :yellow_circle: | 15% |
| Reliability Testing | :red_circle: | 0% |
| Security Testing | :red_circle: | 0% |

## Current Project Status: GREEN

We have completed all of the tasks designated for Sprint 3, with the exception of some additional work needed to polish up the Github Actions task as well as the cloud hosting task. We are evaluating the project status as GREEN despite that these two tasks need slight polishing to complete because we are very confident that they will be complete early into Sprint 4, and will not interfere with the development of the remaining tasks for the project which are planned for Sprint 4. 


## Team Goals for the upcoming week: 
_describe the major goals that the team will focus on for the next week_

We want to resolve the technical issue with the deployment tool.  Other than that our 
main goal is to finish the get the time feature.  

FROM LAST WEEK's MID-SPrint 3 ::: Over the next week, our major goals include completing the storage of outfits into the firestore database and fetching of them into the development of user style boards. We also plan to complete the setup of Github Actions for CI/CD as well as the setup for our cloud hosting platform. 


## Individual Team Member Status:

* **Amanda**: Completed the outfit storage to the database task, including fetching the outfits and populating the "Outfits" view of the Wardrobe tab. Completed the Style Board feature including creation of new style
boards, customization, storing to DB, and fetch/populating the “Style Boards” tab on the wardrobe screen. Implemented the calendar feature on the Schedule tab, allowing users to see the current month and scroll forward/backward to view other months. 
  * **This coming week:** This week, I will implement the outfit scheduling feature where users can pin outfits to specific dates on their calendar. I will also conduct code refactoring, add enhancements and additional functionality to the UI (including function to filtering buttons, search bars, etc.), and begin working on the Smart AI shuffle feature. 

* **Siddharth**: Completed openweathermap API integration with our application to display real-time weather information based on the user's location. Our application now uses the latitude and the longitude from the device's location service and displays weather information alongside the user's city. 
  * **This coming week:** Will finish integrating smart ai-assistant that gives suggestions to users based on current weather information. Currently working on it now moreover, resolving some bugs related to openweathermap, particularly with fetching real-time weather information as the free tier only allows 60 api calls per minute. Additionally, will work on integrating the smart calendar feature for our application alongside improving the UX/UI module of our application, conducting testing, and finishing up the rest of the assigned user stories. 

* **Karthik**: Along with Harsha, worked on deploying our application on Expo EAS. This included configuring the necessary environment settings and ensuring smooth integration with our existing Firebase setup.
  * **This coming week:** Will focus on refining backend features and assist with bug fixes, performance testing, and reliability testing.

* **Meghana**: 
  * **This coming week:** 

* **Harsha**: Collaborated with Karthik on the deployment process, successfully hosting the application on Expo EAS. He also contributed to resolving some connectivity issues that arose during the integration with Firebase.
  * **This coming week:** Will work on resolving any deployment issues that arise, as well as focus on bug fixes, performance testing, and reliability testing to ensure the app’s stability.


## Team activities:

_Description of activities in past week and who was involved.  List meetings and their purpose and who attended_

* Pair programming on cloud hosting 11/11, Karthik & Harsha
* Full team working session, including discussion and planning for remainder of Sprint 3 11/12, All


## Team Project Decisions:

_Include any decisions that were made which change the project vision, scope, requirements or architecture.  Also include rationale for decision_

* Decided to choose Expo's EAS (Expo Application Services) in collaboration with Firebase App Distribution for the cloud hosting tools for our React Native Expo mobile application. The tech stack wiki page has been updated as well to reflect this decision. 


## Other Comments:
No other comments
