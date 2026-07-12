# 📚 Library Management System - Automation Testing Framework

This repository contains the complete Test Automation Framework for the Library Management System. It is built using **Selenium WebDriver, Java, Cucumber (BDD), and TestNG** with backend verification using **SQL Joins**.

---

## 🛠️ Project Configuration & Dependencies

<details>
<summary><b>Click to expand: pom.xml</b></summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="apache.org"
         xmlns:xsi="w3.org"
         xsi:schemaLocation="apache.org apache.org">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.library</groupId>
    <artifactId>Library-Management-Automation</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
    </properties>

    <dependencies>
        <!-- Selenium WebDriver -->
        <dependency>
            <groupId>org.seleniumhq.selenium</groupId>
            <artifactId>selenium-java</artifactId>
            <version>4.18.1</version>
        </dependency>
        <!-- Cucumber Java -->
        <dependency>
            <groupId>io.cucumber</groupId>
            <artifactId>cucumber-java</artifactId>
            <version>7.15.0</version>
        </dependency>
        <!-- Cucumber TestNG -->
        <dependency>
            <groupId>io.cucumber</groupId>
            <artifactId>cucumber-testng</artifactId>
            <version>7.15.0</version>
        </dependency>
        <!-- TestNG -->
        <dependency>
            <groupId>org.testng</groupId>
            <artifactId>testng</artifactId>
            <version>7.9.0</version>
            <scope>test</scope>
        </dependency>
        <!-- Oracle JDBC Driver -->
        <dependency>
            <groupId>com.oracle.database.jdbc</groupId>
            <artifactId>ojdbc8</artifactId>
            <version>19.3.0.0</version>
        </dependency>
    </dependencies>
</project>
```
</details>

---

## 📝 Cucumber Feature Files (Gherkin Language)

<details>
<summary><b>Click to expand: LibraryFeatures.feature (UI & Logic)</b></summary>

```gherkin
Feature: Library Management System - UI and Functional Automation

  Scenario: Verify successful student login and book search module
    Given Student opens the Library Management portal
    When Student enters username "student101" and password "libPass78"
    And Student clicks on the login submit button
    Then Dashboard should display search bar module
    When Student searches for book titled "Core Java Basics"
    Then Search results must display the matching book records

  Scenario: Verify fine calculation logic for delayed returns
    Given Admin opens the book return logs page
    When Student returns a book delayed by "5" days
    Then System must automatically calculate late fine as "50" rupees
```
</details>

<details>
<summary><b>Click to expand: BackendTesting.feature (Database Validation)</b></summary>

```gherkin
Feature: Library Management System - Backend Database Testing

  Scenario: Verify issued book dates mapping with student table using SQL Join
    Given Automation framework connects to Oracle 10g Database
    When Admin queries backend using student ID "STU_994"
    Then Database records must show correct book checkout dates matching the UI logs
```
</details>

---

## 💻 Step Definition Files (Java + Selenium WebDriver + SQL)

<details>
<summary><b>Click to expand: LoginAndSearchSteps.java</b></summary>

```java
package stepDefinitions;

import io.cucumber.java.en.*;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.Assert;

public class LoginAndSearchSteps {
    WebDriver driver;

    @Given("Student opens the Library Management portal")
    public void open_portal() {
        System.setProperty("webdriver.chrome.driver", "path/to/chromedriver");
        driver = new ChromeDriver();
        driver.get("http://localhost:8080/library/login");
    }

    @When("Student enters username {string} and password {string}")
    public void enter_credentials(String user, String pass) {
        driver.findElement(By.id("usernameField")).sendKeys(user);
        driver.findElement(By.id("passwordField")).sendKeys(pass);
    }

    @And("Student clicks on the login submit button")
    public void click_login() {
        driver.findElement(By.id("submitBtn")).click();
    }

    @Then("Dashboard should display search bar module")
    public void verify_dashboard() {
        boolean isSearchVisible = driver.findElement(By.id("bookSearchBar")).isDisplayed();
        Assert.assertTrue(isSearchVisible, "Search bar is not displayed on Dashboard!");
    }

    @When("Student searches for book titled {string}")
    public void search_book(String bookName) {
        driver.findElement(By.id("bookSearchBar")).sendKeys(bookName);
        driver.findElement(By.id("searchBtn")).click();
    }

    @Then("Search results must display the matching book records")
    public void verify_search_results() {
        String resultText = driver.findElement(By.className("book-title-result")).getText();
        Assert.assertEquals(resultText, "Core Java Basics");
        driver.quit();
    }

    @Given("Admin opens the book return logs page")
    public void open_return_logs() {
        driver = new ChromeDriver();
        driver.get("http://localhost:8080/library/admin/returns");
    }

    @When("Student returns a book delayed by {string} days")
    public void enter_delayed_days(String days) {
        driver.findElement(By.id("inputDelayDays")).sendKeys(days);
        driver.findElement(By.id("calculateFineBtn")).click();
    }

    @Then("System must automatically calculate late fine as {string} rupees")
    public void verify_fine_logic(String expectedFine) {
        String actualFine = driver.findElement(By.id("fineAmountText")).getText();
        Assert.assertEquals(actualFine, expectedFine, "Fine calculation logic failed!");
        driver.quit();
    }
}
```
</details>

<details>
<summary><b>Click to expand: BackendTestingSteps.java</b></summary>

```java
package stepDefinitions;

import io.cucumber.java.en.*;
import org.testng.Assert;
import java.sql.*;

public class BackendTestingSteps {
    Connection connection;
    ResultSet resultSet;

    @Given("Automation framework connects to Oracle 10g Database")
    public void connect_to_database() throws SQLException {
        String dbURL = "jdbc:oracle:thin:@localhost:1521:xe";
        connection = DriverManager.getConnection(dbURL, "system", "libraryPassword");
    }

    @When("Admin queries backend using student ID {string}")
    public void run_sql_join_query(String studentId) throws SQLException {
        String sqlQuery = "SELECT b.issue_date, s.student_name FROM book_issues b " +
                          "JOIN students s ON b.student_id = s.student_id " +
                          "WHERE s.student_id = '" + studentId + "'";
                          
        Statement statement = connection.createStatement();
        resultSet = statement.executeQuery(sqlQuery);
    }

    @Then("Database records must show correct book checkout dates matching the UI logs")
    public void verify_database_records() throws SQLException {
        if (resultSet.next()) {
            String actualDate = resultSet.getString("issue_date");
            Assert.assertNotNull(actualDate, "Issue date cannot be null in database!");
        }
        if (connection != null) {
            connection.close();
        }
    }
}
```
</details>

---

## 🏃 Test Runner Configuration

<details>
<summary><b>Click to expand: TestRunner.java</b></summary>

```java
package runners;

import io.cucumber.testng.AbstractTestNGCucumberTests;
import io.cucumber.testng.CucumberOptions;

@CucumberOptions(
    features = "src/test/resources/features",
    glue = "stepDefinitions",
    plugin = {
        "pretty", 
        "html:target/cucumber-reports/cucumber-pretty.html",
        "json:target/cucumber-reports/CucumberTestReport.json"
    }
)
public class TestRunner extends AbstractTestNGCucumberTests {
    // Triggers UI and Backend scripts using TestNG execution engine
}
```
</details>
