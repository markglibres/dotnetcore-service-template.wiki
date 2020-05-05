If you haven't installed the template yet, please follow the instructions [here.](https://github.com/markglibres/dotnetcore-service-template/wiki/How-to-install-template)

If you want to use local SQL database instead, click [here](https://github.com/markglibres/dotnetcore-service-template/wiki/Integration-Events-SQL).

## Update sample code to publish integration events to Azure Service Bus
1. Update appsettings.json from project Presentation.Api and add your Azure Service Bus connection string
	```
	"ConnectionStrings": {
		"DefaultConnection": "Server=(local);Initial Catalog={your-api-database}Persist Security Info=False;User ID=sa;Password={your-strong-password}",
		"IntegrationEventsDb": "Server=(local);Initial Catalog={your-integration-database}Persist Security Info=False;User ID=sa;Password={your-strong-password}",
		"AzureServiceBus": "Endpoint=sb://{your-service}.servicebus.windows.net/;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey={your-shared-access-key}=;TransportType=Amqp"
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

3. Update service registrations to use Azure Service Bus by opening the file [BizzPo.Presentation.Common/Configs/ServicesConfiguration.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Common/Configs/ServicesConfiguration.cs) and edit with the new code below
	```
	//services.AddInMemoryPublishEvents();
	// OR services.AddDbPublishEvents(configuration);
	services.AddAzurePublishEvents(Configuration);
	```
4. Disable the automigration of Integration Events Db if it's enabled from the previous step.
	
   *  Open the file [BizzPo.Presentation.Common/Configs/HostBuilderConfiguration.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Common/Configs/HostBuilderConfiguration.cs)
   * Comment the code that calls Migrate() method for dev database
   ```
   //uncomment if you want to use auto migrate database for integration events with db
   //host.Services.AutoMigrateDevIntegrationEventsDb();   
   ```
5. Build and run the API. Call the create new client endpoint and explore your Azure Service Bus messages

Follow this [link](https://github.com/markglibres/dotnetcore-service-template/wiki/Integration-Events-SQL) on how to configure integration service to save messages to local SQL. 

Or click [here](https://github.com/markglibres/dotnetcore-service-template/wiki/Topic-Subscriber) to subscribe events