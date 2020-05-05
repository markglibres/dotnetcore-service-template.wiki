
If you haven't installed the template yet, please follow the instructions [here.](https://github.com/markglibres/dotnetcore-service-template/wiki/How-to-install-template)

If you want to use local SQL database instead, click [here](https://github.com/markglibres/dotnetcore-service-template/wiki/Integration-Events-Subscriber-SQL)

## Update sample code to subscriber integration events from Azure Service Bus
1. Update appsettings.json from project Presentation.Subscriber and add your Azure Service Bus connection string
	```
	"ConnectionStrings": {
		"AzureServiceBus": "Endpoint=sb://{your-service}.servicebus.windows.net/;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey={your-shared-access-key}=;TransportType=Amqp"
	}
	```
2. To subscribe to an event, a topic and subscription name should be set on the appsettings.json. The sample code will get values on this config:
	```
	"Events": {
	    "Subscribe": {
	      "AccountCreatedEvent": {
	        "Topic": "accounts_local",
	        "Subscription": "test",
	        "MaxConcurrentCalls": 10
	      }
	    }
	}
	  ```
	See the file that injects this value to the service. [Presentation.Common/Configs/AzurePubSubConfiguration.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Common/Configs/AzurePubSubConfiguration.cs)
	```
	var accountCreatedEventSection = configuration.GetSection("Events:Subscribe:AccountCreatedEvent");
	```
3. Update service registrations to use SQL instead of in-memory by opening the file [BizzPo.Presentation.Common/Configs/ServicesConfiguration.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Common/Configs/ServicesConfiguration.cs) and edit with the new code below
	```
	 //services.AddInMemorySubscribeEvents();
     // OR services.AddDbSubscribeEvents(configuration);
     services.AddAzureSubscribeEvents(Configuration);
	```
4. Disable the automigration of Integration Events Db if it's enabled from the previous step.
	
   *  Open the file [BizzPo.Presentation.Common/Configs/HostBuilderConfiguration.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Common/Configs/HostBuilderConfiguration.cs)
   * Comment the code that calls Migrate() method for dev database
   ```
   //uncomment if you want to use auto migrate database for integration events with db
   //host.Services.AutoMigrateDevIntegrationEventsDb();   
   ```
5. Build and run the Subscriber. You should see logs on the console that the message has been received and handled.

Follow this [link](https://github.com/markglibres/dotnetcore-service-template/wiki/Integration-Events-Subscriber-SQL) to subscribe events from local SQL
