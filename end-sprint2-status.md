# Project Status Update

_remove any comments in this markdown file that are italicized._

### End of Sprint 2
### Date:  10/30/2024

## Major Project Feature Summary:

**Major Project Feature % completed to date**

** Update this below for end of sprint 2 ** 

| Feature | Status | Completion Percentage |
| -- | -- | -- |
| User Account Creation, Login / Signup | :green_circle: | 100% |
| Integration of Authentication with App | :green_circle: | 100% |
| Image Upload, Processing, & Storage | :green_circle: | 100% |
| Digital Wardrobe Rendering / Browse Inventory | :yellow_circle: | 40% |
| Basic Outfit Shuffle | :yellow_circle: | 20% |
| Smart Outfit Shuffle | :yellow_circle: | 10% |
| Outfit Store & Browse in Wardrobe | :yellow_circle: | 15% |
| Style Boards | :yellow_circle: | 15% |
| Getting the Weather Module | :red_circle: | 0% |
| AI Weather Suggestions | :red_circle: | 0% |
| Outfit Scheduling | :red_circle: | 0% |
| Cloud Hosting | :red_circle: | 0% |
| CI/CD implementation with Github Actions | :red_circle: | 0% |
| |  |  |
| Performance Testing | :red_circle: | 0% |
| Usability Testing | :red_circle: | 0% |
| Reliability Testing | :red_circle: | 0% |
| Security Testing | :red_circle: | 0% |

## Current Project Status: AMBER

We had some trouble getting the user session state established due to some errors integrating Firebase with React Native Expo app. This blocker prevented us from working on some dependent tasks. We overcame the blockers and got back to work, fast-tracking some of the dependent tasks. We have one task (develop basic outfit shuffle) that we are still working on from this sprint which we will complete in the beginning of Sprint 3. Aside from this, we will be completely on track. 

## Team Goals for the upcoming week:  

We have already resolved the issue with user session state, now we want to complete the remaining task from Sprint 2, then begin with the Sprint 3 tasks. In the first week of Sprint 3, we will start with establishing the ability for users to store outfits, then create style boards from there and move into the other tasks including setting up Github Actions, setting up the cloud hosting for the app, and integrating a Weather API. 

## Individual Team Member Status:
_For each team member, describe what work was done in the past week, how it contributed to which feature, and what is that team member's planned activities for the upcoming week_

* **Amanda**: Developed the frontend for user image upload for adding a new item & implemented Cloudinary API to generate URLs for user-uploaded images to be stored in the database. Configured Firestore database. Completed the image processing and storage feature, storage image URLs and their associated details into the firestore database for the specific user. Added additional frontend UI features (including linking create new outfit button functionalities, implementing the current date on the schedule tab, adding buttons for future filtering on the wardrobe inventory state, and developing search bars for future searching on all 3 states of wardrobe tab) during time waiting to work on dependent tasks. 
  * **This coming week:** Work on wrapping up the Sprint 2 fallover dependent task, then move into establishing the ability to save shuffled outfits to the user's wardrobe (storing in Firestore database), moving toward creating style boards from there. 

* **Siddharth**: I worked on integrating firebase authentication for our previous sprint's signup and login functionality. Additionally, I worked on creating user session states across app sessions, allowing users to remain logged onto the app even when closing it completely by creating a reusable global user session state to access user information simplifying user session state management throughout the app. Also worked on improving the user signup and login with improved validation checks to prevent incomplete submissions and some other bugs along with working on some UI improvements to the application. 
  * **This coming week:** 

* **Karthik**: Worked with Harsha on backend API functionality, collaborated with Meghana and Harsha on Firebase implementation for authentication and migrating from Spring Security. Contributed to user authentication and backend support for outfit shuffle functionality.
  * **This coming week:** Focus primarily on enhancing backend support for digital wardrobe features and completing Firebase authentication integration.

* **Meghana**: Worked with Harsha and Karthik on firebase connection and integration on the backend. Worked with Siddharth on user session data in firebase.  
  * **This coming week:** 

* **Harsha**: Collaborated with Karthik on backend API connections and transitioning authentication from Spring Security to Firebase, including setup for user account creation and improved backend integration.
  * **This coming week:**  Continue building out backend support for digital wardrobe features and finalize Firebase integration.


## Team activities:

_Description of activities in past week and who was involved.  List meetings and their purpose and who attended_

* Working session on the Firebase backend 10/22/2024, Amanda, Siddharth, & Meghana
* Session on implementing firebase & replacing spring security 10/23/2024, Harsha, Meghana & Karthik
* Collaborating on user session & image processing 10/27/2024, Amanda & Siddharth
* Collaboration on backend integration 10/29/2024, Karthik, Harsha & Meghana

## Team Project Decisions:

_Include any decisions that were made which change the project vision, scope, requirements or architecture.  Also include rationale for decision_

* Increased scope to include usability testing of the front-end GUI.  We realized that this was crucial to make sure that ...

## Other Comments:
I faced a surprising amount of trouble integrating the user session state across the application when using expo. Due to vendor bugs, typescript was unable to recognize session persistence properly, which apparently stemmed from missing, bugged, or incomplete definitions within the firebase module when used in expo. 