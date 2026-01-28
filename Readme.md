# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a Dynamic Quiz Application with Timer and Result Analysis, consisting of:
- **quiz-app/**: A vanilla JavaScript web application (HTML/CSS/JS)
- **selenium-tests/**: Java-based Selenium WebDriver automated tests (Maven project)

The quiz app is a single-page application that runs entirely in the browser with no backend server required.

## Architecture

### Quiz Application (quiz-app/)
- **index.html**: Single-page application structure with three main screens (setup, quiz, result)
- **script.js**: Core application logic handling:
  - Question bank stored as in-memory array with category/difficulty filtering
  - State management for current question index, user answers, and timing data
  - Timer functionality (15 seconds per question with auto-advance)
  - Chart.js integration for result visualization (pie chart for accuracy, bar chart for time analysis)
- **style.css**: Complete styling including animated background effects ("FRUGAL TESTING" text scrolling)

### State Flow
1. Setup Screen → User selects category (math/science/general) and difficulty (easy/medium/hard)
2. Quiz Screen → Sequential question navigation with timer, progress bar, and answer tracking
3. Result Screen → Summary statistics with Chart.js visualizations

### Selenium Tests (selenium-tests/)
- Maven-based project using JUnit 5
- Uses WebDriverManager for automatic ChromeDriver management
- Single test class: `QuizAutomationTest.java`
- Test disables quiz timer using JavaScript injection to prevent auto-submit during 5-second wait periods
- Captures screenshots at each stage and logs actions to `logs/quiz-automation.log`

## Common Commands

### Running the Quiz Application
Since this is a static web application, open `quiz-app/index.html` directly in a browser:
```pwsh
# Open in default browser (Windows)
Start-Process "quiz-app\index.html"

# Or use a local server if needed
python -m http.server 8000 -d quiz-app
```

### Selenium Tests
```pwsh
# Run all tests
cd selenium-tests
mvn test

# Run tests with more verbose output
mvn test -X

# Clean and run tests
mvn clean test

# Skip tests during build
mvn clean install -DskipTests
```

### Development Workflow
```pwsh
# View test logs
Get-Content selenium-tests\logs\quiz-automation.log

# View screenshots
Get-ChildItem selenium-tests\screenshots

# Clean test artifacts
Remove-Item selenium-tests\logs\*, selenium-tests\screenshots\*, selenium-tests\target\* -Recurse -Force
```

## Important Notes

### Quiz Application URL in Tests
The Selenium test hardcodes the quiz URL at line 30 of `QuizAutomationTest.java`:
```java
private static final String QUIZ_URL = "file:///C:/Users/OS/Desktop/TestingAPpp/quiz-app/index.html";
```
This path is **outdated** and points to a different directory. When running tests, update this to match the actual location of the quiz application.

### Timer Behavior
The quiz application has a 15-second timer per question that auto-advances. The Selenium test disables this timer using `JavascriptExecutor` to prevent interference with the 5-second wait periods between actions. When modifying timer logic, ensure the `timerInterval` variable remains accessible for testing purposes.

### Question Bank
Questions are hardcoded in `script.js` starting at line 2. The app filters questions by category and difficulty, with fallback logic if no exact match exists (falls back to category only, then all questions).

### Chart Instances
Chart.js instances are stored and destroyed before recreating to prevent memory leaks. See `renderCharts()` function at line 288 of `script.js`.
