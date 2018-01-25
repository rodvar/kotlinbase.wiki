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
