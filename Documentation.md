
# Structure and Naming

## Structure

We recommend the following project structure for small unit tests with 1-50 test suites:

```
unittest-project
    ├── <required libraries>
    ├── <tested app/lib> 
    │   ├── src (...)
    │   └── CMakeLists.txt
    ├── erbsland-unittest
    ├── unittest 
    │   ├── src
    │   │   ├── main.cpp
    │   │   ├── <Suite1>Test.hpp    
    │   │   ├── <Suite2>Test.hpp    
    │   │   └── (...)    
    │   ├── data
    │   └── CMakeLists.txt
    └── CMakeLists.txt
```

We recommend adding the *Erbsland UnitTest*, all required libraries and the tested application or library as submodule. This simplifies versioning and updates and let you work more efficiently on the tests.

So, even with rapid development on the tested application, you can update to newer tested revisions at your chosen time. Also, you have a way to go back to old revisions of the unittest and easy find out at which point a problem was introduced in the application (or test).

For large projects, with more than 50 test suites, we recommend the following project structure:

```
unittest-project
    ├── <required libraries>
    ├── <tested app/lib> 
    │   ├── src (...)
    │   └── CMakeLists.txt
    ├── erbsland-unittest
    ├── unittest 
    │   ├── src
    │   │   ├── main.cpp
    │   │   ├── <module1>
    │   │   │   ├── CMakeLists.txt
    │   │   │   ├── <Suite1>Test.hpp
    │   │   │   ├── <Suite2>Test.hpp
    │   │   │   └── (...)    
    │   │   ├── <module2>
    │   │   │   ├── CMakeLists.txt
    │   │   │   ├── <Suite1>Test.hpp
    │   │   │   ├── <Suite2>Test.hpp
    │   │   │   └── (...)    
    │   │   ├── <module3>
    │   │   │   ├── CMakeLists.txt
    │   │   │   ├── <Suite1>Test.hpp
    │   │   │   ├── <Suite2>Test.hpp
    │   │   │   └── (...)    
    │   │   └── (...)    
    │   └── CMakeLists.txt
    └── CMakeLists.txt
```

Configure this project that several executables are compiled, one for each module. To run all unittests you can either write a shell script or utilize the CMake build system to compile and run all executables for you.

## Project, Test Module, Test Suites, Test Block and Tests

We designed this unit testing system to allow to organize the tests in modules, suites and blocks:

```none
Project
    └── Test Module         => executable DateAndTimeTests.txt
        └── Test Suite      => class DateTest : public el::UnitTest { ... };
            └── Test Block  => void testConstruction() { ... }
                └── Tests   => REQUIRE(dateTime.isEmpty())
```

For small projects we recommend this organisation of the tests:

- Create one single module (application) for all tests.
- Create at least one test suite for each tested class in your target.
- Create at least one test block for each tested function in your class.

For large projects we recommend the following organisation of the tests:

- Create one single module (application) for each logical part of your project.
- Create at least one test suite for each tested class in your target.
- Create at least one test block for each tested function in your class.

## Naming

For the automatic mata data generator to work, you have to following this naming schema:

- The source files for test suites have to end in `Test`.<br>
  Examples: `ExampleTest.hpp`, `ExampleTest.cpp`
- The source files must use the suffixes `.hpp` and `.cpp`.<br>
  Examples: `ExampleTest.hpp`, `ExampleTest.cpp`
- Each source file of a test suite must contain the declaration and/or implementation of a class with the same name.<br>
  Example: The file `ExampleTest.hpp` contains the declaration `class ExampleTest : (...)`.
- Test classes must inherit `erbsland::unittest::UnitTest` or short `el::UnitTest`.<br>
  Example: `class ExampleTest : public el::UnitTest { (...) };`
- Test functions in the test classes must be public `void` functions with no arguments.
- The name of test functions must start with lowercase `test`.

The file `ExampleTest.hpp`:
```c++
#pragma once
#include <erbsland/unittest/UnitTest.hpp>
// ...
class ExampleTest : public el::UnitTest {
public:
    void testExample() {
        // ...
    }
    // ...
};
```

