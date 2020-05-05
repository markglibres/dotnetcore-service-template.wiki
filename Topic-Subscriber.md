The Presentation.Subscriber app is a background service that listens to the service bus. Same with the API app, by default the implementation is an in-memory pubsub. The subscriber tasks generates a random message every 5 seconds and gets handled by the application layer

If you haven't installed the template yet, please follow the instructions [here.](https://github.com/markglibres/dotnetcore-service-template/wiki/How-to-install-template)

## Getting Started
The template is ready to build and run. 

1. select Presentation.Subscriber as your startup project. 
2. run the solution by pressing F5 or issue a command in the console with "dotnet run"
3. you should see from console that the background task is listening to event messages

Every 5 seconds the background task will receive a randomly generated message and invokes the handler from the application layer.

## Configure event listener
The project template has a default implementation of the event listern. Adding a new topic subscription can be done with these simple steps:
1. Open the file [Presentation.Subscriber/Program.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Subscriber/Program.cs)
2. Under ConfigureService, add a new hosted service with your application event. i.e "AccountCreatedEvent"
	```
	services.AddHostedService<SubscriberService<AccountCreatedEvent>>();
	```
3. Create your handler for "AccountCreatedEvent" on the application layer. (a simple log to console should do)
4. Run the subscriber project. You should see from console that your message was received and handled.

## Update sample code to fetch subscriptions from a local SQL server

1. Update appsettings.json from project Presentation.Subscriber and add your sql server's connection string
	```
	"ConnectionStrings": {
		"IntegrationEventsDb": "Server=(local);Initial Catalog={your-integration-database}Persist Security Info=False;User ID=sa;Password={your-strong-password}",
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
	See the file that injects this value to the service.  	[BizzPo.Presentation.Common/Configs/DbPubSubEventsConfiguration.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Common/Configs/DbPubSubEventsConfiguration.cs)
	```
	var accountCreatedEventSection = configuration.GetSection("Events:Subscribe:AccountCreatedEvent");
	```

3. Update service registrations to use SQL instead of in-memory by opening the file [BizzPo.Presentation.Common/Configs/ServicesConfiguration.cs](https://github.com/markglibres/dotnetcore-service-template/blob/master/src/templates/BizzPo.Presentation.Common/Configs/ServicesConfiguration.cs) and edit with the new code below
	```
	 //services.AddInMemorySubscribeEvents();
     services.AddDbSubscribeEvents(configuration);
     // OR services.AddAzureSubscribeEvents(Configuration);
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
 5. Insert sample records on the database. The "MessageType" field should match with your event's class type name "AccountCreatedEvent" and the "Topic" field should match with your config "test".
6. Build and run the API. Call the create new client endpoint and explore your database data.
