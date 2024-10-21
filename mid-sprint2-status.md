# Project Status Update

_remove any comments in this markdown file that are italicized._

### Mid of Sprint 2
### Date:  10/23/2024
## Major Project Feature Summary:

**Major Project Feature % completed to date**

Update this table according to mid sprint 2

| Feature | Status | Completion Percentage |
| -- | -- | -- |
| User Account Creation, Login / Signup | :yellow_circle: | 50% |
| Integration of Authentication with App | :yellow_circle: | 20% |
| Image Upload, Processing, & Storage | :yellow_circle: | 5% |
| Digital Wardrobe Rendering / Browse Inventory | :yellow_circle: | 10% |
| Basic Outfit Shuffle | :yellow_circle: | 5% |
| Smart Outfit Shuffle | :yellow_circle: | 5% |
| Outfit Store & Browse in Wardrobe | :yellow_circle: | 10% |
| Style Boards | :yellow_circle: | 10% |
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
_give a high level assessment of the status of the project.  Assess the project as either GREEN: all is going as planned, AMBER: there are some concerns with the progress, or technical challenges, or RED: we feel that the project is in trouble.   Describe why you assessed the project the way you did._

Having trouble getting the time module to work.  The API we were depending on is 
not working as expected.   If we can solve that then weâ€™ll be back on track

## Team Goals for the upcoming week: 
_describe the major goals that the team will focus on for the next week_

We want to resolve the technical issue with the deployment tool.  Other than that our 
main goal is to finish the get the time feature.  

## Individual Team Member Status:
_For each team member, describe what work was done in the past week, how it contributed to which feature, and what is that team member's planned activities for the upcoming week_

* **Frank**: Worked on Building out the automated test pipeline, contributing to the CI/CD feature.  Becoming more familiar with some of the devops tooling. 
     **This coming week:** compete the testing pipeline 

* **Chai**: Worked on setting up the performance testing tool framework, contributing to the performance testing feature.  Learned how to install this tool on a server in AWS.
     **This coming week:** be able to run one full performance test


## Team activities:

_Description of activities in past week and who was involved.  List meetings and their purpose and who attended_

* Working group meeting 2/14/2022 All, except Chai
* Pair programming on the reporting dashboard API 2/12, 2/13 Frank & Chai

## Team Project Decisions:

_Include any decisions that were made which change the project vision, scope, requirements or architecture.  Also include rationale for decision_

* Increased scope to include usability testing of the front-end GUI.  We realized that this was crucial to make sure that ...

* Eliminated Docker containerization from project plans. After evaluation of End-of-Sprint-1 feedback as well as additional research on the matter, we came to the conclusion that we do not necessarily need Docker to containerize our app for the purpose of this project. Since we are planning to only run the app on a few devices and access a shared database, we can take another approach than Docker. Instead, we plan to focus on our cloud database. Rather than containerizing everything, we plan to connect all of our devices to a cloud Firebase database. This way, our application running on different devices can access the same database over the internet without the need for a containerized environment. 

## Other Comments:
_this is anything else to be raised for attention_
No other comments