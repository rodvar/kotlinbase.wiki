![Project Structure](https://github.com/rodvar/kotlinbase/wiki/img/project_structure.png)

Both apps, the app itself and the testing app relies on pretty much the same project structure. Let's take a look at it.

## base:

Is where all the base abstract code relies to support the architecture of the app. For example, you will find all the Base classes for the MVP presentation design pattern. Think of it as a container for code that could go on a separate module (and actually as the app grow that would be the best to be able to reuse the same architecture for new coming apps). Inside base 

---

## business: 

 All the business logic is here in the form of Use Cases you can subscribe to. 

---

## data: 

 All the data-related code goes here. DB management? Repositories logic? Cloud data fetch/push? here!

---

## di: 

 Contains the dependency injection definitions for the app. All the dagger modules and Components definition goes here as well as scopes.

---

## feature: 

 Contains one sub package per visible feature in the app as well as the dependency injection sub-module definition (provides the required dependencies for that feature to work). For more details on this, check the [Dependency Injection Page](https://github.com/rodvar/kotlinbase/wiki/Dependency-Injection).

# Testing App Considerations

## /

 The root package contains the base classes for the testing architecture. For more details and learning how to test the app during development check the [Testing Page](https://github.com/rodvar/kotlingbase/wiki/Testing).

## di

The di package is for you to define on the AppTestComponent which modules to use (where you can use mocked modules like the provided example with the NetworkingTestModule)
