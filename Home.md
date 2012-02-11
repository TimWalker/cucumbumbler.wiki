**Welcome to the cucumbumbler wiki!**

'**Feature: Manual test execution of Cucumber feature files**
      As a test manager maintaining automated and manual usage scenarios
      I'd like to maintain one set of test definitions/requirements for each
      So that I can manage a test suite consisting of manual and automated tests in the same process methodology'

All agile projects should have testing in each of the 4 testing quadrants. One of these quadrants is the home of manual and exploratory tests. Traditional test case management systems will hold test plans which consist of steps to execute manually where one can mark the test as having passed or failed. When we use a BDD tool like Cucumber we'd like to have our requirements, documentation and tests that prove them to be the same thing. Cucumbumbler is the tool for you as it allows you to store all of your tests in exactly one place: your feature files. 
***
Please consider the following Feature file named both.feature:

@manual
Scenario: Manual test a login page

Given I go to the log in page

And I fill in user with "Bees"

And I fill in password with "Knees"

And I press LOGIN

Then I should see Log Out

When I run this feature with Cucumber it will run through whatever automated test framework exists. When I run it through Cucumbumbler I will be prompted to perform the step manually. 

Example: 

>>cucumbumbler both.feature
Please go to the login page. Did this step pass? [Y, N and Text]

Please fill in user with "Bees". Did this step pass? [Y, N and Text]

Please fill in password with "Knees". Did this step pass? [Y, N and Text]

Please press LOGIN. Did this step pass? [Y, N and Text]

Please verify that you see Log Out. Did this step pass? [Y, N and Text]

TEST COMPLETE 

TEST PASSED

POST RESULTS TO [Jenkins, Rally, Practitest]