## Split Declaration and Implementation

We recommend to declare and implement the whole test class in the header file, but you can split the declaration and implementation into separate `.hpp` and `.cpp` files if this makes more sense for you.

## Further Inheritance

You can create a base class to provide common functionality for test classes, but the name of this base class must not end in `Test`:

The file `CommonBase.hpp`:
```c++
#pragma once
#include <erbsland/unittest/UnitTest.hpp>
// ...
class CommonBase : public el::UnitTest {
public:
    void commonTestFunction() {
        // ...
    }
    // ...
};
```

The file `ExampleTest.hpp`:
```c++
#pragma once
#include "CommonBase.hpp"
// ...
class ExampleTest : public CommonBase {
public:
    void testExample() {
        WITH_CONTEXT(commonTestFunction());
        // ...
    }
    // ...
};
```

You must not inherit from the test classes itself.

## Helper Functions

Your test class can contain any number of additional functions to perform tests, yet they must not start with lowercase `test`.

## Instance Variables

You can use instance variables that are shared between all tests of your test suite. This is in many cases even beneficial, as it allows easier debugging of the states in case on an error.

# The `erbsland::unittest::UnitTest` Class

The `UnitTest` class provides the following public interface that can be utilized:

```c++
namespace erbsland::unittest {
class UnitTest {
public:
    virtual auto additionalErrorMessages() -> std::string;
    virtual void setUp();
    virtual void tearDown();
    void runWithContext(
        const SourceLocation &sourceLocation,
        const std::function<void()> &testFn,
        const std::function<std::string()> &diagnoseFn = nullptr);
    void consoleWriteLine(const std::string &text);
    auto unitTestExecutablePath() -> std::filesystem::path;
};
}
```

## The `additionalErrorMessages()` Function

Implement the `additionalErrorMessages()` function to provide more details about the state of instance variables in case a test fails:

```c++
class ContextTest : public el::UnitTest {
public:
    ExampleLib exampleLib{};

    auto additionalErrorMessages() -> std::string override {
        try {
            auto text = std::ostringstream{};
            text << "ExampleLib:\n"
                 << "    getName() = \"" << exampleLib.getName() << "\"\n"
                 << "    getNameLength() = " << exampleLib.getNameLength() << "\n";
            return text.str();
        } catch(...) {
            return {"Unexpected Exception"};
        }
    }

    void setAndVerifyName(const std::string &name) {
        exampleLib.setName(name);
        auto expectedSize = name.size();
        REQUIRE(exampleLib.getName() == name);
        REQUIRE(exampleLib.getNameLength() == expectedSize);
    }
};
```

This example uses an instance variable `exampleLib` for the tested object and tries to return additional details about the state of the object when a test failed.

```c++
class LongTest : public el::UnitTest {
public:
    // ...
    bool result{};
    std::string name{};

    std::string additionalErrorMessages() override {
        try {
            auto text = std::ostringstream{};
            text << "result = " << std::boolalpha << result << "\n"
                 << "name = \"" << name << "\"\n"
                 << "expected result = " << std::boolalpha << expectedResult() << "\n";
            return text.str();
        } catch(...) {
            return {"Unexpected Exception"};
        }
    }
    // ... tests ...
};
```

This example does not store the tested instance, but the test input and result as instance variables. If a test fails, the last state of the input and result is returned.

*It is important to catch every exception that could have been thrown by the implementation of this function. It ensures that you always get a meaningful output, even when the additional information cannot be extracted.*

## The `setUp()` and `tearDown()` Methods

Overwrite these methods to execute code before and after *every* test function in the test suite. We do not recommend using these methods and provide them only for people that are used to working with them.

If an object must be prepared for each test, we recommend writing a function like `createExampleObject()` that creates an instance of the tested object for the test function.

## The `runWithContext()` Method

If you like to return additional context information of local variables, you can call this function as shown in the next example:

