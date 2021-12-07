In order to get the web-api to run against your local database, please follow these steps (make sure you have already completed the general setup guide):
1. Check the development environment settings
    - Navigate to the GirafRest folder
    - Find the file *appsettings.Development.json* 
    - Verify that the *userid* and *password* match the ones you specified for your local mysql server
2. Open a terminal at the location of the GirafRest folder, and run the following commands:
    - `dotnet restore`
    - `dotnet-ef database update`
    - `dotnet run --sample-data`

Once the API is running locally you can navigate to `http://localhost:5000/swagger/` to tryout requests to the endpoints. 

## Login via Swagger
Inorder to get the endpoints to work, you need to login. Please follow the steps below to authorize access to the endpoints:
1. Locate the Account controller
2. Make a request to the login endpoint
3. Insert the credentials for the user you wish to use, the possible users are:
     - Guardian-dev, password
     - Trustee-dev, password
     - Citizen-dev, password
4. Copy the *data* field containing the token
5. Click on the green Authorize button at the top right corner
6. Write `bearer [your-token]` (note the space) in the input-field
7. Click Authorize and close the pop-up