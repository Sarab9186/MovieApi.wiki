
**Technologies used to build a project**

1. Asp.Net Core 3.1
2. Provided CSV data files as source data.

**Structure of a project**

Project is divided into three architectural layers

**Data layer (Movie.Data)** which holds the mappings to our source database i.e. metadata.csv and stats.csv. It also has the helper classes for general error and operation result pattern implementation.

**Service Layer (Movie.Services)** which communicates with our source database.

**Application Layer (MovieApi)** It's a Asp.Net core 3.1 Restful Api. It uses the dependency injection to inject
the dependencies of our services in a  code.

**Following are the steps to run a project locally**

1. Clone the project from Git hub over here - https://github.com/Sarab9186/MovieApi
2. Source data files metadata.csv and stats.csv are saved inside ../Movie.Data/SourceData folder.
3. The default url is set as http://localhost:58966/api. It is set in a launchSettings.json file. All the three end points has base Api Url  as http://localhost:58966/api/movies.
4. In order to test POST /metadata end point, run the MovieApi project locally. Use the [PostmanCollection](https://www.getpostman.com/collections/6b434dfa69f1ed118329) to import the postman collection   to test the /metadata end point. It saves the new movie meta data inside a C# list object called database and return the newly added movie meta data as a response. It returns following status responses

 4.1 200 - If new movie data is added successfully.
 4.2 500 - If new movie data is not added successfully, it returns 500 with non success message.
 4.3 500 - If any exception occurs , it returns 500 with exception details.

5. In order to test GET /metadata/:movieId run the MovieApi project locally.Use the [PostmanCollection](https://www.getpostman.com/collections/6b434dfa69f1ed118329) to import the postman collection  to test the /metadata/:movieId end point. It returns the following status responses:

 5.1 200 - If meta data is retrieved successfully.
 5.2 404 - If no meat data is available for a movie.
 5.3 500 - If any exception occurs during retrieving meta data.

6. In order to test GET /movies/stats run the MovieApi project locally. Use the [PostmanCollection](https://www.getpostman.com/collections/6b434dfa69f1ed118329) to import the postman collection  to test the /movies/stats end point. It returns the following status responses:

 6.1 200 - If stats are retrieved successfully.
 6.2 500 - If no stats are retrieved then it returns 500 with non success message.
 6.3 500 - If any exception occurs , it returns 500 with exception details.