# Project Overview
What2Wear is a mobile application designed to help users manage their clothing inventory and style themselves. What2Wear enables users to create a digital inventory of their physical closet by uploading images of their clothing and accessories to be stored in their personal _digital wardrobe_. What2Wear seeks to aid users in their decision-making process when choosing 'what 2 wear' through its outfit shuffle feature, allowing users to mix and match their clothing inventory to create new outfits. What2Wear also comes with an artificially intelligent smart shuffle that suggests matching outfits for users from their own digital wardrobe, providing a personal stylist on the go! Not only does All of the outfits that a user creates can be saved in their custom _style boards_, where they can store styles they've designed or matched with smart shuffle to view and wear again whenever they want! What2Wear will also give users outfit recommendations based on the environmental factors in their local area, allowing users to get advice on how to dress for the daily weather. 

### Project vision
Our vision for What2Wear is that it changes the way users think about fashion. Instead of being a time-consuming and frustrating task, choosing an outfit becomes fun, simple, and convenient with What2Wear! People who struggle to create outfit from their clothing inventory will benefit from the outfit shuffling features of What2Wear, getting help creating those combinations. Also, choosing an outfit is no longer something you have to do at home in your closet, instead, you can browse your wardrobe anywhere, anytime! Users can mix and match their inventory, browse smart shuffle outfit combinations, and receive style suggestions based on weather -- all from anywhere they might be. 

The ultimate vision for What2Wear is of a mobile application providing both free and premium features. The free tier features include clothing/accessory upload, outfit shuffle / smart shuffle, style board creation and organization, weather suggestions, as well as social interaction with other user accounts. In What2Wear social, users can view the wardrobe inventory of their friends and actually create outfit suggestions for them from their own digital closets! 
The premium tier of What2Wear will include additional features such as outfit analytics (giving users insight into the clothes they wear the most/least), integrated calendar planning (where users can create outfits and choose days ahead of time that they want to wear those outfits, with the option to receive notification reminders that they wanted to wear those outfits), and an integrated shopping feature. 
### Project Scope
Throughout the course of this semester, we plan to accomplish the creation of a mobile application interface that includes the following major features, developed in the following order according to importance for app functionality: 
1. Basic application that allows users to create an account 
2. Users can upload images of their inventory, categorize them, and store them in their digital wardrobe
3. Enable the outfit shuffle feature (simple outfit shuffle allowing users to randomly mix and match their clothes to create outfits). Enhance the feature to allow users to filter their shuffle (ex: filtering out certain colors or styles of clothing). 
4. Integrate the WeatherAPI to provide daily environmental factors in order to suggest certain clothing type in the case of severe weather conditions 
5. Enhance the outfit shuffle to include smart shuffle, which uses AI to suggest coordinating/matching entire outfits from the user's personal wardrobe.

If these features are achieved before the duration of the semester is up, we will move on to including more features. Additional features will be developed in the following order: 
1. Image background removal API, automatically removing backgrounds from all images of clothing and accessories uploaded to a user's digital wardrobe (enhancing application aesthetics) 
2. Outfit analytics based on outfits stored in user style boards 
3. Calendar integration for outfit planning 
4. user interaction features, allowing users to view and interact with one another's digital wardrobes
5. Integrated shopping / wishlist feature
## Roles
- Project Lead: Amanda
- Project Manager: Amanda
- Architect / Tech lead: << replace this with first name of person(s) that assume
this role >>
- Developers: << replace this with first name of person(s) that assume this role >>
- DevOps / Automation: << replace this with first name of person(s) that assume
this role >>
- Test Engineer: << replace this with first name of person(s) that assume this role
>>
- UX Designer: << replace this with first name of person(s) that assume this role
>>
- Requirements Engineer: << replace this with first name of person(s) that assume
this role >>
## Project Risks
* The user experience is very important for an application like What2Wear. We need to ensure that we create a user-friendly UI that is conducive to a pleasant user experience. There is a risk in developing a UI that is too complex, confusing, or messy for users to actually enjoy. We need to put time and care into the UI/UX development to avoid this. 
* Training a custom AI model for the smart outfit shuffle feature could be time- and resource-intensive, which we are not going to be able to handle during the course of this semester. Instead, we need to start with pre-trained models and gradually fine-tune them with user data. 
* There is risk with Weather APIs, as they can have downtime, inaccurate data, or limited coverage for certain regions. So, we should use a reliable source like OpenWeatherMap API with fallback options. We should also make sure the communicate to the users if and when there is a time that weather data is unavailable at that moment. 
* Since we are building a React mobile app, the cross-platform nature of it might lead to inconsistent experiences between iOS and Android users. To avoid this, we need to thoroughly test the app on both platforms, and consider building native features to ensure better performance. 
## Assumptions
* Assumes that there is access to consistently accurate weather data via third-party APIs. 
* Assumes that users are willing to trust AI-suggested outfits as being worthy of wearing. Some users may prefer more manual control over their choices (these users do not have to use the smart shuffle feature, instead, they can use the simple random outfit shuffle feature which they can manually manipulate to filter out certain clothing styles and colors as well as lock individual categories of clothing). 
* Assume that users will have modern smartphones capable of running the app and supporting image uploading and processing features. Older devices could potentially face performance issues. 
* Assumes that users will have consistent internet access for fetching weather data and gaining AI-powered outfit suggestions. 
* Assumes that users' clothing will fall into conventional categories such as pants, shirts, shoes, dresses, etc. Any unconventional or hybrid types of clothing might cause classification issues for the AI models used. 
* Assumes that the AI recommendations will align with cultural and seasonal fashion trends. There is potential for outfit suggestions to not always feel relevant in certain regions or cultural contexts. 