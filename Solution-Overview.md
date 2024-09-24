What2Wear is designed as a mobile application aimed at helping users manage their clothing inventory and make informed outfit decisions based on real-time weather conditions. The primary functional objectives of our application are to allow users to upload images of their current wardrobe or clothing articles, extrapolate relevant data from the images, and store and categorize them into a digital inventory/wardrobe. Additionally, our application will feature "Style Boards" allowing users to save their custom outfits, a shuffle feature that will mix and match existing clothing combinations, AI-driven smart outfit suggestions, and weather-appropriate outfit recommendations based on real-time weather data. To ensure scalability and performance, our application will be hosted on a cloud-based infrastructure. The following sections provide a more detailed breakdown of the application. 

**I) Application type**: What2Wear will be a mobile application developed using react native, an open-source framework that would allow us to develop and deploy the application for both IOS and Android. Our decision to use react native was based on all the functional/business requirements we wanted to incorporate into the application as well as React being the industry standard. Some key features of the application are as follows: 

* Users will be able to create accounts providing a personalized experience for them to build and manage their wardrobes. 
* Users would upload images of their clothing, categorize them into various subcategories, and organize them into a digital wardrobe. 
* Users would be allowed to save outfits onto custom-named style boards, making it easy to store outfits and revisit them for later use. 
* A shuffle feature would allow users to mix and match their clothing items. 
* An AI assistant integrated into the application will provide smart outfit suggestions based on the user's inventory. 
* The application will suggest outfits that are appropriate for current weather conditions based on real-time weather data. 

II) **Infrastructure**: What2Wear will be hosted on a cloud platform to account for the necessary scalability of accommodating a growing user base and performance to handle multiple queries simultaneously without performance degradation. Initially, we are targeting approximately 5 users to test the application but the cloud-based setup should easily allow us to scale as the user base grows. 

III) **Backend**: The backend of our application will be built in Next.js and Express.js allowing us to configure server-side related queries and offering flexible API integration along with PostgreSQL as our database for managing user data, clothing inventories, user preferences (style boards) and weather data.  We chose next.js and express.js because these frameworks are flexible enough to allow us to build a scalable, API driven-backend that is capable of managing different APIs like cloudinary for image processing, OpenWeatherMap API for fetching real-time weather data, and OpenAI for providing smart suggestions. Moreover, we chose PostgreSQL as we would be working with tons of structured data that needs to be interconnected to various data sets such as user profiles, clothing inventories, style boards and weather data. 

IV) **Continuous Integration/Continuous Deployment**: Our application will use GitHub actions as our CI/CD pipeline along with docker for containerized solutions to test and deploy our application under various conditions. Since our repository will be hosted on GitHub itself, GitHub actions is an ideal choice for automating the build and deploying process. 

V) **AI**: What2Wear will use external services such as OpenAI or Hugging Face to integrate pre-trained fashion models providing intelligent outfit recommendations. Integrating existing models into our project serves three purposes: i) It reduces the complexity of our application, ii) Forgoes the need to scrap large datasets and build an ML model to train the data on those datasets, iii) Makes it feasible for us to incorporate a proper smart AI assistant. 

VI) **APIs**: What2Wear will integrate three APIs to fulfill our business objectives for our application. We selected these APIs to support our application's core features based on their ease of integration.  These are as follows:

1. OpenWeatherAPI or WeatherAPI will provide real-time weather data for our application. 
2. OpenAPI will provide the AI component of our application. 
3. Cloudinary will handle the storage and data extrapolation of user-uploaded images including background removal. 


VII) **Security**: Our application will use Auth0 or JWT for user authentication enabling users to create new accounts and login to pre-existing accounts. We are planning to use Auth0/JWT as they can integrate into our backend and offer features like 2-factor authentication which is something we may implement in the future. 

What2Wear will be built on a microservices architecture as our application is designed with a mobile-first approach incorporating an API-driven backend for most of our major features. Furthermore, we plan on using MVC(Model-View-Controller) as our design pattern for our backend, Observer pattern for providing real-time notifications to the user and singleton pattern to simplify our API integrations and have them consistent across global services. We will incorporate more design patterns as we build upon our solution.  