```c++
void testExample() {
    int x = 5;
    runWithContext(SOURCE_LOCATION(), [&]() {
        x = 9;
        REQUIRE(x == 10);
    }, [&]() {
        std::stringstream text;
        text << "x = " << x;
        return text.str();
    });
}
```

## The `consoleWriteLine()` Method

If you are searching for problems in your tests, or like to provide status information on long-running tests, you can call this method from within your test methods to produce additional output on the console. 

```c++
    void testIsNamePalindromeBruteForce() {
        auto exampleLib = ExampleLib{};
        name = std::string(size, 'a');
        std::size_t count{0};
        while (name[size-1] != 'z') {
            exampleLib.setName(name);
            result = exampleLib.isNamePalindrome();
            REQUIRE(result == expectedResult());
            for (std::size_t i = 0; i < size; ++i) {
                if (name[i] < 'z') {
                    name[i] += 1;
                    break;
                } else {
                    name[i] = 'a';
                }
            }
            if (count % 1'000'000 == 0) {
                auto text = std::ostringstream{};
                text << "Testing name " << count << ": " << name;
                consoleWriteLine(text.str());  // <------------------------------
            }
            count += 1;
        }
    }
```

## The `unitTestExecutablePath()` Method

If you work with test data that is stored along the unit test executable, you can call this method to get the path of the currently running unittest.

# Macros

*Erbsland UnitTest* has a small number of macros to perform the tests and for adding meta information to the test classes and methods. 

## Macros for Tests

- `REQUIRE(expression)`: Tests if the given expression is true.
- `REQUIRE_FALSE(expression)`: Tests if the given expression is false.
- `REQUIRE_THROWS(expression)`: Tests if the given expression throws an exception. Fails if it does not.
- `REQUIRE_THROWS_AS(<exception class>, expression)`: Tests if the given expression throws an exception of the specified type or derived type `<exception class>`. Fails if it does not.
- `REQUIRE_NOTHROW(expression)`: Tests if the given expression does *not* throw an exception. Fails if it does.

For all `REQUIRE_...` macros listed above, there is a corresponding `CHECK_...` version. These check versions only display a message in the output, but the test will not fail.

- `CHECK(expression)`
- `CHECK_FALSE(expression)`
- `CHECK_THROWS(expression)`
- `CHECK_THROWS_AS(<exception class>, expression)`
- `CHECK_NOTHROW(expression)`

- `WITH_CONTEXT(expression)`

## Macros for Meta Data

- `TAGS(tag1 tag2 ...)`
- `TARGETS(target1 target2 ...)`
- `SKIP_BY_DEFAULT()`

## Helper Macros

- `SOURCE_LOCATION()`
- `ERBSLAND_UNITTEST_MAIN()`

## The `REQUIRE(expression)` Macro

The `REQUIRE` macro evaluates whether an expression is `true`. If the expression results in `false` or throws an exception, the test suite stops with an error. The error message displays the exact location in the code where the error occurred and the tested expression.

```c++
void testNameSetAndGet() {
    std::string name = "Peter"; 
    exampleLib.setName(name);
    REQUIRE(exampleLib.getName() == name);
}
```

You might be familiar with unit testing systems that use test macros like `COMPARE(A, B)`, which return the actual compared values in case of an error. We found these to be less useful, as complex tests often involve values that cannot be easily converted into text.

To view the tested values, we recommend one of the following approaches.

For local and specialized tests, enclose the tested block with a `runWithContext()` call. The second lambda function displays all relevant information about the tested values in case of an error.

```c++
void testExample() {
    int x = 5;
    runWithContext(SOURCE_LOCATION(), [&]() {
        x = 9;
        REQUIRE(x == 10);
    }, [&]() {
        std::stringstream text;
        text << "x = " << x;
        return text.str();
    });
}
```

We suggest using small test suites and instance variables shared between all test blocks. Then implement the `additionalErrorMessages()` to display the state of these variables if an error occurs. This approach not only makes tests easier to read, it also helps debugging them.

