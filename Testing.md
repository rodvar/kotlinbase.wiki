This guide is meant to simplify testing as much as possible so developers can feel really confident in testing everything they do, and really set themselves on the "testing first" mindset of TDD.

![TDD Cycle](https://github.com/rodvar/kotlinbase/wiki/img/TDD_Global_Lifecycle.png)

Which basically means: Write a test first and be lazy! Make it compile first... make it pass secondly with minimum effort... run all the tests ensuring all the test suit passes, refactoring code to improve quality if possible. Done!

You could simplify this by always running the whole test suite whenever possible.

Let's get hands on how to test in this project:

## How do I write a Simple Kotlin (or Java..) object Test?

Simple write your test under the "test" folder like this:

```
class MyTest {
   @Test
   fun carStepOnFullOnBrakeWillStopIt() {
//     1) Prepare (setup code, mocking..)
       val car = Car() // this line could be omitted if we set up an initialisation method for the whole class using @Before
//     2) execute the method under test
       car.fullBrake()
//     3) do the assertions: expected vs. obtained
       assertEquals(0, car.speed, "The car speed should be 0 after a full brake trigger")
   }
}
```

## How do I write an Instrumentation (UI) Test?

[Android Instrumentation Testing](https://developer.android.com/training/testing/unit-testing/instrumented-unit-tests.html) is here to help us build test that require the app to be launched and therefore, a device (emulator or physical) to run on.

You could either use the Android Studio provided "Record Test" functionality to start with, but as you'll see it's great for a kickstart but not to actually do the full testing with it cause:

 - it adds a lot of boilerplate (several assortments to get the right view)
 - it's in java 

But once you've got an idea using espresso, or you've generated some tests to see how the code looks like, you actually need just to:

1. Extend the provided base class: ` class MainMenuUITest : BaseInstrumentedTest `
2. Inject your dependencies, e.g.:

```
    @Inject
    lateinit var loginUseCase: LoginUseCase
```

***` IMPORTANT: You need to declare your test in the AppTestComponent like this 
fun inject(test: MainMenuUITest) `***

3. Do your ` @Test `s ! :)