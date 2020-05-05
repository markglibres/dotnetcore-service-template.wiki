# How to install template

*TODO: install template from nuget*

 1. Clone repository to your local (any temp folder will do)
   ``` 
      git clone   git@github.com:markglibres/dotnetcore-service-template.git
   ```
 2. Change directory
 ```
 cd dotnetcore-service-template
 ``` 
 4. Install using dotnet new
 ```
  dotnet new --install .\src\templates\
 ```

# How to use template
1. Create your working directory
```
mkdir MyProject
cd MyProject
```
2. Use the project template
```
dotnet new bizzpomicroservice -n <name-of-your-microservice>
```

### Sample codes
The project template includes some code implementations of the following:
1. Repository
	* In-memory
	* SQL with Entity Framework
2. PubSub
	* In-memory
	* Local SQL 
	* Azure Service Bus
3. Domain Service
	* In-memory with Mediatr

They were included for reference and should not limit anyone to create their own implementations or inherit from the existing class. They're also used on the next wiki pages to demonstrate how loosely-coupled the structure is by switching different implementations without affecting the core logic of the app. It can also be used for automated-testings where you need to mock the service bus or the repositories. 

Click [here](https://github.com/markglibres/dotnetcore-service-template/wiki/API) to get started.

Now you can open your project on Visual Studio. Follow this [link](https://github.com/markglibres/dotnetcore-service-template/wiki/API) to get started.