```c++
class ExampleTest : public el::UnitTest {
public:
    int inputA{};
    std::string inputB{};
    bool expected{};

    auto additionalErrorMessages() -> std::string override {
        try {
            auto text = std::ostringstream{};
            text << "inputA = " << inputA << " / inputB = " << inputB << " / expected = " << expected << "\n";
            return text.str();
        } catch(...) {
            return {"Unexpected Exception"};
        }
    }

    void testExample() {
        Foo foo;
        inputA = 5;
        inputB = "example";
        expected = false;
        REQUIRE(foo.call(inputA, inputB) == expected)
        // ...
    }
    // ...
};
```

## The `REQUIRE_FALSE(expression)` Macro

This test macro works like `REQUIRE`, but expects `false` as result. If the expression results in `true` or throws an exception, the test suite is stopped with an error.

The macro exists to have a more visual indicator a negative result is expected. 

```c++
void testNameSetAndGet() {
    std::string name = "Peter"; 
    exampleLib.setName(name);
    REQUIRE_FALSE(exampleLib.isNamePalindrome());
}
```

## The `REQUIRE_THROWS(expression)` Macro

This test macro expects that the given expression throws an exception. Any thrown exception is accepted. If the expression throws no exception, the test suite stops with an error.

```c++
void testNameSetAndGet() {
    auto exampleLib = ExampleLib{};
    exampleLib.setName("joe");
    REQUIRE_THROWS(exampleLib.isEvenPalindrome());
}
```

## The `REQUIRE_THROWS_AS(<exception class>, expression)` Macro

This macro works like `REQUIRE_THROWS` but you can also specify the class of the exception you expect.

```c++
void testNameSetAndGet() {
    auto exampleLib = ExampleLib{};
    exampleLib.setName("joe");
    REQUIRE_THROWS_AS(std::domain_error, exampleLib.isEvenPalindrome());
}
```

## The `REQUIRE_NOTHROW(expression)` Macro

This macro expects the expression throws no exception. Compared with `REQUIRE`, it does not expect and discards any return value of the expression. 

## The `CHECK_...` Macros

The `CHECK_...` macros are counterparts to the `REQUIRE_...` macros. If the test in one of these macros fails, this is only reported as warning in the output, but does not stop the test suite.

## The `WITH_CONTEXT(expression)` Macro

This macro adds a context around the expression. In case a test fails in the nested expression, the line and file of the `WITH_CONTEXT` statement is also reported in the output.

Use this macro if you call additional test methods to get the original location of the call.

```c++
    void setAndVerifyName(const std::string &name) {
        exampleLib.setName(name);
        auto expectedSize = name.size();
        REQUIRE(exampleLib.getName() == name);
        REQUIRE(exampleLib.getNameLength() == expectedSize);
    }
    
    TESTED_TARGETS(getName getNameLength setName)
    void testNameSetAndGet() {
        WITH_CONTEXT(setAndVerifyName({}));
        WITH_CONTEXT(setAndVerifyName("joe"));
        WITH_CONTEXT(setAndVerifyName("anna"));
        // ...
    }
```

In case of a problem, you see the nested calls in the output:

```none
  Test: NameSetAndGet FAILED!  
[2]: /erbsland-unittest-example/unittest/src/ContextTest.hpp:56: REQUIRE_FALSE(exampleLib.getNameLength() == expectedSize)
[1]: /erbsland-unittest-example/unittest/src/ContextTest.hpp:67: WITH_CONTEXT(setAndVerifyName("Lisa"))
```

You can nest as many `WITH_CONTEXT` macros as you like.

## Add Tags with `TAGS(...)`

You can use the `TAGS(...)` macro to add any number of tags to test classes or functions. These tags can help you include or exclude specific groups of test classes or functions when running tests.

```c++
TAGS(HeavyCPU)
class ExampleTest : public el::UnitTest {
public:
    // 
    TAGS(LongRun ExtensiveTest)
    void testEveryCombination() {
        // ...
    }
};
```

