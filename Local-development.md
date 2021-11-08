In order to get the web-api to run against your local database please follow these steps (they are also specified in the generel setup guides):
1. Add development environment settings
    - Navigate to the GirafRest folder, and copy the file *appsettings.template.json* 
    - Name the new file *appsettings.Development.json* 
    - Make the following changes to the new file:
        - Change the DefaultConnection string, where server=localhost, port=3306, userid="theUserYouSpecifiedOrRoot", password="thePasswordForTheSpecificUser", database=giraf
        - Change Jwt.JwtKey on line 24 to a random string of 40 or more character
        - Change Jwt.JwtIssuer on line 25 to "Aalborg University"
2. Open a terminal at the location of the GirafRest folder, and run the following commands:
    - `dotnet tool install --global dotnet-ef`
    - `dotnet restore`
    - `dotnet-ef database update`
    - `dotnet run --sample-data`

Once the API is running locally you can navigate to `http://localhost:5000/swagger/`
to see and tryout requests to the endpoints. 

> We recommend keeping a text file with often-used DTOs and bearer tokens as part of your workflow.

## Login via Swagger
If you have any issues using the endpoints, please follow these steps to login to the swagger-localhost:

1. Make an Account/Login request with valid login-info (username: `Tobias`, password: `password`)
1. Copy the `data` field containing the token.
1. Click on the green Authorize button (Or the padlocks).
1. Write `bearer [your-token]` (note the space) in the input-field.
1. Click Authorize and close the pop-up.
1. You are now authorized and can make authorized requests.