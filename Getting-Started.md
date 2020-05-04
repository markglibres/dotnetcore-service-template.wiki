This page is a simple walkthrough with the code samples and some ready to use code implementations. You can delete existing codes if you're already familiar with the template, or you can add your features in parallel with the existing codes as your guide, then delete them once you got an understanding on how it works. 

If you haven't installed the template yet, please follow the instructions [here.](https://github.com/markglibres/dotnetcore-service-template/wiki/How-to-install-template)

## Getting Started
The template is ready to build and run. For a start:

1. select Presentation.Api as your startup project. (F5 on VS or dotnet run in console)
2. Go to http://localhost:5000/health. It should display the status "healthy".

By default, the project has 2 sample API endpoints with in-memory database and log to console integration event messaging.

* Create new contact
	* url: http://localhost:5000/api/contacts
	* method: POST
	* json body:  `{
	"Email": "me@example.com",
	"Firstname": "mark",
	"Lastname": "libres"
}`
	* returns json: `{
    "id": "{contactGuid}",
    "isSuccess": true
}`
* Get contact details
	* url: http://localhost:5000/api/contacts/{contactGuid}
	* method: GET

Go to the console log, you should see messages when data is saved to in-memory database, handling of events and sending to a message bus.

## Update sample code to use SQL server
1. Update appsettings.json from project Presentation.Api and add your sql server's connection string
```
"ConnectionStrings": {
	"DefaultConnection": "Server=(local);Initial Catalog={your-api-database}Persist Security Info=False;User ID=sa;Password={your-strong-password}",
}
```	
 
2. Update service registrations (to use SQL instead of in-memory) by opening the file [BizzPo.Presentation.Common/Configs/ServicesConfiguration.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Common/Configs/ServicesConfiguration.cs) and edit with the new code below
```
//services.AddInMemoryDatabase();
  services.AddSqlDatabase(configuration);
```
3. Next step is to run migrations (initial migration has already been added on the solution). We have two options here:
	* run Update-Database command on Package Manager Console (won't be discussed here)
	* update code to run automigration

    On this guide, we will  do the automigration.
   *  Open the file [BizzPo.Presentation.Common/Configs/HostBuilderConfiguration.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Common/Configs/HostBuilderConfiguration.cs)
   * Uncomment the code that calls Migrate() method for dev database
   ```
   //uncomment if you want to auto migrate database on development environment
   host.Services.AutoMigrateDevDb();   
   ```
4. Build and run the API. Call the create new client endpoint and explore your database data.

## Update sample code to write Integration Events to SQL server
		
1. Update appsettings.json from project Presentation.Api and add your sql server's connection string
```
"ConnectionStrings": {
	"DefaultConnection": "Server=(local);Initial Catalog={your-api-database}Persist Security Info=False;User ID=sa;Password={your-strong-password}",
	"IntegrationEventsDb": "Server=(local);Initial Catalog={your-integration-database}Persist Security Info=False;User ID=sa;Password={your-strong-password}",
}
```
2. Update service registrations (to use SQL instead of in-memory) by opening the file [BizzPo.Presentation.Common/Configs/ServicesConfiguration.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Common/Configs/ServicesConfiguration.cs) and edit with the new code below
```
//services.AddInMemoryPublishEvents();
services.AddDbPublishEvents(configuration);
// OR services.AddAzurePublishEvents(Configuration);
```
3. Next step is to run migrations (initial migration has already been added on the solution). We have two options here:
	* run Update-Database command on Package Manager Console (won't be discussed here)
	* update code to run automigration

    On this guide, we will  do the automigration.
   *  Open the file [BizzPo.Presentation.Common/Configs/HostBuilderConfiguration.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Common/Configs/HostBuilderConfiguration.cs)
   * Uncomment the code that calls Migrate() method for dev database
   ```
   //uncomment if you want to use auto migrate database for integration events with db
   host.Services.AutoMigrateDevIntegrationEventsDb();   
   ```
4. Build and run the API. Call the create new client endpoint and explore your database data.

## Update sample code to publish integration events to Azure Service Bus
**documentation is work in progress but sample code is working.... or perhaps you can help me... **