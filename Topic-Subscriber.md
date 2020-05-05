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

Follow this [link](https://github.com/markglibres/dotnetcore-service-template/wiki/Integration-Events-Subscriber-SQL) to subscribe events from local SQL

Follow this [link](https://github.com/markglibres/dotnetcore-service-template/wiki/Integration-Events-Subscriber-Azure-Service-Bus) to subscribe events from Azure Service Bus

