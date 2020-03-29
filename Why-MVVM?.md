MVVMs main focus is "separation of concerns". What does this mean? Simply put, to separate the user interface logic from the business logic or in other words, keep the UI clean so it can be easy to manage. MVVM pattern fits nicely for data-centric applications, with apps that load data from a database (CRUD) applications.

This architectural pattern is constructed of the following layers:
* MODEL: Is data-centric, represents the entities and models of the business logic.
* VIEW: is as "dumb" as possible. It's responsible for implementing the visual parts of the application and in the general case it must not contain any logic that requires unit-testing. Its only role is to observe (subscribe to) a ViewModel observable to get data and update the UI accordingly and to handle events towards the app and update the ViewModel so it can revise the data accordingly. 
* VIEW-MODEL: Interacts with Model and prepares observables for the View. ViewModel should be decoupled from the View and should not be aware of the View it's interacting with. 
* Sometimes represented in this architectural pattern we find something called REPOSITORY. Repository, or sometimes referred to as "SERVICES", acts as the single source of truth for all the data of handles in the application.

The following diagram is a representation of the data flow in MVVM applications.  

![MVVM diagram](https://github.com/valdio/flutter-redux-mvvm/blob/master/images/MVVM%20diagram.png)

## The flow! 

Based on the flow represented in the diagram is pretty clear that Views can only access data through a View-Model and can request changes to those data again through a View-Model. The View-Model acts as an intermediate between the presentation part of the app with the data part and the only gateway from which the data passes through.



