# OpenCart Login & Registration Automation | Selenium + Java + TestNG

This project automates the **User Registration** and **User Login** features of the **OpenCart** Demo E-Commerce website using **Selenium WebDriver**, **Java**, **TestNG**, and **Page Object Model (POM)** design pattern with Extent Reports and Data-Driven Testing.

## 🛒 Application Under Test
**URL:**https://tutorialsninja.com/demo/

## ✅ Features Covered

| Test Case ID | Test Case Name | Description |
|-------------|----------------|-------------|
| TC001 | Account Registration Test | Registers a new user with valid details |
| TC002 | Login Test | Logs in user using valid credentials |
| TC003 | Login DDT Test | Data Driven Login test (valid + invalid credentials using Excel) |

## 🧰 Tools & Technologies Used

| Tool/Tech | Purpose |
|----------|---------|
| Java | Programming Language |
| Selenium WebDriver | UI Automation |
| TestNG | Test Framework |
| Maven | Build & Dependency Management |
| Page Object Model (POM) | Test Structure & Maintainability |
| Extent Reports | Test Execution Reporting |
| Log4j2 | Logging |
| Apache POI | Reading Excel for Data Driven Tests |

## 📂 Project Structure

```
OpencartV121
│
├── src/test/java
│   ├── pageObjects
│   │   └── (WebElement locators & action methods)
│   │
│   ├── testBase
│   │   └── BaseClass.java
│   │
│   ├── testCases
│   │   ├── TC001_AccountRegistrationTest.java
│   │   ├── TC002_LoginTest.java
│   │   └── TC003_LoginDDT.java
│   │
│   └── utilities
│       ├── ExcelUtility.java
│       ├── DataProviders.java
│       └── ExtentReportManager.java
│
├── src/test/resources
│   ├── config.properties
│   ├── log4j2.xml
│   └── log4j2-back.xml
│
├── reports/                 # Extent Reports Output
├── screenshots/             # Captured screenshots
├── testData/                # Excel test data files
├── pom.xml
└── README.md
```

## ⚙️ Pre-Requisites

- Java JDK 8+
- Maven
- Eclipse / IntelliJ IDEA
- ChromeDriver / EdgeDriver

## 🔧 How to Clone and Run Tests

```bash
git clone https://github.com/your-username/OpencartV121.git
cd OpencartV121
mvn clean install
mvn test
```

## ▶️ Running Specific Test Suites

| TestNG XML | Purpose |
|-----------|---------|
| `Master.xml` | Runs both Registration and Login tests |
| `GroupTesting.xml` | Run by groups (if groups are configured) |

```bash
mvn test -DsuiteXmlFile=Master.xml
```

## 📊 Reports & Logs

| Output | Location |
|--------|----------|
| Extent HTML Report | `/reports/` folder |
| Logs | `/logs/` folder |
| Screenshots (on failures) | `/screenshots/` folder |

## 👨‍💻 Author

**Sunkara Venkataramana**  
Selenium Automation Tester  
📧 Email: vsunkara46@gmail.com  
🔗 LinkedIn: https://www.linkedin.com/in/sunkara-venkataramana/
