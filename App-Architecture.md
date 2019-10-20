## Project Architecture

A three layers schema is used, pursuing the goal of leaving the UI as dumb as possible, separating cocerns and building a maintainable structure. Observe the layers dependencies goes ALWAYS inwards:

![Basic Architecture Image](https://fernandocejas.com/assets/images/clean_architecture_clean_way_01.png)
 
 - __UI__: User interface, objects in this layer provide the views presented to the user, no login at all, delegate everything to presenters
 - __Presenters__: are responsible for what is shown and how it is shown. Coordinates flow, subscribes to events from interested Use Cases
 - __Use Case__: Contains the business rules logic, interact with the repository/ies to perform the changes and retrieve the data they need to archive the business goals
 - __Entities__: The data model objects with the domain login. (e.g. a certain type of account can't have balance < 0, what a credit is, what a withdrawal is, etc )
 
Now let's bundle this objects into layers and get a deeper explanation: Presentation (UI + Presenters), Business and Data.
 
![Architecture Inner Interaction Image](https://fernandocejas.com/assets/images/clean_architecture_evolution_02.png)
 
### Presentation Layer

 For the Presentation Layer the MVP (Model View Presenter) design architectural pattern was selected. 
 
 Models should be Entities (From the Data Layer), but it could be specific "view models" as well. They don't know anything about Presenters nor Views
 
 Views are basically android Views (Fragments, Dialogs, Activities, etc), and only talk to presenters through defined purposed interfaces.
 
 Presenters respond to view demands by interacting with the models (post getting the information from the Use Cases) and command the views to display accordingly. Note that Views DO NOT KNOW ABOUT MODELS (that's a different pattern called MVC - Model View Controller)
 
### Business Layer

 All the business logic of the app is held in this layer objects. It's implemented by Subscribable Services and Use Cases. Let's get this down to earth:
 
 - __Subscribable__: Because every service / use case is an emmiter of events (wich contains the data) instead of data, they return Observables (RxJava) of these to which the client code can subscribe. This alow a fully asynchronous solution, the subscribers get notified just exactly when the data is ready.
 - __Use Case__: A single operation that will involve asynchornous work (retrieve from the cloud, cache, and/or do some operation over data to be posted)
 - __Service__: A long term operation / permanent operation

### Data Layer
 
 Contains 2 things:
 
 - __Models__: the model/entities of the app (banking knowledge, domain rules, data) and 
 - __Repositories__: the way to access the data. Repository could have a RepositoryStrategy to decide the priority in which Repositories mediums are used (cloud, memory, internal memory - db)

Repositories are basically a standary Repository Software Design Pattern implementation with slight addons to suit our needs.
 
 