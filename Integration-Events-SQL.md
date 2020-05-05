If you haven't installed the template yet, please follow the instructions [here.](https://github.com/markglibres/dotnetcore-service-template/wiki/How-to-install-template)

If you want to use Azure Service Bus, click [here](https://github.com/markglibres/dotnetcore-service-template/wiki/Integration-Events-Azure-Service-Bus).

## Update sample code to write Integration Events to SQL server
		
1. Update appsettings.json from project Presentation.Api and add your sql server's connection string
	```
	"ConnectionStrings": {
		"DefaultConnection": "Server=(local);Initial Catalog={your-api-database}Persist Security Info=False;User ID=sa;Password={your-strong-password}",
		"IntegrationEventsDb": "Server=(local);Initial Catalog={your-integration-database}Persist Security Info=False;User ID=sa;Password={your-strong-password}",
	}
	```
2. To publish an event, a topic can be set on the appsettings.json. The sample code will get values on this config:
	```
	"Events": {
		"Subscribe": {
		  "ContactAddedEvent": {
			"Topic": "contacts_local"
		  }
		}
	}
	```
	See the file that injects this value to the service.  	[BizzPo.Presentation.Common/Configs/DbPubSubEventsConfiguration.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Common/Configs/DbPubSubEventsConfiguration.cs)
	```
	var contactEventTopic = configuration.GetValue<string>("Events:Publish:ContactAddedEvent:Topic");
	```

3. Update service registrations to use SQL instead of in-memory by opening the file [BizzPo.Presentation.Common/Configs/ServicesConfiguration.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Common/Configs/ServicesConfiguration.cs) and edit with the new code below
	```
	//services.AddInMemoryPublishEvents();
	services.AddDbPublishEvents(configuration);
	// OR services.AddAzurePublishEvents(Configuration);
	```
4. Next step is to run migrations (initial migration has already been added on the solution). We have two options here:
	* run Update-Database command on Package Manager Console (won't be discussed here)
	* update code to run automigration

    On this guide, we will  do the automigration.
   *  Open the file [BizzPo.Presentation.Common/Configs/HostBuilderConfiguration.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Common/Configs/HostBuilderConfiguration.cs)
   * Uncomment the code that calls Migrate() method for dev database
   ```
   //uncomment if you want to use auto migrate database for integration events with db
   host.Services.AutoMigrateDevIntegrationEventsDb();   
   ```
5. Build and run the API. Call the create new client endpoint and explore your database data.
 

Follow this [link](https://github.com/markglibres/dotnetcore-service-template/wiki/Integration-Events-Azure-Service-Bus) on how to configure integration events publisher to publish events to Azure Service Bus. 

Or click [here](https://github.com/markglibres/dotnetcore-service-template/wiki/Topic-Subscriber) to subscribe events