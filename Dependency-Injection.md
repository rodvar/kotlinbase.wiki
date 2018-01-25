To be able to fully control the dependencies, modularise the app without writing the necessary boilerplate code and make it testable, a Dependency Injection framework was selected: Dagger (2 at this point in time).

In this section we will review how it's been used combined with the presentation architecture chosen: MVP (Model View Presenter).

# Overview

 Dagger is a pretty big flexible and powerful framework for dependency injection, and it can also be really confusing. For this app, a balanced configuration was selected to be able to use the power of subcomponents in the cleaner way possible.

 Firstly, on the **di** package you will find 5 basic things:

* Scopes sub-package
* SamplAppComponent interface
* AppComponent
* AppModule
* FeaturesModule

Let's go one by one in detail.

## Scopes sub-package

 Contains the scopes definition for this project (@PerActivity, @PerFeature, etc). Dagger2 comes with @Singleton scope and then you can define your own semantic scopes. You could even make dagger release references of a certain component. See [Dagger's documentation](https://google.github.io/dagger/users-guide) or detail.

## SampleAppComponent interface

 Both the AppComponent and the AppTestComponent implement this interface which basically defines the injectable behaviour that they share. Reason to do it this way is to be able to make both app injectable on Dagger2 framework, using it to replace modules with test/mocked modules.

## AppComponent

 As per Dagger specs, the definition of the main app's component will list the modules of the app, if you add a new module to the app (say CryptoModule) you need to include it here.

## AppModule

 Basic Android App module, provides context and location manager from the application object. Any other system dependencies that you need to mock should be added here.

## FeaturesModule

 The selected approach for dagger sub-components is using @ContributesAndroidInjector annotation, which generates the subcomponents code for you (since Dagger 2.10+). 

 Basically you need to define a binding method between the main view of the feature (generally a Fragment) and the module of the feature (This is how your feature module with you needed dependencies provision comes into play).

 Don't worry, if you forget to do this step when creating a new feature you will get a nice "NoInjectorFactoryBoundToClass" Dagger Exception ;)

# Nice... so.. what is this hassle for?

Good question. Let's take a look at the LoginUseCaseTest in our code base from a DI point of view.

```
class LoginUseCaseTest : BaseInstrumentedTest(), DisposableTest {

    private lateinit var toDispose: Disposable

    @Inject
    lateinit var loginUseCase: LoginUseCase

    /* ... */

    /**
     * Executes an un-secured API to test everything works to reach the backend.
     */
    @Test
    fun testPasswordSuccessfulLogin() {
        // Mock the response using RESTMock :D
        RESTMockServer.whenPOST(RequestMatchers.pathContains("init/auth"))
                .delay(TimeUnit.MILLISECONDS, MockableAndroidJUnitRunner.Companion.DEFAULT_MOCK_SERVER_DELAY)
                .thenReturnFile(API.HTTP_OK, "security/login_password_success.json")

        // Use case executing is async so we need to register first and do the assertions we expect
        toDispose = this.loginUseCase.register({ loginWrapper: LoginUseCase.LoginWrapper? ->
            RequestsVerifier.verifyPOST(RequestMatchers.pathContains("init/auth")).exactly(1)
            Assert.assertEquals(API.HTTP_OK, loginWrapper?.status?.code)
            Assert.assertEquals("Success", loginWrapper?.status?.message)
            Assert.assertEquals("George", loginWrapper?.status?.messageAttributes?.get("firstname"))
            Assert.assertEquals("Galgo", loginWrapper?.status?.messageAttributes?.get("lastname"))
            Assert.assertNotNull(loginWrapper?.loginResponse?.tokens)
        })

        // Execute the use case!
        loginUseCase.execute(getLogin("password"))
    }
```

_Where is this test taking the loginUseCase from? And how come that login use case has the api ready to execute this test successfully?_ 

Basically, the @Inject annotation there is indicating dagger to get that dependency for us. Where from? The business module defines that a new instance of LoginUseCase needs to be returned every time some ask for that use case, it also injects that new instance with the API that is taken from the NetworkingModule. (This is totally fine as UseCases are meant to be **stateless**)

### Then.. why isn't this test triggering a real API server call?

The androidTest di package has a NetworkingTestModule which extends the NetworkingModule setting the right mocked server (RESTMock) URL :) . This module gets installed by the AppTestComponent used on the test app initialisation, same way it's done for the app itself.

### There is even more

If you take a look at the MainMenuUITest , same principles apply and you get a fully test stacked environment to really test what you need to test, mocking everything else in a easy way. Moreover, Android Studio 3.+ comes with a great test generation tool that lets you record what you do on the app and generates the code. It's a little bit over engineered, but you could use it as a kick start to get the right Espresso calls, and configure your UI test from there.

Happy testing! :)