The usage of tags is flexible and depends on your preferences.

### Add Targets with `TESTED_TARGETS(...)`

The `TESTED_TARGETS(...)` macro allows you to add information about which targets a given test class or test function is testing. You can use these targets to include or exclude a group of test classes or functions from the test.

```c++
TESTED_TARGETS(Nanoseconds Microseconds Milliseconds Seconds Minutes Hours Days Weeks Amount)
class TimeAmountsTest : public el::UnitTest {
public:
    // ...
    TESTED_TARGETS(Nanoseconds)
    void testNanoseconds() {
        // ...
    }
};
```

You can specify any number of identifiers, separated by whitespace. Although the identifiers don't need to be related to the tested code, we recommended to use the names of tested classes and/or functions.

### Skip Tests by Default with `SKIP_BY_DEFAULT()`

Using the `SKIP_BY_DEFAULT()` macro, you can mark test classes or functions that should not be executed by default. Classes and functions marked with this macro will only be executed if they are explicitly included using a command-line argument when starting the unit test.

```c++
SKIP_BY_DEFAULT()
class ExampleTest : public el::UnitTest {
public:
    // 
    SKIP_BY_DEFAULT()
    void testEveryCombination() {
        // ...
    }
};
```

### Combine `TAGS(...)`, `TESTED_TARGETS(...)` and `SKIP_BY_DEFAULT()`

You can combine `TAGS`, `TESTED_TARGETS`, and `SKIP_BY_DEFAULT` for every class and test function by separating them with whitespace:

```c++
TAGS(MyTag)
TESTED_TARGETS(Example)
SKIP_BY_DEFAULT()
class ExampleTest : public el::UnitTest {
public:
    //
    TAGS(MyTag) TESTED_TARGETS(Example) SKIP_BY_DEFAULT()
    void testEveryCombination() {
        // ...
    }
};
```

This flexibility allows you to define meta information for each test class and function, making it easier to manage and filter tests based on your requirements.

## The Macro `SOURCE_LOCATION()`

The macro `SOURCE_LOCATION()` is only used when calling the function `runWithContext()` 

## The Macro `ERBSLAND_UNITTEST_MAIN()`

The macro `ERBSLAND_UNITTEST_MAIN()` is a shortcut for the following `main` function:

```c++
auto main(int argc, char *argv[]) -> int {
  return ::erbsland::unittest::Controller::instance()->main(argc, argv);
}
```

# Command Line Options for the Unit Test Executable

The unit test executable supports the following command-line arguments:

- `-h` / `--help`: Display help information.
- `-v` / `--verbose`: Display verbose messages, including skipped tests.
- `-e`: Stop at the first error.
- `-l` / `--list`: List all test suites and tests without running them.
- `-c` / `--no-color`: Disable colorized output and status updates.
- `-s` / `--no-summary`: Do not list the first three errors at the end of the test run.

- `name:<name>`: Run only tests with the specified test or class name (case-sensitive).
- `+name:<name>`: Include tests with the specified test or class name, even if they are optional.
- `-name:<name>`: Exclude tests with the specified test or class name.

- `target:<target>`: Run only tests for the specified target.
- `+target:<target>`: Include tests for the specified target, even if they are optional.
- `-target:<target>`: Exclude tests for the specified target.

- `tag:<tag>`: Run only tests with the specified tags.
- `+tag:<tag>`: Include tests with the specified tags, even if they are optional.
- `-tag:<tag>`: Exclude tests with the specified tags.

By default, all tests that are not marked with `SKIP_BY_DEFAULT()` are enabled. You can individually add (`+`) or remove (`-`) tests from this initial set using the options above.

When specifying one or more options like `<opt>:<tag>`, only tests with the given tags are enabled. Further `+/-` options will modify this set.

The processing order of the options is `<opt>`, `+<opt>`, `-<opt>` and does not depend on their order on the command line. Therefore, the `-` options always have the highest priority and will skip the specified tests regardless of any other options.
