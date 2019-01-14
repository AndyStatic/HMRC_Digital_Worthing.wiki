Test framework from scratch to test the following test website: _http://automationpractice.com/index.php_

Scenario 1. Create a new account

Scenario 2. Login, find the most expensive dress and add it to the cart, log out

Scenario 3. Back in again, ensuring the dress is still in the cart

Used approach: **Cucumber(BDD) + Selenium + Java + Maven**

# How to run:
1) In _/src/test/java/steps/hooks/Hooks.java_ point your driver(s) location

Note: In _/src/main/java/config/config.properties_ you can choose which driver to use

2) Via mvn command: _**mvn clean compile test**_

In InelliJ IDEA it also can be run via _/src/test/java/runner/TestRunner.java_

# What can be improved:
1) Randomized email or taken from data source for creating new user. Currently needs to be changed manually in all scenarios.
2) Use DataTable for data population in Scenario 1, so populate it all in 1 step. Pros - this will minimize amount of steps. Cons - one step - one action sometimes is more preferred approach from test management point of view.

# Issues:
1) "Find the most expensive dress and add it to the cart"

My approach was chosen in order to got to 3rd scenario without failing. So passing are only first 2 scenarios:
When user selects sorting dresses from High to Low, application doesn't sort dresses correctly or algorithm of sorting is a black box, and there are a lot of unseen prices are taken into account. So dress visually is not the most expensive one.

2) Drop down list controls didn't work as planned. So workaround was used.

3) Time was spent more than 2 hours, because for issue number 2.