# Test Driven Developement
### _We conduct TDD by using JUnit Refactoring Workflow_
TDD in Java is facilitated by various testing frameworks that provides tools for writing, executing and managing testcases.

1. JUnit: [JUnit](https://www.browserstack.com/guide/junit-and-automation-testing) is one of the most popular and open-source testing frameworks used by developers to write and execute [unit test cases](https://www.browserstack.com/guide/unit-testing-java). These tests are designed to test individual components or units of code in isolation which verifies that each module or component of the software works as intended. It provides a structured and standardised way to create, manage and run tests by providing [annotations](https://www.browserstack.com/guide/junit-annotations-with-selenium) and [assertion](https://www.browserstack.com/guide/junit-assertions-for-selenium-testing) methods. @Test, @Before, @After, and @BeforeEach are some of the commonly used annotations. 

2. TestNG: [TestNG](https://www.browserstack.com/guide/testng-framework-with-selenium-automation) (Test Next Generation) is another popular and open-source testing framework inspired by JUnit and NUnit. It is used to perform unit, functional, integration and end-to-end testing. It provides the developer the ability to write powerful tests with more flexibility, easy annotations, grouping, parameterizing and sequencing.

# Process of TDD 

1. Write a testcase: Write a code which describes the desired behaviour of the software you need to implement.
2. Execute the test case and check for failures: As the implementation does not exist initially, the test will fail (RED).
3. Write some code: Write the minimum code necessary to pass the failing test case (GREEN).
4. Refactor code:  After the test case is passed, refactor the code to improve the design, maintainability and readability (REFACTOR).
5. Repeat the cycle: Once the code is refactored, return to the “Write a testcase” step to continue the iteration by implementing more tests.

# Workflows of Refactoring

1. Add a Test: Use [specification by example](https://martinfowler.com/bliki/SpecificationByExample.html) by adding a test for yet-to-be-built functionality. This test will fail, making the test suite red.

2. Make it work: Make the failing test pass (go green) by implementing the necessary functionality simply but crudely.
[Test-Driven Development](https://martinfowler.com/bliki/TestDrivenDevelopment.html) (TDD) is often described in terms of the red-green-refactor cycle

3. Make it Clean: Refactoring ensures the overall code base is as clean and well-designed as possible for currently implemented functionality.

# Standard to follow
* Write small test cases that fail at the start: Start by writing small test cases that capture the actual behavior of the functionality. Write a test case such that it fails the expected behaviour confirming that the test is testing the functionality.
* Tests should be independent: Focus on one functionality at a time and progress in an incremental manner. Every test should be self-sufficient and capable of working in isolation. It should not be dependent on any other test case to avoid complexity.
* Execute tests regularly: A test should be conducted before and after coding. It should also be performed after code refactoring. In simple words, run the test for any code change or code update to ensure that any regressions if found should be fixed on time and the development pace should be on track.
* Tests for positive and negative scenarios: Tests for positive scenarios are fine however, tests for negative scenarios are also important. This surfaces any potential issues with the code and makes the system robust.
* Give significance to testing: Testing is an indispensable part of the Software Development Life Cycle (SDLC), and TDD ensures that tests are obligatory at any stage of development. Adequate time and resources should be employed in TDD to make it more robust. Arrange proper training for the development team and encourage them to embrace the TDD and follow its best practices. Prioritizing testing will ensure the Software’s quality is not neglected and is aligned with the needs of the end user.

# Sreenshot of TDD Proess
![Screenshot 2024-02-25 131001](https://github.com/Sakil-JU-CSE-28/Dhaka-Metro-Rail/assets/50700465/3bece8fc-5280-4e1a-9169-84959d01fda0)
![Screenshot 2024-02-25 131245](https://github.com/Sakil-JU-CSE-28/Dhaka-Metro-Rail/assets/50700465/c1725d28-0d25-4e98-9400-3443b8ff4a24)



